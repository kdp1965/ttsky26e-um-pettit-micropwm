![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/fpga/badge.svg)

# Micro PWM

A single-channel PWM with two outputs, a one-shot mode and a view of its counter, drawn in [Wokwi](https://wokwi.com/projects/481793265415286785)
and small enough for a Tiny Tapeout sky130 **micro tile** (a quarter of a 1x1 tile, with only
`clk`, `rst_n`, `ui_in` and `uo_out`). It is submitted to the ttsky26e shuttle as
`tt_um_pettit_micropwm`.

- [Read the documentation for the project](docs/info.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/micropwm_block_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/micropwm_block.png">
  <img alt="Block diagram" src="docs/micropwm_block.png" width="640">
</picture>

## How it works

A 6-bit counter runs on the clock, and four 6-bit registers are compared with it to shape the
two outputs:

| Register     | Function                                 |
|--------------|------------------------------------------|
| FREQUENCY    | Counter reset compare, and PWM0 goes HIGH |
| PWM0_LOW_CNT | Count where PWM0 goes LOW                |
| PWM1_HI_CNT  | Count where PWM1 goes HIGH               |
| PWM1_LOW_CNT | Count where PWM1 goes LOW                |

When the counter equals FREQUENCY it is cleared, so FREQUENCY sets the period; the same match
sets the PWM0 output high. The other three registers set where PWM0 falls and where PWM1 rises
and falls, so the two outputs share a period but have their own duty and phase.

The four registers form one 24-bit shift register. Each rising edge of STROBE (detected in the
clock domain) shifts in the bit on DATA. Each register is sent most significant bit first, in
the order PWM1_LOW_CNT, PWM1_HI_CNT, PWM0_LOW_CNT, FREQUENCY.

DISABLE holds the counter at 0 and both outputs low so that new values can be loaded.

### One-shot mode

With ONESHOT high the counter does not start again at FREQUENCY: it stops there, and PWM 1 is
held low while it is stopped. A rising edge on TRIGGER (sampled by the clock) clears the counter
and sets PWM 0 high, two clocks after the edge. The counter then runs once more to FREQUENCY:
PWM 0 falls at PWM0_LOW_CNT, PWM 1 rises and falls at its two counts, and the counter stops
again. So each trigger gives one pulse on each output, with a width (PWM 0) and a delay and a
width (PWM 1) set by the registers. A trigger while the counter is running starts the sequence
again from 0.

After a reset or DISABLE in one-shot mode the counter runs once to FREQUENCY without a trigger;
PWM 1 makes its pulse in that run and PWM 0 does not.

TRIGGER also works with ONESHOT low: it restarts the period, which synchronizes the PWM to an
external signal.

COUNT_EN high puts the six counter bits on `uo[7:2]`, bit 0 on `uo[2]`; when it is low those
outputs are low. The counter can then be watched on a logic analyzer or the demo board's
display, or used as a clock divider: `uo[2]` toggles every clock while the counter runs.

The two highest of those outputs can carry the inverted PWM signals instead. PWM0_INV high puts
the inverse of PWM 0 on `uo[6]` in place of counter bit 4, and PWM1_INV high puts the inverse of
PWM 1 on `uo[7]` in place of counter bit 5, each with or without COUNT_EN. That gives a
complementary pair for one output with a 5-bit count beside it, or for both with a 4-bit count,
so a circuit outside the chip can still follow the phase of the period as long as FREQUENCY is
kept within the bits that remain (31 or 15).

A reset loads usable values into
the registers and clears the counter, so the design does something visible without being
programmed.

## Pins

| Pin     | Function |
|---------|----------|
| `ui[0]` | DATA: the next register bit |
| `ui[1]` | STROBE: a rising edge shifts DATA in |
| `ui[2]` | DISABLE: high holds the counter at 0 and the outputs low |
| `ui[3]` | COUNT_EN: high shows the counter on `uo[7:2]` |
| `ui[4]` | PWM0_INV: high puts the inverted PWM 0 on `uo[6]` |
| `ui[5]` | PWM1_INV: high puts the inverted PWM 1 on `uo[7]` |
| `ui[6]` | TRIGGER: a rising edge clears the counter and sets PWM 0 high |
| `ui[7]` | ONESHOT: high stops the counter at FREQUENCY until the next TRIGGER |
| `uo[0]` | PWM 0 |
| `uo[1]` | PWM 1 |
| `uo[5:2]` | counter bits 3:0 while COUNT_EN is high, otherwise low |
| `uo[6]` | inverted PWM 0 while PWM0_INV is high; otherwise counter bit 4 while COUNT_EN is high, otherwise low |
| `uo[7]` | inverted PWM 1 while PWM1_INV is high; otherwise counter bit 5 while COUNT_EN is high, otherwise low |

## How to test

Supply a 50 Hz clock and issue a reset. The reset values make two segments of the demo
board's 7-segment display blink with different on and off times.

To try other patterns, raise DISABLE, strobe in 24 new register bits and lower DISABLE again.

Raise COUNT_EN to see the counter on the other six segments: it counts from 0 to FREQUENCY and
starts again. Raise PWM0_INV or PWM1_INV to see segment G or the decimal point blink opposite
to segment A or B.

Raise ONESHOT and the blinking stops. Each rising edge on TRIGGER then gives one blink of each
of the two segments.

## External hardware

The 7-segment display on the Tiny Tapeout demo board. A WebSerial app is planned for when the
chip is available.

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that makes it easier and cheaper than ever to get
digital and analog designs manufactured on a real chip. To learn more, visit
https://tinytapeout.com.
