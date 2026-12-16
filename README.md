# Issiax

`unoangel27-oss` · generalist developer · Venezuela

I build things that should not exist yet, then make them run. Most of my work
lives in systems programming: model formats, runtimes, compilers, and the
documentation that keeps them honest.

**Stack** Rust · C · Python
**Away from the keyboard** video games

## Qor

> Some tools are published. Others are kept.

Qor is a systems programming language built around one uncomfortable idea: the
language should bend to the machine, not the other way around.

It is self-hosted. The compiler is written in Qor and compiled by itself. Its
semantics are strict by design: the language does not smooth over what the
machine is actually doing, and it does not look like what most developers are
used to. It is hard to learn on purpose.

| | |
|---|---|
| Class | Systems language |
| Compiler | Self-hosted |
| Semantics | Strict, explicit |
| Access | Private, personal use |
| Impact | Unknown |

No repository. No public documentation. No binaries. Qor lives in a closed
environment and stays there for now. What it could change in systems
programming, and in the way conventional code is written, is still an open
question, including for me.

## UKJ

**UKJ** (`.ukj`) is a model container format: a checksummed payload plus
sub-parameter metadata. The container knows its own architecture, down to
per-layer width, attention type, routing, and quantization per role. A runtime
verifies the payload before loading it, and refuses a model whose manifest does
not match reality.

The specification lives in [docs-UKJ](https://github.com/unoangel27-oss/docs-UKJ),
one page per topic.

## Cabrita

**Cabrita** is the native Rust runtime for those files: mmap loading, CPU and
Vulkan inference, streaming chat, a world router with lazy route loading, and
auditable operators. It is also where the numbers live: `budget`, `bench`,
`verify`, `inspect`, and an OpenAI-compatible server with an embedded GUI and
world editor.

```bash
# convert a GGUF you provide, then verify and chat
./bin/ukj-convert convert model.gguf -p p8_p -o out/model.ukj
./target/release/cabrita verify out/model.ukj
./target/release/cabrita chat out/model.ukj --prompt "Hello" --max-tokens 64
```

## Contact

Open an issue in any of my repositories. I read everything.
