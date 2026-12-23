---
aliases: k-lang, k-language
created_by: Kense Labs
display_name: K
github_url: https://github.com/kense-labs/klang
logo: klang.png
related: systems-programming, compiler, webassembly, memory-safety
released: November 2026
short_description: K is a memory-safe systems programming language with checked reference lifetimes and address-stable data stacks.
topic: klang
url: https://kense-labs.github.io/klang/
---
K is a memory-safe systems programming language with checked reference lifetimes and explicit control over storage. Growable values live on address-stable data stacks and reclaim their storage automatically at scope exit without garbage collection. K compiles through a C backend to native executables, WASI WebAssembly command modules, and an in-process TinyCC JIT, and its Cordis microkernel architecture supports versioned, lockable compiler and runtime extensions.
