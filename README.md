# code-styles

Opinionated, language-native style guides written for human craft and agent-first engineering.

Each guide follows the same three-part structure:

1. **Presentation** — formatting, naming, file structure, and comment discipline (letting clear names, types, and assertions carry meaning so comments stay rare and high-signal).
2. **Language, compiler, and toolchain** — target standard, warning flags treated as errors, sanitizers, and mechanical gates.
3. **Writing the language natively, not as a translation** — idioms and anti-transliteration rules that prevent writing one language in another language's clothes.

## Guides

- [`haskell-style.md`](haskell-style.md) — GHC2024 Haskell: column-aligned layout, dot-access records without field selectors, typed errors, parse-don't-validate, pure decision cores.
- C11 style guide — in multi-model design review (coming next).
