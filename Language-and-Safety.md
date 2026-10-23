# Language and Safety

[Home](Home) · [한국어](Language-and-Safety-ko) · [Language reference](https://safec-org.github.io/safec-docs/reference/types.html)

## C compatibility plus modern constructs

SafeC extends C-style programming with **generics, struct methods, slices, optional types, pattern matching, defer, typed channels**, and compile-time language constructs. Documented compile-time features include `consteval`, `const fn`, `constinit`, `if const`, and `static_assert`.

## Region-aware memory

SafeC distinguishes `stack`, `heap`, `arena<R>`, and `static` regions. The compiler performs lifetime/escape analysis and enforces restrictions on mutable and shared references.

```c
region AudioPool { capacity: 65536 }
int x = 42;
&stack int ref = &x;
```

[Memory and Regions](https://safec-org.github.io/safec-docs/reference/memory.html) describes the rules and examples.

## Safety boundaries and limits

- Code inside explicit `unsafe` blocks and calls into foreign libraries require programmer responsibility.
- Bounds checks can occur at runtime when they cannot be proven at compile time.
- Some allocator errors can be detected at runtime rather than at compile time; memory leaks are not generally proven absent.
- ABI compatibility or acceptance of C syntax does not itself prove safety of third-party C/C++ code.

See [Safety reference](https://safec-org.github.io/safec-docs/reference/safety.html), [C superset](https://safec-org.github.io/safec-docs/reference/c-superset.html), and [Compile-Time Introspection](https://safec-org.github.io/safec-docs/advanced/compile-time-introspection.html).
