# motorola-pia-6821

The Motorola MC6821 peripheral interface adapter, as a Rust crate you can use
on its own.

| Crate | Registry |
|---|---|
| [`emu198x-motorola-pia-6821`](https://github.com/emu198x/motorola-pia-6821/tree/main/crates/emu198x-motorola-pia-6821) | [crates.io](https://crates.io/crates/emu198x-motorola-pia-6821) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Dragon 32 and 64 use it.

## What it models

The crate models the two sides of the MC6821, A and B:

- **Ports:** two 8-bit peripheral ports with data-direction registers. Input
  bits read the external level and output bits read the output latch.
- **Control registers:** one per side, whose bit selects the data-direction
  register or the data register at the same address.
- **Control lines:** the edge-sensitive CA1, CA2, CB1 and CB2 lines, with the
  active edge chosen by the control register. CA2 and CB2 also work as
  outputs, including the set, reset and handshake strobe modes.
- **Interrupts:** the IRQ flags in each control register, cleared by reading
  the data register, and the IRQA and IRQB outputs.

The chip owns no bus and makes no callbacks. It exposes its state as public
fields, and the machine reads and drives its pins between operations.

The source says it models the "basic control-line state needed by Dragon/CoCo
bring-up". It describes one MC6821 and does not distinguish silicon
revisions. I have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_motorola_pia_6821::{Pia6821, PiaPort};

let mut pia = Pia6821::new();
pia.write(1, 0x04); // control register A: select the data register
pia.set_input(PiaPort::A, 0x12);
assert_eq!(pia.read(0), 0x12);
```

The [API documentation](https://docs.rs/emu198x-motorola-pia-6821) is on
docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/motorola-pia-6821/blob/main/crates/emu198x-motorola-pia-6821/src/lib.rs).
They cover the reset state, the data-direction and data register select,
mixing input and output bits, clearing the interrupt flags on a read,
active-edge selection on the C1 inputs, and the C2 output, strobe and input
modes.

| Area | Checked against |
|---|---|
| Whole crate | No test or source comment names a data sheet, a reference emulator or a recording. |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amotorola-pia-6821),
where this chip's issues carry the `chip:motorola-pia-6821` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

The source's own description is that it covers "basic control-line state
needed by Dragon/CoCo bring-up". Nothing more specific is recorded as
deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the chip's revision if you know it, include the program or register
sequence, and say what real hardware does and how you know: a data sheet page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/motorola-pia-6821/blob/main/crates/emu198x-motorola-pia-6821/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
