---
title: BPE Tokenizer in Python and Rust
category: LLMs; Python; Rust
link: https://github.com/joserafaelSH/tokenizer-lab
---

# Building a BPE Tokenizer in Python and Rust

## Introduction

A language model does not read letters or words. It reads **tokens**: numbers that stand for pieces of text. I wanted to understand that step completely, so I built a tokenizer from scratch, first in Python and then in Rust, following the path of Andrej Karpathy's [minbpe](https://github.com/karpathy/minbpe).

The most useful lesson was not about either language: **a "slow" language can perform well when the algorithm is right.**

## BPE in short

Byte Pair Encoding starts with 256 tokens, one for each byte, and repeats one step: find the most frequent pair of neighbouring tokens and replace it with a new token.

```
"aaabdaaabac"      merge "aa" -> Z
"ZabdZabac"        merge "ab" -> Y
"ZYdZYac"          merge "ZY" -> X
"XdXac"
```

The trained model is just the ordered list of merges. **Encoding** applies them to new text, earliest first. **Decoding** joins the bytes of every token and reads them as UTF-8.

GPT-style tokenizers add one step before that: a regular expression cuts the text into chunks (words, numbers, punctuation), so a token never crosses a chunk boundary.

```
"It's 2026!"  ->  ["It", "'s", " ", "202", "6", "!"]
```

This explains some behaviour of LLMs. Numbers are cut into groups of up to three digits from the left, so digits do not line up by place value, and a word that is one token hides its spelling from the model.

## What I built

- Character, byte, basic BPE and regex tokenizers in Python
- Special tokens, and a GPT-4 (`cl100k_base`) tokenizer that gives the same ids as `tiktoken` on my sample text
- A Rust port of basic and regex BPE, saving and loading the same model file as Python

## The Python side

The standard library already had most of what was needed: `itertools.pairwise` to walk the pairs, `Counter` to count repeated chunks, `heapq` for the priority queue and `bytes` for the vocabulary. The third-party `regex` module is needed because the GPT patterns use `\p{L}`, which `re` does not support.

Three changes made training fast:

1. **Count each different chunk once**, multiplied by how often it appears.
2. **Update counts incrementally.** After a merge, only the chunks that contain the pair change.
3. **Keep the pairs in a heap** instead of scanning all of them after every merge.

And one made encoding fast: a cache, so a chunk such as `" the"` is encoded once and then looked up. The cache lives for a single call, so it can never go stale after retraining.

On 2.25 MB of [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories), still in pure Python:

| Change | Before | After |
| --- | --- | --- |
| Incremental counts and heap (merge loop) | 6.88 s | 0.37 s |
| Encode cache | 3.23 s | 0.37 s |

## The Rust side

I did not translate the code line by line. These are the places where Rust made me think differently.

### Errors are values: `Result` and `?`

Loading a file can fail, and the signature says so. `?` returns the error to the caller, and a damaged model file becomes an error instead of a crash.

```rust
pub fn load(&mut self, path: &Path) -> io::Result<()> {
    self.reset();
    let file = File::open(path)?;
    // ... parse each line, rejecting ids that do not exist yet
}
```

In Python, a bad id raised a `KeyError` without any work from me. In Rust, indexing a `Vec` out of bounds panics, so the check has to be written.

### The heap is not the same heap

Python's `heapq` is a set of functions over a list, and it returns the **smallest** item. Rust's `BinaryHeap` is a type, and it returns the **largest**.

I want the highest count, and on a tie the smallest pair. So each language has to flip a different half:

```python
heapq.heappush(heap, (-count, a, b))      # flip the count
```

```rust
heap.push((count, Reverse(pair)));        // flip the pair
```

Neither heap lets you change an item already inside, so both versions push a new entry and skip outdated ones when they come out:

```rust
let mut found = None;
while let Some((count, Reverse(pair))) = heap.pop() {
    if stats.get(&pair) == Some(&count) {
        found = Some(pair);
        break;
    }
}
let Some(best_pair) = found else { break };
```

### `match` makes every case visible

After a merge, each pair that changed either gets a new heap entry or disappears:

```rust
for pair in changed {
    match stats.get(&pair) {
        Some(&count) if count > 0 => heap.push((count, Reverse(pair))),
        _ => {
            stats.remove(&pair);
        }
    }
}
```

### Other differences

- **No inheritance.** Python's `RegexTokenizer` extends a base class. In Rust it *contains* a `BasicTokenizer`.
- **Borrowed chunks.** The regex split returns `&str` slices of the input, so nothing is copied, and a lifetime tells the compiler they cannot outlive the text.
- **`&self` against `&mut self`.** The signature shows that encoding only reads the model and training changes it.
- **`HashMap` has no stable order.** Without an explicit tie-break rule, two runs could learn different merges.

## Results

The Rust port is checked against Python: same merges, same ids. One run on Windows 11, training on 200,000 characters and encoding 100,000 others:

| Task | Python | Rust (release) |
| --- | --- | --- |
| Basic BPE, train (vocab 512) | 7.04 s | 0.52 s |
| Basic BPE, encode | 3.66 s | 0.31 s |
| Regex BPE, train (vocab 512) | 0.070 s | 0.020 s |
| Regex BPE, train (vocab 4096) | 0.098 s | 0.030 s |
| Regex BPE, encode | 0.029 s | 0.007 s |

With the **same algorithm**, Rust was about 3 to 14 times faster. These are single timings, so treat them as approximate. In a debug build, Rust was barely faster than Python, so always measure with `--release`.

## A "slow" language with the right algorithm

Halfway through the port, my Rust trainer already counted each chunk once, but still recounted everything after every merge. On the same input:

| Trainer | Time |
| --- | --- |
| Rust, recounting after every merge | 0.180 s |
| Python, incremental counts and heap | 0.063 s |
| Rust, incremental counts and heap | 0.020 s |

**Python was almost three times faster than Rust** until Rust got the same idea. Changing language gives a constant speedup. Changing the algorithm changes how much work there is to do. Fix the algorithm first, then reach for a faster language.

## Source code

The code, tests and lessons are on GitHub: [joserafaelSH/tokenizer-lab](https://github.com/joserafaelSH/tokenizer-lab).
