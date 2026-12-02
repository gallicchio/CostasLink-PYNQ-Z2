# The next board: a plan (2026-11-25)

Written by Claude (Fable 5.2) at Jason's request of 2026-11-25: explore a next version of the low-latency radio for
quantum position verification with rev A's problems fixed, more messages than four ("idle to 1 of N"), at least three
two-way links at the prover, the detectors (SNSPDs or APDs) and the Pockels drivers on the same board, on-board ADCs
so the board shows its own constellation, and a different FPGA carrier (an ECP5 on the board, a Kria, or a better
UltraScale integration).  First the approach, then what has been learned, then the plan.

This is a first plan, to be finished as the bench gains practice with rev A and with a colleague's SyzygyRadioBoards.
It builds on, and does not repeat: [`../bringup/REVB.md`](../bringup/REVB.md) (72 rows of what rev A taught),
[`REVB_DESIGN_SPACE.md`](REVB_DESIGN_SPACE.md) (2026-11-02: pods, carriers, selectivity),
[`SYSTEM.md`](SYSTEM.md) (the prover's whole chain), [`HOSTS.md`](HOSTS.md),
[`../bringup/LATENCY.md`](../bringup/LATENCY.md) and [`TRANSCEIVER_LATENCY.md`](TRANSCEIVER_LATENCY.md).

Every number is labelled: **measured** (with its row in `REVB.md` or `BRINGUP_LOG.md`), **est** (my estimate or a
model), or **to check** (read from a data sheet or a search today and not yet confirmed against the document).

## 0. The short answer

1. **One FPGA at each node sees every fast signal**: the comparators of all its radios, the detectors, the
   transmitters' drive lines and the Pockels triggers.  A prover that combines three challenges cannot afford a
   second FPGA between a radio and the decision.  So the radio is a module with no FPGA of its own, and the FPGA is on
   the carrier.
2. **Build the radio module first, on an FMC connector.**  One module is one link: one receiver and one transmitter.
   It is rev A's radio with its faults fixed, eight window comparators instead of four, a linear transmitter, a fast
   dual ADC, two detector inputs and four trigger outputs.  It needs about 62 signals, which a SYZYGY port (28)
   cannot carry and an FMC LPC connector (68) can.  The FMC boards already in the lab (one or two ZCU102s, a ZC706, a
   ZedBoard) can each take one or two, so the module can be brought up, and a two-verifier experiment run, before
   any carrier of our own exists.  "The carrier" is a later board of ours: an FPGA module, three FMC sites, power
   and housekeeping (section 7).
3. **Four comparators on each axis, not three.**  That gives a 5 x 5 grid with the idle at its centre: 24 messages,
   or a clean 16 (4 bits).  A 4 x 4 grid from three comparators cannot be centred on the idle, and costs the same
   transmitter peak power as the 5 x 5 (section 3).  The same hardware runs 3 x 3 (1 of 8) first.
4. **Above four messages the latency is the edge.**  A multi-level symbol cannot be decided on its first threshold
   crossing; the receiver has to wait until the step has passed its last threshold.  Rev A's edge is 12 to 16 ns
   (measured), twice its model.  At a 3 ns edge, 1 of 24 costs about 1 ns more than 1 of 8.  At rev A's edge it would
   cost 4 to 5 ns.  Finding where rev A's edge goes is the most valuable measurement before layout.
5. **Everything slow becomes digital.**  The ADC on I and Q lets the FPGA close the carrier loop, hold the level,
   null the offsets and place the thresholds.  Most of rev A's trouble was in those four, done by analog trims and by
   software over I2C.  The fast decision stays analog and clockless.
6. **The carrier's FPGA matters only at the prover**, and it is worth about 6 to 10 ns of a turnaround there (est).
   The choice between UltraScale+ and an ECP5 should follow two bench measurements, not estimates, and what can be
   bought: production Kria K26 modules are at 26 weeks today.
7. **The largest terms are still off the board**: the Pockels driver's delay (25 to 55 ns, est, never measured), the
   detector chain, and above all the cable between the antennas and the optics (236 ns for 30 m of coax, both ways).
   The board should measure these terms itself, with a time stamp on every edge it sends and receives.
8. **Three wide links at one site is a spectrum problem before it is a board problem** (section 8).  A 3 ns edge
   needs about 250 MHz of radio spectrum per link; the prover has six one-way links.

## 1. How to approach it

Rev A took 9 days to design and 15 to bring up, and the bring-up found the same four kinds of trouble again and
again.  The approach follows from them.

| what rev A showed | the rule for the next board |
|---|---|
| Analog trims and absolute thresholds: every offset a DAC trim, two mid-points 13.7 mV apart (row 17), windows right for one level within about 6 dB (row 48) and good to 2 % (FINDINGS 5) | The fast path is a short analog chain into comparators.  Everything that can be slow is measured by an ADC and set by the FPGA: the loop, the level, the offsets, the thresholds |
| Requirements without numbers: the board's own leaks decided which carriers worked (row 54) | Each requirement is a number with a bring-up test: isolation, edge, level range, lock time |
| The host was the slow part: an 860 S/s ADC on a shared I2C bus, a PYNQ that hung (rows 29, 37) | The FPGA owns every sensor.  One node, one FPGA, one Linux, a hardware watchdog |
| Faults found on the bench that a test on existing hardware could have found first | Section 10: ten measurements on hardware already in hand, each of which settles a design choice |

Two more rules come from the task itself.

* **The latency clock starts when the prover could first know the message.**  By that definition the symbol's rise
  time is latency, and so is every filter's delay at the prover.  The verifiers' delays are calibrated out
  (`SYSTEM.md` 1); only their stability and their time stamps matter.
* **The radio's interface must not depend on the carrier.**  The radio is the hard part and takes two board turns to
  get right.  The carrier is replaceable, and the best one to buy changes from month to month.

## 2. What has been learned, in the form the plan needs

| finding | where | consequence for the next board |
|---|---|---|
| The architecture works: a carrier that never stops, a narrow loop, comparators on DC-coupled I and Q, a clockless table in the FPGA.  20.4 to 25 ns from antenna jack to antenna jack, 1 wrong in 155 billion over cables | README, LATENCY.md | keep it; keep the radio chips (MAX2871, ADL5375, ADL5380) |
| **1 of 8 already works on rev A**: the idle at full carrier on +I and the eight other points of the 3 x 3 grid, four window comparators, 105 million symbols with none wrong.  It needs 7.5 ns after the first comparator fires, and decides nothing right on the first edge | BRINGUP_LOG 4.84, 4.87, 4.90 | the grid receiver is proven; the cost of N above 4 is the wait for the edge |
| The received edge is 11.5 to 15.8 ns (10 to 90 %), against 6.6 ns modelled.  20 ns events do not decode at the default delay; 100 Mbaud is closed | 4.85, 4.86, row 20 | find the missing factor of two on rev A, then design for 3 ns |
| A decoded message reaches a pin 85 to 105 ns after it was sent: about 80 ns is the gateware's 100 MHz pipeline | row 68 | the settled decision must be made without a slow clock (section 4.3) |
| The transmitter is saturated: every point at the idle's amplitude, corners at 40 degrees, the flip at 190 | row 35 | a linear transmitter is a precondition for any grid finer than 3 x 3 |
| One axis's drive leaks 15 % into the other; the Q step arrives at half the I step; a 10 % I x Q term grows over microseconds | rows 66, 62, 38, 48 | these three errors are larger than a 5 x 5 grid's margins: find them on rev A first |
| The level is everything once locked: 4 dB more carrier makes decisions wrong, 6 dB less stops them | rows 39, 48 | an automatic level control in the FPGA, and thresholds that follow the measured points |
| The loop has two lock points with different calibrations, false locks 31 to 61 kHz away, a narrow lopsided capture range, a hold that drifts, and a 2 to 3 s recovery done by software | rows 18, 26, 31, 41, 56, 67, 71 | a loop with one lock point, closed or supervised digitally |
| The board's transmitter reaches its own receiver: 25 dB through the switch block, and every one of 2 million of its own events decided as a reply when the two carriers were 200 MHz apart; none in 100 million at 600 MHz | rows 50, 55, 70 | two antennas per link, no switch in the path, the two directions far apart in frequency, an isolation number |
| A carrier 1 dB stronger than the wanted one anywhere within 40 MHz drags the loop; the lab's WiFi made the daytime errors | rows 27, 64 | a band filter, and a loop detector narrower than the decision path |
| Receive gain 30 dB short and transmit 6 dB short at 5.8 GHz, from the layout of the LNA input and the gain blocks | rows 6, 8, 11 | the RF layout rules of rows 4 to 14; a PA for range (+20 dBm at 1 km) |
| A transceiver crossing is 62 to 64 ns on a Brain-1 and 16 to 21 ns on an UltraScale+ part; 30 m of coax adds 236 ns to a round trip and fibre about 340 | TRANSCEIVER_LATENCY.md | keep the fast path in fabric pins; radios in the lab with amplifiers at the mast for the prover |
| A colleague's board: its four detector inputs are logic buffers with fixed 0.8 / 2.0 V thresholds (a NIM or SNSPD pulse gives no count); its comparator and DAC slice the radio's envelope.  Its Pockels path is a level shifter and six paralleled ACT04 gates: 3.2 to 3.9 V into 50 ohm, 1.7 to 13 ns, about 8 typical | that project's sixth review | the detector front end is a new design, not a copy; the trigger driver can be 4 to 5 ns faster |
| The ECP5 core of ECP5-2ADC-2DAC runs on one built board: flash boot, gigabit Ethernet, a 21 ps carry-chain time stamp, an ADC-to-DAC loop in 192 ns.  No fast comparator into an ECP5, and no clockless pin-to-pin delay, has been measured on silicon | that project's bring-up log | a proven core for a carrier where latency does not count; unproven for the prover's fast path |

## 3. Idle to 1 of N: how many, and where the idle sits

### 3.1 What a grid costs

With k comparators on each axis the receiver tells k + 1 levels apart on I and on Q, so (k + 1)^2 points, one of
which is the idle.  The table assumes a linear transmitter limited by its peak amplitude, the idle at the centre of
the grid on a carrier one step high (3.2), thresholds midway between levels, and an edge that settles like a single
pole.  "Step" is the spacing between neighbouring levels at the receiver; "edge" is the 10 to 90 % rise of a
received step at the comparators.

| comparators per axis | grid | messages | bits | step, against 3 x 3 | level error a noiseless point survives | longest move | decided after the symbol starts |
|---|---|---|---|---|---|---|---|
| 2 | 3 x 3 | 8 | 3.0 | 0 dB | -6 dB, any increase | 1 level | 0.3 of the edge |
| 3 | 4 x 4, lopsided | 15 | 3.9 | -4.2 dB | -2.5 / +3.5 dB | 2 levels | 0.6 |
| **4** | **5 x 5** | **24 (use 16)** | **4.6 (4.0)** | **-4.2 dB** (-3.0 dB without the corners) | -2.5 / +3.5 dB | 2 levels | 0.6 |
| 6 | 7 x 7 | 48 (use 32) | 5.6 (5.0) | -7.0 dB | -1.6 dB | 3 levels | 0.8 |
| 7 | 8 x 8, lopsided | 63 | 6.0 | -9.1 dB | -1.2 dB | 4 levels | 0.95 |

* **Three per axis is the awkward one.**  The loop puts the idle at Q = 0, so Q = 0 must be one of the levels.  With
  an odd number of levels the idle sits in the middle.  With four levels it cannot: the levels are -1, 0, +1, +2
  steps, the grid reaches as far on its long side as a 5 x 5 does, and so it costs the same peak power for 9 fewer
  messages.  Fifteen is also not a power of two; 24 holds 16 with the eight worst points left out.
* **Noise is not the limit inside 1 km.**  With +20 dBm peak and two 24 dBi dishes the peak arrives at about -42 dBm
  (`REVB_DESIGN_SPACE.md` 1), roughly 45 dB above the noise of a 200 MHz arm (est).  Half a step of the 5 x 5 is then
  about 25 times the rms noise, where a false event an hour needs 7.5.  At 3 km it is 8: the 5 x 5 is at its limit
  and the 3 x 3 is not.
* **Level and linearity are the limit.**  A 5 x 5 point survives -2.5 dB of level error before any noise.  In the
  lecture hall a 2.3 dB drop in the beam left rev A's windows wrong for 7.5 in 100 000 challenges until they were
  measured again, and the levels swung 10 dB as the room filled (4.97).  So the level must be held to about 1 dB and
  the thresholds must follow the points, both automatically (section 4.2).  Rev A's three transmitter and receiver errors (15 %
  leak, 10 % I x Q, the Q step at half the I step) are each larger than the 12.5 % of the grid's extent that a 5 x 5
  allows.
* **Check against the bench.**  Rev A's 1 of 8 has its idle on the edge of the grid, so I moves two levels: the model
  says 0.63 of the edge after the symbol starts, 7 to 10 ns for an 11.5 to 15.8 ns edge.  Measured: 7.5 ns after the
  first comparator, which itself fires 1.5 to 2 ns in.

**Beyond 5 x 5 the return falls.**  Each further bit per symbol costs about 6 dB of margin and halves the level
tolerance, and the wait grows toward a full edge.  Comparators and FPGA pins are cheap on this board, so the limit
is the link, not the count.  **I would lay out four per axis and stop there.**

### 3.2 Where the idle sits

Rev A tried both places.

| | idle on the edge of the grid (rev A's "A8") | idle at the centre, on a carrier offset (rev A's "B3") |
|---|---|---|
| points | I and Q each at -1, 0, +1; the idle is (+1, 0) | I at pilot - 1, pilot, pilot + 1; Q at -1, 0, +1; the idle is (pilot, 0) |
| on rev A | every message right, 105 million symbols | lost: the pilot was 14 to 40 mV, the size of the Q arm's own 25 mV offset (row 59) |
| idle carrier, against the peak | -3 dB | -7 dB with the pilot one step high |
| step, for the same peak | 0 dB | -4 dB |
| moves | up to two levels on I: no first-edge decision | one level on each axis: an axis point is decided at its first crossing |
| what the symbols do to the loop | lopsided: every message pulls I down | symmetric about the idle |

The centred grid is the better receiver and the worse use of transmitter power.  It failed on rev A for a reason
that is on the fix list anyway (one mid-point, row 17), with a pilot five times weaker than proposed here.  **The
transmitter's five levels per axis and an adjustable offset make both geometries a software choice**, so the
hardware need not decide.  Section 10 tests the strong-pilot centred grid on rev A before layout.

### 3.3 The transmitter

* **Unary drive, four equal lines per axis.**  Five levels from four equally weighted lines, the idle with two on and
  two off.  Any step only adds or removes lines, so skew between pins shapes the edge and never makes a glitch
  through a wrong level, which a binary-weighted ladder does.
* **Linear, with headroom.**  The corner of a centred 5 x 5 is 11 dB above its idle.  The modulator's drive and the
  PA must be linear to the corner, checked by the board's own loopback (section 6).
* **Driven straight from the FPGA's pins** through the resistors, as on rev A without the PYNQ's 200 ohm: no buffer
  delay.  Whether each line is single-ended or a complementary pair is for the schematic, after rev A's 15 % leak
  has been found.

### 3.4 More bits without more levels

The reason for a larger N is a longer input to the prover's function.  Three verifiers at 1 of 8 give 9 bits; at
1 of 16, 12 bits.  The published bound for the single-qubit protocol grows linearly with the number of classical
bits per verifier (Bluhm, Christandl and Speelman, 2022; to check: their theorem needs about n / 2 - 5 qubits per
attacker, which is nothing at n = 3 or 4).  One symbol will not reach the dozens of bits that bound wants; several
symbols in a row will.

* With a 3 ns edge, symbols 6 to 8 ns apart are realistic by scaling: rev A, with its 12 to 16 ns edge, decodes
  20 ns events at 1 of 8 with its shortest decision delay (4.87).  Four symbols of 1 of 8 are 12 bits per verifier
  in about 30 ns.
* **It need not cost latency.**  The FPGA folds each symbol into the function as it arrives, so that when the last
  symbol lands, a small table selects among results already computed.  The delay from the last symbol to the Pockels
  trigger is the same as for one symbol.
* **It is a protocol question** which bits count as arriving "at the same time" for an attacker who can relay the
  early ones (`SYSTEM.md` 1 raised it).  The hardware consequence is simple either way: what helps is bits per
  nanosecond at the end of the challenge, so a fast edge serves both a large N and a long challenge.

## 4. The radio module

One design for every link.  Two antennas, no switch in the signal path.  About 69 mm wide (two side by side on a
ZCU102) and as long as the RF needs, 6 layers, the RF in a line away from the connector, a can over the receive
chain and over each synthesizer.

### 4.1 Kept, changed, added

| block | kept from rev A | changed or added | why |
|---|---|---|---|
| synthesizers | two MAX2871, TCXO, VCXO | separate supplies and cans; outputs in the RF net class with pull-ups at the pins; reference out as 10 MHz and PPS; reference in through a software mux | rows 4, 12, 49, 57; Q3; row 45 |
| transmitter | ADL5375 | unary 5-level drive per axis with an offset (3.3); a PA or front-end module after the modulator; the reference's copper away from the baseband | rows 1, 5, 35, 44, 66 |
| receiver RF | LNA, PE43711 attenuator, gain blocks, ADL5380 | the LNA input laid out as its data sheet draws it; a three-position filter bank ahead of it (low sub-band, high sub-band, whole band); a limiter; separate 5 V islands for transmit and receive, chokes bypassed at their pads; a low-pass at the demodulator's outputs | rows 8, 10, 11, 13, 43, 70 |
| arms | fully differential amplifiers on I and Q | bandwidth chosen by a switch (about 100 and 250 MHz); every common mode from one buffered mid-point; outputs buffered to the ADC and to two 50 ohm monitor jacks | rows 17, 20, 34 |
| fast comparators | the window idea | **eight windows, four per axis**, each with its own DAC threshold, an RC at the pin and switched hysteresis; one sign comparator on I for bit streams.  LVDS outputs: TLV3604 (0.8 ns) or TLV3801 (225 ps, to check: its inputs must sit 1.5 V above its negative rail) | section 3; rows 36, 40; R5, Q6 |
| carrier loop | the analog integrator and VCXO, fitted as the fallback | **the loop closed in the FPGA is the primary** (Jason left the choice open, 2026-11-25): a 16-bit DAC on the VCXO driven from the ADC's samples; an analog switch selects the analog loop instead; a reset switch across the integrator.  The digital loop has one lock point and holds exactly; the analog one is known to lock, and costs a switch and an op-amp to keep | rows 29, 31, 56, 71; U4 |
| level | | the FPGA steps the attenuator from the ADC's idle level; an RF log detector after the LNA for an unlocked reading and a signal-strength bar | rows 39, 48; U1 |
| ADC | | a dual 12-bit converter at 65 to 125 MS/s with 500 MHz or more of input bandwidth and a multiplexed 1.8 V bus on about 14 pins (AD9231 class, to check; the AD9238 on the ECP5 board is a 3.3 V part) | U2; section 6 |
| detectors and triggers | | two detector inputs and four trigger outputs (section 5), at the connector end under their own can | Jason, 2026-11-25 |
| self-test | | RF switches that route the transmit coupler into the receive input through a pad, and terminate both antenna jacks | Q7; section 6 |
| housekeeping | | every setting from software (no jumpers), current monitors, temperature, a multiplexed test jack, status LEDs | Q1 to Q11, U1 |
| power | | 12 V from the connector or a jack; the 5 V path sized; the hot spot at the demodulator given copper | rows 2, 3 |

### 4.2 The slow loops, in the FPGA

All four run from the same ADC samples of I and Q, taken between symbols.

| loop | rev A | next board |
|---|---|---|
| carrier | hard-limited Costas loop, analog, two lock points | a plain phase lock on the idle carrier: Q is driven to zero with I positive, so there is one lock point and no side to learn.  The FPGA holds it during a symbol, sweeps it to acquire, and detects a false lock from the rotation of I and Q.  The ADC's 100 to 200 ns of pipeline is nothing to a 3 kHz loop |
| level | set once at setup by software | attenuator steps of 0.25 dB hold the idle within 1 dB, continuously |
| offsets | DAC trims found by sweeps | read directly: the arms' centres with the carrier off, the idle's place with it on |
| thresholds | swept and learned in 11 minutes, per lock point | each settled symbol is sampled by the ADC; the thresholds are kept midway between the measured points, or lower on the edge to buy time, as rev A's windows at 0.2 of the step bought 3 ns |

The ECP5-2ADC-2DAC board can prototype the first two on rev A now (section 10).

### 4.3 The fast path in the FPGA

* **A settled decision without a clock.**  The first comparator to move starts a delay of a nanosecond or two, made
  from calibrated delay elements in the I/O ring.  When it ends, the table's output is let through.  The wait is a
  register setting equal to the edge's settling time, not a pipeline of clock periods.  Rev A's equivalent took
  eight 10 ns clocks.
* **The function of three radios** is a table: 9 to 12 bits in, the Pockels lines out, two or three levels of logic.
* **The answer** goes from a detector's comparator through one table to the unary lines of all three transmitters.
* **Beside it, a clocked copy** samples every comparator at 1 Gs/s or more and stamps each edge with a carry-chain
  time (21 ps a code was measured on the ECP5 board).  It checks the clockless decision, vetoes, counts, and gives
  the verifier its timing.

### 4.4 The interface

FMC LPC, on the 68 user pins.

| signals | pins |
|---|---|
| nine comparators, LVDS (eight windows and the sign of I) | 18 |
| two detector inputs, two thresholds each, LVDS | 8 |
| eight unary transmit lines | 8 |
| four trigger outputs | 4 |
| ADC bus and clock | 14 |
| SPI, loop hold and reset, enables (the rest behind an I2C expander) | 10 |
| **total** | **62 of 68** |

The recovered reference goes to the carrier on the connector's clock pair.  The FMC's own I2C carries the module's
identity and its calibration.

* **The I/O voltage is 1.8 V or 2.5 V, whichever the carrier gives.**  A ZCU102's FMC pins are on 1.8 V banks.  A
  ZC706's and a ZedBoard's are on 7-series banks that terminate LVDS on the chip only at 2.5 V (to check against
  each board's guide).  The comparators' LVDS outputs do not care; the ADC's bus, the SPI parts and the unary lines
  must work at both, and the transmit level then scales with the carrier's voltage and is calibrated.
* **Mechanics.**  Single width (69 mm), nothing tall on the side that faces the carrier, the RF end overhanging the
  carrier's edge on its own standoffs.  The FMCOMMS5 that did not fit Jason's ZCU102 is a double-width board that
  spans both sites; Analog Devices' own instructions for that pair call for two FMC spacers.  A single-width module
  stays inside each site's standard outline, but **measure the tall parts beside and between the two sites on the
  actual board before the outline is drawn**, and whether two modules clear each other side by side.

## 5. The field I/O: detectors and Pockels cells

**Detector inputs** (two per module, so six at a three-radio prover).

* 50 ohm or high impedance by a switch, DC coupled, either polarity, clamped.  Range about -1.5 to +3.3 V at the
  jack, so it takes an SNSPD driver's analog pulse, NIM (-0.8 V), and LVTTL through a divider.
* Two fast LVDS comparators per input, each with a 12-bit or finer threshold.  The low one times the pulse; the
  high one qualifies it, and the time between the two corrects the timing for pulse height.
* Straight into the FPGA.  With the board the first thing to see the analog pulse, the comparator's 0.2 to 0.8 ns
  replaces a separate discriminator, its output stage and a cable.
* **To measure before the schematic**: the actual pulse from the SNSPD driver and from the APD modules (amplitude,
  polarity, rise, baseline), on a scope.  Nothing in the repositories records one.

**Trigger outputs** (four per module: "on" and "off" for two cells, or four general fast outputs).

* The BME driver wants 3 V or more into 50 ohm (4 V better), a rising edge, 50 ns or longer.
* A colleague's path (a level shifter and six paralleled ACT04 gates) is about 8 ns.  A gate driver of the LMG1020
  class is 2.5 ns typical with sub-nanosecond edges at 5 V (to check: its input threshold against a 1.8 V pin).  That
  is 4 to 5 ns off the challenge leg.
* Outputs low at power-up and whenever the FPGA is unconfigured; the "on" and "off" lines of a cell interlocked in
  hardware.

**The answer, and "no click".**  `SYSTEM.md` has every answer leave at one fixed time after the detection window,
because "no click" cannot be known sooner.  The alternative is that "no click" is simply the idle (no message), so a
click goes to the transmitters the moment the detector fires.  Jason, 2026-11-25: probably acceptable, but protocols
are often explicit for subtle reasons; does an adversary gain?

My reasoning, which is not a proof and should go to the theory side:

* **In the model, silence is one more symbol.**  An attacker who can send "no click" on time can equally stay
  silent on time, and the reverse.  Nothing is gained, **provided the verifiers count silence by the same rules as
  an explicit "no click":**
  1. an answer at one verifier and silence at another is a wrong answer, not a loss;
  2. every round is counted.  A round the prover calls "invalid" (it did not decode the challenge) counts as
     "no click" against the loss the verifiers tolerate.  If such rounds were simply discarded, an attacker would
     call "invalid" every time its guess was wrong, and `SYSTEM.md`'s "which the verifiers discard" would be that
     hole;
  3. an answer outside its time window is wrong, not a "no click".
* **What an explicit "no click" buys** is not security in the model but evidence: every round, not only the few
  with a photon, shows that the radio loop closed at the right time; and a symbol the radio missed is told apart
  from a photon that was lost, so the radio's own misses do not inflate the loss the security bound depends on.
* **What it costs in time** is at most the width of the detection window.  The click-triggered answer leaves when
  the detector fires; the explicit one leaves when the window closes, a nanosecond or two later for a window set by
  detector jitter and the stations' synchronization.
* **So: both, in gateware, explicit by default.**  The hardware is the same.  A variant in which the prover first
  commits to having received the photon needs one more timed message, which is also only gateware.

## 6. The board as its own scope

* **Edges, by equivalent-time sampling.**  The ADC runs freely at 65 to 125 MS/s.  Each sample is tagged with its
  time since the last event, known to tens of picoseconds from the time stamp.  The far end's clock is unrelated, so
  over a few thousand events the samples fill in I(t) and Q(t) around a symbol at the ADC's input bandwidth (500 MHz
  or more), with no fast converter.  This is what a sampling scope does, with the randomness supplied by the two
  ends' crystals.
* **The constellation**: the same samples taken after the settle time, one cloud per message, with the thresholds
  drawn on it.
* **The comparators as a cross-check.**  Sweeping a threshold and counting gives the 50 % point of each comparator
  at each instant, which is the voltage that comparator itself sees, offsets included.
* **The outgoing signal.**  The self-test switches put the transmit coupler into the receiver, with the receive
  synthesizer on the transmit frequency: the board then reads its own transmitted constellation, compression and
  leak included.  It interrupts the link, so it is a start-up and scheduled check.  A log detector on the coupler
  watches the transmit power all the time.
* **Timing.**  Every trigger sent, every detector edge and every comparator edge is time-stamped, so the board
  reports the Pockels and detector delays of its own chain.

The existing page, link daemon, self-test and learning step read registers through one bus class
(`gateware/driver/costaslink.py`), so they move to any carrier that runs Python.

## 7. The carrier

What the job needs: three slots of about 62 signals, some 14 LVDS pairs each on fast banks; Linux on the node;
no serial transceivers (they are 16 to 64 ns a crossing).

| | pin to pin, comparator in to drive line out | slots | Linux | to buy, 2026-11-25 | role |
|---|---|---|---|---|---|
| PYNQ-Z2 (rev A) | **5.0 to 6.25 ns measured**, through 3.3 V pins | one, single-ended | PYNQ | in hand | the reference |
| **ZCU102** (one in hand, perhaps two) | est 2.5 to 3.5 ns; **to measure** | two FMC sites (to check: how many pairs the second carries, and the clearances of 4.4) | yes | **in hand** | first carrier: bring-up, a two-verifier prover, a verifier |
| **ZC706** (a spare in hand) | 7-series, faster fabric than the PYNQ's; to measure | two FMC sites, one HPC and one LPC, at 2.5 V | yes | **in hand** | a verifier with two radios |
| **ZedBoard** (in hand) | the PYNQ-Z2's own chip family (XC7Z020): rev A's gateware is written for it | one FMC LPC site, at 2.5 V | yes | **in hand** | a one-radio station; the easiest first port of rev A's gateware |
| our carrier with a Kria K26 | as the ZCU102 | 116 fast pins and 69 slow: **three slots fit**, 114 fast pins used, with the three slots sharing one SPI bus on the slow side (to count again at the schematic) | Ubuntu and PYNQ | production modules 26 weeks at every distributor checked; a KV260 kit's module is in stock at $308 (no eMMC, not for production); the module's connectors were out of stock, due in December | the three-slot node, if UltraScale+ is wanted in it |
| our carrier with an ECP5 on it | est 6 to 8 ns (place-and-route says 3.0 to 3.9 ns inside, plus pads); **never measured** | LVDS inputs on two sides of the part only; a 381-ball package for three slots | no: a small computer beside it | the 25F in 256 balls is proven on a built board; the 381-ball part is not | verifiers, where latency does not count |
| a Trenz 4 x 5 cm UltraScale+ module | as the ZCU102 | 132 fast pins (to check): two slots | PetaLinux | not checked | a two-radio verifier |
| Brain-1, SYZYGY | 7-series class | 28 pins a port: the module does not fit | PetaLinux | in hand | not for this module |

The Kria rows are from a module survey done on 2026-11-24 and 25 in a sibling project (local, unpublished).  It
also lists what a K26 carrier needs: power sequencing, press-fit standoffs, a heat sink for 7.5 W, about $106 to 147
of parts.

**Recommendation.**

1. Bring the module up on the ZCU102.  Nothing has to be bought or designed for that but the module.
2. **A two-verifier experiment needs no carrier of ours.**  The prover on a ZCU102 (two radios), one verifier on the
   second ZCU102 or the ZC706 (two radios: one to the prover, one to the other verifier), the other on the ZC706 or
   the ZedBoard.  Six radios, on boards already in the lab, across the lab or outdoors.
3. Measure the pin-to-pin delay on the ZCU102, the ZC706 and the built ECP5 board (section 10).  If the difference is
   the estimated 3 to 5 ns a pass, an ECP5 costs the prover 6 to 10 ns a turnaround and is the wrong part there.
4. **Our carrier is needed for two things only**: a third radio on the prover's FPGA, and a station small and rugged
   enough for a roof.  Design it after the module works, around what the measurement and the market then say.  My
   expectation is a K26.
5. The verifiers do not need the prover's FPGA.  One carrier design for every node is still simpler than two, unless
   the K26 cannot be had.

**The KV260 kits** (Jason, 2026-11-25: "will eventually want to make our own carrier and move the K26 module to
that, correct?").  Yes.  A KV260 is a K26 module on AMD's own carrier, which has no FMC site: a Pmod, camera
connectors, Ethernet, USB and an SD slot.  The radio module cannot plug into it.  What two kits give now:

* the K26's Linux and PYNQ running on a desk, so the page, the link daemon and the driver can be ported before our
  carrier exists;
* the fabric itself for the timing work (the settle strobe, the time stamps), though only a few of its fast pins
  reach a connector;
* two modules to move onto our first two carriers.  The kit's module has no eMMC, so our carrier needs an SD slot;
  it comes off its jack-screw standoffs; AMD says to use production modules on custom carriers, so this is for
  prototypes.

At $308 each against 26 weeks for a production module, two kits are cheap insurance and I would buy them.  They are
not urgent: nothing before step 4 above waits for them.

## 8. Three links at one site

* **Edge against spectrum.**  A band-pass of width B passes a step with a rise of about 0.7 / B: 250 MHz for 3 ns,
  125 MHz for 6 ns.  A filter's own delay is added to the prover's turnaround on top of that (17 ns for an 80 MHz
  fourth-order channel, `SYSTEM.md` 4).  The prover has three links in and three out.  They do not fit side by side
  in 5.15 to 5.85 GHz at 250 MHz each.
* **What the bench says.**  A board's own transmitter must be 500 MHz or more from its receiver (row 70).  A
  carrier within 40 MHz and 1 dB stronger takes the loop (row 27).  Every WiFi channel was in use in the lecture
  hall (4.96).
* **The plan.**
  1. The two directions in separate sub-bands 500 MHz or more apart, each radio's filter bank set to its receive
     sub-band.
  2. The three links of one direction share a sub-band and are told apart by the dishes' patterns and by
     polarization.  If that gives 20 to 30 dB (to measure), the other verifiers arrive at 3 to 10 % of the idle,
     and their symbols arrive at the same instant by design.  The 3 x 3 has room for that.  The 5 x 5 may not.
  3. The arm's bandwidth is switchable, so a crowded site can trade a few nanoseconds for isolation link by link.
* **Other bands.**  The synthesizers, modulator and demodulator cover 0.4 to 6 GHz, so only the LNA, PA and filters
  tie the module to 5 GHz.  At E-band (`PLAN.md` 19) spectrum stops being the constraint; that is a different RF
  head on the same baseband, and not this board.
* What may be radiated where is Jason's to settle; the board tunes where it is told.

## 9. The prover's time, as targets

On the board, for the next module on an UltraScale+ carrier (all est until measured):

| leg | piece | ns |
|---|---|---|
| challenge: receive jack to trigger jack | filter (whole-band position), LNA to demodulator | 2 |
| | the edge to its last threshold: 3 x 3 / 5 x 5 at a 3 ns edge | 1 / 2 |
| | comparator | 0.2 to 0.8 |
| | FPGA: pin, settle strobe, table, pin | 3 to 3.5 |
| | trigger driver | 2.5 to 4 |
| answer: detector jack to transmit jack | comparator | 0.2 to 0.8 |
| | FPGA | 2.5 to 3 |
| | unary drive, modulator, PA, lines | 2 to 2.5 |
| **both legs** | | **about 14 to 18** |

For comparison: rev A measures 20.4 to 25 ns for one pass at 1 of 4 with no detector and no trigger, and
`SYSTEM.md` models 46 to 72 ns for rev A doing both legs.

Off the board, unchanged and larger (`SYSTEM.md` 1, est): the Pockels driver and cell 25 to 55 ns, the detector and
its amplifiers 10 to 20 ns, a metre of cable 4 ns each time it is used, and 236 ns for 30 m of coax to the roof and
back.  A nanosecond is 15 cm of position.

## 10. Measure first: ten tests on hardware in hand

| # | test | on | settles |
|---|---|---|---|
| 1 | **Where rev A's edge goes**: a fast step into each stage in turn (the modulator's baseband, the demodulator's input from a generator, the arm alone), I MON at 50 ohm | rev A, scope | the arm's design and the 3 ns target (0.4, 3.1) |
| 2 | **Pin to pin**: an LVDS edge in, one table, a pin out, on a ZCU102 fast bank and on ECP5-2ADC-2DAC board A | pulse generator, scope | the carrier's FPGA (7) |
| 3 | **The BME driver**: trigger edge to optical switching, its jitter, and how fast an edge it needs | a colleague's board when it arrives, a photodiode | the largest unknown in the chain (9); the trigger driver (5) |
| 4 | **Detector pulses** on a scope: the SNSPD driver's output and each APD module's | the detectors | the detector front end's ranges (5) |
| 5 | **A second carrier**: one link's errors at 1 of 8 against an interferer 10 to 40 dB down, 0 to 300 MHz away, with and without events of its own | two rev A boards and the B210 | the channel plan and how large N can be (8) |
| 6 | **Dish isolation**: one dish's transmit jack to its neighbour's receive jack against angle and polarization | dishes, VNA | 8's 20 to 30 dB |
| 7 | **The centred grid with a strong pilot**, the loop as a plain phase lock on Q (rev A's loop-select line), the pilot a half to one step | two rev A boards, cabled | the loop and the idle's place (3.2, 4.2) |
| 8 | **The three errors**: the 15 % axis leak, the Q step at half the I step, the 10 % I x Q term | rev A, B210, scope | whether a 5 x 5 is possible with these chips (3.1) |
| 9 | **Two symbols in a row** at 1 of 8, 50 ns apart, decoded as six bits; and the windows set low for an early decision | two rev A boards | 3.4, and gateware for the settle strobe |
| 10 | **A digital loop and level control on rev A**: I MON and Q MON into the ECP5 board's ADCs, its DAC onto rev A's loop offset, the attenuator from its FPGA | rev A, ECP5-2ADC-2DAC | 4.2, before any of it is on a new board |

Tests 1, 2, 7 and 8 gate the module's schematic.  Tests 3 and 4 gate section 5.  Tests 5 and 6 gate the channel
plan.

## 11. Order of work

1. **Now**: section 10, on what is on the bench.  A colleague's boards, when they arrive, give test 3 and practice
   with the Pockels and detector lines.
2. **The module's schematic and layout**, in a repository of its own, with rev A's generator scripts and the release
   gates rev A lacked (the RF detour check, the power-pin audit).  Two or three boards.
3. **Bring-up on the ZCU102**: one module, then two as a two-verifier prover with detectors and a Pockels cell.
4. **The mast-head amplifier unit** (`REVB_DESIGN_SPACE.md` 4.3): the module's PA and LNA section on a small board,
   two coax per link.
5. **The three-slot carrier**, when the module works and test 2 has chosen its FPGA.
6. **Ten modules and four nodes.**

## 12. Decisions (Jason, 2026-11-25)

| question | answer |
|---|---|
| The radio as an FMC module, the FPGA on a carrier | **Yes.**  One module is one receiver and transmitter with its detector inputs and four trigger outputs; test one or two on the ZCU102, and on the ZC706 and ZedBoard as links; the carrier (a Kria module broken out to three FMC sites, power, housekeeping) comes later |
| Comparators per axis | **Four** |
| Detector and trigger I/O | **On every radio module**, so they can be tested on FMC boards before the carrier is built |
| The carrier loop | "Whatever would be best": closed in the FPGA, the analog loop fitted as the fallback (4.1) |
| "No click" as the idle | Probably acceptable; asked whether an adversary gains.  Section 5: not if the verifiers count silence strictly; both ways in gateware, explicit by default |
| Two KV260 kits | Willing to buy.  Section 7: worth having, not urgent |
| The band | "Be creative": 5 to 6 GHz was chosen for its cheap, good antennas; other bands are welcome if they come with a plan for antennas.  Answered in the module's own project (below), `docs/research/BANDS_AND_ANTENNAS.md`: the module stays at 3 to 6 GHz, another band goes in a converter at the mast, 10.0 to 10.5 GHz first |
| Roof or lab (the same day, later) | Boards without optics go on the roof beside the antennas.  The prover and verifier 0 keep theirs in the lab, with two foam coax per link carrying RF and nothing active on the roof at first.  The module's project, `docs/ROOF_AND_LAB.md` |

Still open: the ZCU102's clearances (4.4), the second ZCU102, and section 10's tests.

**The module now has a project of its own**, `CostasLink-FMC`, beside this repository (not yet published).  Its
`PLAN.md` is the specification and supersedes sections 4 to 7 here where they differ; this document stays as the
study that led to it.

## Not verified

* The ZCU102's pin counts on its two FMC sites, and its pin-to-pin delay.
* The TLV3801's input range on a single supply, the AD9231's input bandwidth and bus timing, the LMG1020's input
  thresholds: read from search results today, not from the data sheets.
* The exact qubit bound of the 2022 paper.
* Stock and price of every part named.  None has been checked against JLCPCB's library.

## Sources

* This repository: `bringup/REVB.md`, `bringup/BRINGUP_LOG.md` (4.84 to 4.97), `bringup/LATENCY.md`,
  `bringup/QPV_TIMING_REVIEW.md`, `bringup/FINDINGS.md`, `docs/SYSTEM.md`, `docs/HOSTS.md`,
  `docs/REVB_DESIGN_SPACE.md`, `docs/TRANSCEIVER_LATENCY.md`.
* The ECP5-2ADC-2DAC project's bring-up log and rev B list; the SyzygyRadioBoard project's design reviews and pin
  audit; a sibling project's Kria and module surveys of 2026-11-24 and 25.
* TI: [TLV3801 / TLV3802](https://www.ti.com/document-viewer/TLV3801/datasheet),
  [LMG1020](https://www.ti.com/document-viewer/LMG1020/datasheet).  Analog Devices:
  [AD9231](https://www.analog.com/en/products/ad9231.html).
* Bluhm, Christandl and Speelman, "A single-qubit position verification protocol that is secure against multi-qubit
  attacks", [arXiv:2104.06301](https://arxiv.org/abs/2104.06301), Nature Physics 18 (2022).
