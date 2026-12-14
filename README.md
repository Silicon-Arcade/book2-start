# book2-start — the starting workspace for *BBC Micro Expansion Set*

This is where Build 1 of **BBC Micro Expansion Set** — Book 2 of the 6502
Construction Set — tells you to start if you have not worked through Book 1.

It is Book 1's finished 6502 processor core and the application around it,
frozen at the state Book 2's listings were written against: `chip6502_core`,
`chip6502_core_app` and `chip6502_harness`.

If you worked through Book 1, you do not need this. Book 2 starts from
whatever you built, provided it meets the standard set out in Book 2's
Chapter 1.

- The book: [BBC Micro Expansion Set](https://leanpub.com/bbcmicroexpansionset)
  (DRM-free PDF and EPUB) and
  [paperback](https://www.amazon.com/dp/B0HVSQ6JY8)
- Free chapters: [silicon-arcade.com](https://silicon-arcade.com/?utm_source=github&utm_medium=readme&utm_campaign=book2_start)

## What you need

**Rust 1.85 or newer.** The workspace declares edition 2024 and a
`rust-version` of 1.85, so an older toolchain is refused with a clear
message.

```sh
rustup update stable
rustc --version        # expect 1.85.0 or higher
```

For `chip6502_core_app`, a desktop with a working OpenGL driver. Book 1's
Appendix F gives the one-line switch to eframe's `wgpu` renderer if yours is
not.

## Check it works before you change anything

```sh
cargo test --workspace
cargo run -p chip6502_core_app
```

About 150 tests should pass, with six ignored. The window opens, titled
*6502 Processor*, running Book 1's monitor program. Click **Run / Pause**,
then type `?`, `A`, `B` or `Q` into the window and the monitor answers in the
transcript.

## The six ignored tests

They need files this repository cannot ship.

**Three conformance suites.** Klaus Dormann's functional and interrupt tests
and Bruce Clark's decimal test are GPL-3.0, so they are not here and must not
be added. Download `6502_functional_test.bin`, `6502_decimal_test.bin` and
`6502_interrupt_test.bin` into `chip6502_core/test_roms/`, which is
git-ignored, or point `CHIP6502_TEST_ROMS` at wherever you keep them:

```sh
cargo test --release -p chip6502_core -- --ignored
```

All three should pass. Book 1's Build 26 explains where to get them and what
each one checks.

**Three Microchess tests.** Book 1's Build 30 runs Peter Jennings's 1976
chess program on the emulator. Microchess is not in this repository; Build 30
and the
[reference implementation's README](https://github.com/Silicon-Arcade/reference_implementation#microchess-build-30)
explain where to get it, what you may do with it, and the changes needed to
run it here. The tests take your assembled image by path:

```sh
MICROCHESS_BIN=/absolute/path/to/microchess.bin cargo test -p chip6502_harness -- --ignored
```

None of this is needed to start Book 2. A plain `cargo test --workspace`
leaving six tests ignored is the expected state.

## What is here

| Path | What it is |
|---|---|
| `chip6502_core/` | The processor: registers, decode, all 151 documented opcodes, interrupts, cycle counts, decimal mode, the disassembler. No dependencies |
| `chip6502_core/src/bus.rs` | The `Bus` trait — the seam between the processor and any machine built around it, and where Book 2 begins |
| `chip6502_core/src/bus_flat.rs`, `bus_console.rs` | `FlatBus` (64 KB of plain RAM) and `ConsoleBus` (the same, with an input port at `$F000` and an output port at `$F001`) |
| `chip6502_core/src/tests_unit.rs`, `tests_functional.rs` | Unit tests one instruction at a time, and each of Book 1's builds run to its halt |
| `chip6502_core_app/` | Book 1's Build 29: an egui window around the Build 21 monitor |
| `chip6502_harness/` | A terminal harness for raw 6502 images, used for Microchess |

The 105 undocumented opcodes are not implemented. An unimplemented opcode
leaves PC where it is and is reported by `last_unimplemented_opcode()`.
Book 2 adds the few that BBC Micro software turns out to need.

![Component diagram](images/ch5-core-overview.png)

The diagram is explained in Book 1's Chapter 5, which is free to read:
[The Method and the Map](https://silicon-arcade.com/read/chapter-5/?utm_source=github&utm_medium=readme&utm_campaign=book2_start).

## How this relates to the other repositories

| Repository | What it is |
|---|---|
| **book2-start** (here) | Frozen. The Book 2 starting point, and nothing else |
| [reference_implementation](https://github.com/Silicon-Arcade/reference_implementation) | Book 1's finished emulator, maintained — errata and fixes land there |
| [docs](https://github.com/Silicon-Arcade/docs) | Additional chapters, including Build 22, *Additional Projects* |
| [debugger](https://github.com/Silicon-Arcade/debugger) | A step-through debugger for the core |

A starting point should hold still. `reference_implementation` keeps moving as
errata and fixes land; a reader beginning Book 2 wants the state the book was
written against, not today's. That is why this is a copy and not a pointer.

**This snapshot was taken from `reference_implementation` at commit
`a2daa94c06e5b24aeff569cc9156b74dfd00af0b`, pushed 22 November 2026.** It is
deliberately not updated.

Like the repository it came from, this code is a clean-room build: produced
from Book 1's finished chapters and nothing else, then reviewed and corrected
for publication. The reference implementation's README has the detail.

## Issues and feedback

Because this repository is frozen, please raise anything you find about the
6502 core on
[reference_implementation](https://github.com/Silicon-Arcade/reference_implementation/issues),
where fixes land and where the discussion is. Issues about Book 2 belong with
Book 2's own code. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The code is **Apache-2.0**; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
Separately from the license, the author asks that this code not be used to
train, fine-tune, evaluate or benchmark AI or machine-learning models without
prior written permission — see [AI_POLICY.md](AI_POLICY.md).

The books' text is a separate work and is not licensed by either file.
