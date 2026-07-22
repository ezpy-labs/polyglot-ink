# Polyglot Ink

**Handwritten source-code and natural-language recognition across multiple programming and human languages.**

Polyglot Ink turns handwriting into structured, usable text — whether the page in front of it holds a paragraph of prose or a block of source code. Instead of treating handwriting recognition as a single-purpose OCR problem, Polyglot Ink is built around two recognition tracks that share the same pipeline:

- **Natural language** — handwritten notes, letters, and documents across multiple human languages.
- **Source code** — handwritten snippets, sketches, and whiteboard-style code across multiple programming languages, recognized with an awareness of syntax, indentation, and language-specific conventions rather than treated as plain text.

## Why

Handwriting is still how a lot of thinking happens — notes in the margins, algorithms sketched on paper, whiteboard sessions, notebooks full of code before it ever touches an editor. Most OCR tools are tuned for prose and fall apart on code, where indentation, symbols, brackets, and case sensitivity all carry meaning. Polyglot Ink aims to close that gap: one recognition system that understands both what you *wrote* and what kind of content it *is*.

## Goals

- **Multi-language text recognition** — recognize handwritten natural language across a range of human languages, not just English.
- **Multi-language code recognition** — recognize handwritten code across multiple programming languages, respecting syntax-relevant details (indentation, braces, operators, string literals) that generic OCR discards.
- **Content-aware pipeline** — distinguish prose from code (and route each through the appropriate recognition/post-processing path) rather than forcing everything through one model.
- **Structured output** — produce clean, corrected, ready-to-use text: plain text or Markdown for notes, and properly formatted, syntactically valid source files for code.

## Status

This project is in early planning/setup — the recognition pipeline, model choices, and tooling are still being designed. This README will grow alongside the implementation.

## Roadmap

- [ ] Define the recognition pipeline (segmentation → recognition → post-processing)
- [ ] Prototype natural-language handwriting recognition
- [ ] Prototype source-code handwriting recognition
- [ ] Language detection (human language and programming language)
- [ ] Evaluation datasets and benchmarks per language
- [ ] CLI / API for feeding in scanned pages or images
- [ ] Documentation for supported languages and formats

## Contributing

The project structure and contribution guidelines will be added as the codebase takes shape.

## License

TBD.
