# FPGA transceivers measured: fibre to the roof, an SFP radio head, and E-band radios (2026-11-21)

Written by Claude (Fable 5.2) in the Quantum-FPGA transceiver session of 2026-11-20/21, not in this repository's
chat log.  Jason: the transceiver work on the Brain-1s and the ZCU102 was done to answer two questions for the next
CostasLink (a SYZYGY pod, or a board that takes a Kria SOM).  One: the antennas are on the roof, far from the
Pockels cells and detectors, and 5.8 GHz coax is lossy; if a pair of Brain-1s or Kria SOMs carried the signals over
fibre between a roof radio head and the lab, how little latency could that path add?  Two: is a radio head that
talks directly to an SFP worth building, something dumber, like the E-band products some high-frequency traders
might lend us, and how does the CostasLink compare with those in latency and distance?

This fills in the numbers [`REVB_DESIGN_SPACE.md`](REVB_DESIGN_SPACE.md) section 4 left "to measure".  Every
transceiver figure here was measured on the bench on 2026-11-20/21 (`Quantum-FPGA/Brain-1_Jason/README.md` and
`Quantum-FPGA/ZCU102_Jason/README.md` hold the method and transcripts); everything about optical modules, a
1-bit radio head and the commercial radios is from data sheets, vendors' pages or reasoning, and says so.

## 1. The answers

1. **A transceiver crossing costs 62-64 ns on the Brain-1 and 16-21 ns on an UltraScale+ part.**  That is one
   direction, from the register that feeds the transmitter to the register after the receiver, with nothing between
   them.  REVB 4.3 guessed 40-60 ns per crossing for the Brain-1's GTP and counted four; it is two per round trip, at
   62-64 ns each.
2. **Over 30 m the fibre costs more than the transceivers, and coax is faster than either.**  Fibre is 4.9 ns/m
   against LMR-400's 3.9.  P2 (RF over coax, a mast-head amplifier) stays the lowest-latency way to bridge roof and
   lab: 236 ns for the round trip, against about 330 ns for fibre with UltraScale+ transceivers and about 430 ns
   with Brain-1s.  Fibre's case is loss, isolation and lightning, not latency.
3. **If a transceiver is in the fast path at all, it should not be the Brain-1's.**  A Kria K26's GTH is three
   times faster (21 ns measured, in the configuration a K26 accepts, on a ZCU102).  If the transceivers only carry
   telemetry, the Brain-1 is fine.
4. **A computed reply through two transceiver crossings works and is repeatable**: 4 bits out, an XOR of them back,
   in 151 ns between two Brain-1s and 59-61 ns round a ZCU102's cable loop, with no wrong answer in 228 and 249
   million trials.  Idle-plus-rare-event signalling needs two things the wizard does not give you, in section 3; and
   between two boards the reply's timing carries about 0.2 ns of the answer's value, also in section 3.
5. **A "dumb" SFP radio head is plausible only as 1-bit RF**, with the transceiver as a 10-16 GS/s 1-bit DAC and
   sampler, and that needs UltraScale+ rates: the Brain-1's 3.75 Gb/s cannot reach 5.8 GHz.  Nothing of it is tested.
6. **The E-band radio whose latency its maker publishes is slower than the CostasLink by about four times per
   turnaround**, before the serializer it needs at each end: 83 ns a link against 20-25 ns.  It buys kilometres and a
   licence path.  At 5 km its latency is small beside the flight time; on a campus it is not.

## 2. What was measured

All in raw mode (no 8b/10b), both elastic buffers bypassed, receive logic on the recovered clock.

| transceiver | line rate, word | word clock | one crossing, inside the chip | one crossing through the cable | reply round trip (section 3) | trials, wrong |
|---|---|---|---|---|---|---|
| Brain-1, GTP (XC7Z012S-1) | 3.75 Gb/s, 16 bits | 234.4 MHz | 62-64 ns (234-241 bit times) | 67.5-72 ns, 1 m | **151.0 ns** mean, 145-154, two boards | 228 million, 0 |
| ZCU102, GTH (XCZU9EG-2) | 12.5 Gb/s, 32 bits | 390.6 MHz | **20.7 ns** (259 bit times) | 32.7 ns, 2 m | 69.1-71.7 ns, one board | 193 million, 0 |
| ZCU102, GTH | 8.125 Gb/s, 16 bits | 507.8 MHz | **18.6 ns** (151 bit times) | 30.5 ns, 2 m | 65.0-67.0 ns | 248 million, 0 |
| ZCU102, GTH | 16.25 Gb/s, 32 bits | 507.8 MHz | **16 ns** (258-263 bit times) | 28.2 ns, 2 m | **59.1-61.1 ns** | 249 million, 0 |

* "Inside the chip" is the transceiver's near-end loopback: both digital pipelines, the serializer and the
  deserializer.  The cable, the board traces and the analog ends add 6-7 ns for the Brain-1's 1 m cable and 12.0 ns
  for the ZCU102's 2 m.
* The 12.5 Gb/s, 32-bit, 390.6 MHz row is the fastest configuration the transceiver wizard accepts for a Kria K26
  (section 8 of the Brain-1 README): it stands in for a K26, measured on a ZCU102.
* 8.125 Gb/s is the highest rate with 16-bit words; ordinary 10G SFP+ optics should pass it (not tried).  16.25 Gb/s
  needed transmit emphasis over the ZCU102's traces and 2 m of cable and is at their limit (one PRBS-31 check in
  three showed an error ratio of 4 x 10^-11 on one lane); it also wants faster optics.
* The reply's spread: between two boards the answer waits up to one word clock (4.27 ns) for the answering board's
  transmit clock, because the two crystals differ (9 ppm here).  Round one board's loop both lanes share a clock and
  the delay is fixed; the range quoted is the measurement's one-word resolution.
* Only passive copper cables were used.  **No optical module was measured.**

## 3. What it takes to send an event through a transceiver

The reply test sends an 8-bit frame (a 4-bit flag and 4 data bits) on an otherwise idle `0101...` line, decodes it in
one LUT level at the far end, looks the answer up, and sends it back the same way.  Four things made it fast and
reliable, and each applies to any roof-to-lab link:

1. **The frame is made to arrive in the last bits of a received word**, so the word is handed over the moment the
   frame's last bit is in.  In raw mode the receiver's word boundary lands on an arbitrary bit after each reset:
   between two boards, reset the receiver until it lands right (1-103 tries); where both ends share a clock and the
   boundary does not move, start the frame at the bit position that makes it end right.
2. **The answer crosses from the recovered clock to the transmit clock as one-hot lines through a single flip-flop.**
3. **On the GTH the receive equalizer must be frozen.**  It adapts within milliseconds; on an idle tone it retunes
   for the tone, and then a quarter of the frames were misread at 12.5 Gb/s.  Adapt on PRBS-31, then hold.
4. **Unplugging the cable moves the word boundary.**  A link that must stay up has to watch for it and realign.

**Two things about the reply's timing between two boards, both measured on the Brain-1 pair.**  The mean reply time
differs by up to 0.18 ns between the 16 possible answers, because each answer takes its own route between the two
clock domains: the answer leaks into the timing at that level unless the routes are matched.  And about one reply in
seven million arrived one word clock (4.27 ns) late, always correct, for the two answers with the slowest routes: the
clock-domain crossing going the long way under timing noise of roughly 70 ps rms.

Not built: carrying an event's *arrival time* to better than a word.  The transmitter places a frame on a word
boundary (2-4 ns steps).  Placing it at the bit the event arrived in, and decoding at any bit offset, would carry time
to one bit (62-267 ps) at the cost of up to one word of waiting.

## 4. Fibre to the roof

The round trip between the roof and the lab is added to the prover's turnaround in full.  For 30 m, REVB 4.3's case:

| | medium, both ways | electronics, both ways | total added | basis |
|---|---|---|---|---|
| **P2**: RF over coax, mast-head LNA and PA | 2 x 118 ns (LMR-400, 3.9 ns/m) | about 1 ns | **236 ns** | this repository's figures |
| P1: bits over fibre, Brain-1 each end | 2 x 147 ns (4.9 ns/m) | 2 x 63 ns measured, plus the modules | **about 425 ns** | REVB guessed 450-550 |
| P1 with a K26 each end | 2 x 147 ns | 2 x 21 ns measured on a ZCU102 | **about 340 ns** | |
| P1 with ZCU102-class GTH at 508 MHz | 2 x 147 ns | 2 x 16-18.6 ns | **about 330 ns** | |
| fibre with the SFPs as bare converters, no serializer | 2 x 147 ns | a few ns (est) | **about 300 ns** | needs a DC-balanced line code in discrete logic; not designed |

* An SFP+ module without a retimer is a laser driver one way and a photodiode with a limiting amplifier the other;
  I expect well under 1 ns each, but that is an expectation.  **Measure it**: put optical modules and a patch fibre
  where the copper cable is and run `sw/host/xor_link.sh` or `lat_stats.py` again; the tools need no change.
* Add a fabric clock or two at each end for whatever the roof FPGA does with the radio's decision.
* Where the fibre is short the transceivers dominate, and where it is long the glass does.  They are equal at 13 m
  for Brain-1s and at 3-4 m for the GTH.
* The transceivers cannot make fibre beat coax: glass is 1 ns/m slower.  Hollow-core fibre is close to 3.4 ns/m and
  is what trading firms use for that reason; over 30 m it would save about 90 ns of the round trip.  I have not
  looked into buying 30 m of it.

So the measurements do not change REVB's choice: **P2 for the prover**.  They do sharpen the alternatives: fibre with
K26-class transceivers costs about 100 ns more than coax at 30 m, not 200-300 ns, which may be a fair price where the
coax run is the problem (a longer run, a building where a mast-head unit's power or lightning protection is awkward);
and for V0, whose latency does not count, the Brain-1's 63 ns is irrelevant.

## 5. A radio head that talks directly to an SFP

Three things could be meant, in order of how little is on the roof.

**(a) An FPGA at each end, bits over fibre.**  This is P1, costed above.  The roof end still carries the whole radio.

**(b) The radio's comparators and ladder drive the fibre without a serializer.**  An SFP+ module passes edges, not
levels: it is AC-coupled and its receiver chatters on a quiet line, so the line must carry a balanced signal all the
time.  The CostasLink's own idea fits: an idle square wave whose phase flips for an event, made by a clock and one
fast XOR gate at the roof and undone by a delay and an XOR in the lab.  A few ns of electronics, no transceiver
latency at all, and the lab FPGA reads edges as rev A does.  Not designed here; PLAN.md section 19 has the same
thought for CML logic.

**(c) 1-bit RF over fibre: the head is a filter, an amplifier and a limiter.**  A transceiver in raw mode is a 1-bit
DAC and, with its clock recovery held, a 1-bit sampler.  At 16.25 Gb/s a bit pattern can *be* a 5.8 GHz carrier with
phase steps placed to 62 ps; the head's SFP turns the light back into that waveform, a band-pass filter and the PA
do the rest.  On receive, LNA, filter and a limiting amplifier drive the head's SFP, and the lab's transceiver
samples the result; the carrier tracking, the windows and the decision become arithmetic on bits.  The roof has no
synthesizer, no mixer, no Costas loop and no FPGA.

* It would add about one transceiver crossing to each direction (16 ns at 16.25 Gb/s) plus the detection logic, so a
  turnaround in the region of rev A's 20-25 ns, by estimate.
* It needs the rate.  5.8 GHz is under half the bit rate only above 11.6 Gb/s; a K26 at 12.5 Gb/s has 2.2 samples a
  cycle, a ZCU102-class part 2.8.  **The Brain-1's 3.75 Gb/s cannot do it** without a mixer, and its 63 ns crossing
  would triple the turnaround anyway.
* It is phase-only: one bit carries no amplitude, so the windows of the comparator receiver have no equivalent, and
  how a limiter and a 1-bit sampler behave against interference is unknown.
* The optics must pass the raw stream: 10G SFP+ modules stop near 11 Gb/s and most 25G modules contain retimers
  locked to their own rate.
* REVB 4.2 already called the receive side "the unproven half".  It still is.  What is new is that the transmit
  half's building blocks (arbitrary bit patterns switched on a word boundary, error-free at 16.25 Gb/s) and the
  crossing's latency are now measured, and that the cheap experiment of REVB 4.4 can be run on the ZCU102 that is
  already on the bench instead of a KR260: the gateware and tools exist.

## 6. Against the E-band radios

From E-Band Communications' own pages (e-band.com, read 2026-11-21); nothing here was measured.

| | CostasLink rev A, measured | E-Link LLEAP, as published |
|---|---|---|
| band | 4.4-5.5 GHz used (5.8 designed) | 71-76 / 81-86 GHz, FDD |
| what it carries | events: idle to 1 of 4 or 8 | 1.25 Gb/s, QPSK, 1000 MHz channel, through an SFP (Ethernet) |
| latency of the radio | **20-25 ns turnaround**, antenna jack in to jack out, decision included | **41.5 ns per unit, 83 ns per link** one way |
| transmit power, sensitivity | +4 to +8.5 dBm now, +20 dBm budgeted; fast path -81 dBm (model) | +26 dBm; -60 dBm at 10^-6 |
| antennas | 24 dBi grids, 30 dBi dishes | 45 / 51 / 54 dBi (30 / 60 / 120 cm), 0.8 to 0.3 degree beams |
| range | 16 m tested; 1 km budgeted (REVB) | the sister 1000Q-FP: "exceed 3 mi / 5 km for 99.99% availability" |
| weather, licence | none to speak of; amateur or Part 15 / Part 5 | rain fade; Part 101 light licence |

* **For the prover the comparison is one-sided.**  Its turnaround through a pair of these radios is the two units'
  83 ns, plus a serializer and deserializer to speak 1.25 Gb/s to them.  At that rate one transceiver crossing is
  about 120 ns on a GTH with 16-bit words (150 bit times of 0.8 ns) and about 190 ns on the Brain-1's GTP, by scaling
  the measured bit times.  So 200-300 ns, against rev A's 20-25 ns measured (and the 13-23 ns SYSTEM.md plans for
  rev B's whole board).  The variant (b)
  above would avoid the serializer if the radio accepts a phase-flipped idle; whether its regenerator does is not
  stated.
* **For distance it is the other way round.**  At 5 km the flight is 16.7 us each way and 200-300 ns is under 2 % of
  it, about the same as the Pockels cell and the detector (45-115 ns, SYSTEM.md).  On a campus of a few hundred
  metres the same 200-300 ns is 20 % or more.
* **The verifiers' links are different**: their fixed delays calibrate out, so a commercial radio's 83 ns matters
  only through its stability, which the pages do not give.
* The page does not say whether the 83 ns includes error correction or how it was measured.  A LightPointe 70/80 GHz
  radio is listed elsewhere with "less than 10 ns"; I could not reach the maker's page to check it.
* E-band at CostasLink latency is PLAN.md section 19's row 6E (1.24 ns with ADMV7310/7410), which is a radio we
  would build, not one we would borrow.

## 7. What this says about the next board

* **Fast path stays in comparators and fabric pins (rev B as planned, P2 over coax): either platform.**  The
  transceivers carry telemetry, and the Brain-1's are proven for that, error-free at every rate from 1.0 to
  3.75 Gb/s.
* **Anything fast through a transceiver (fibre to the roof for the prover, or the 1-bit head): a K26 carrier.**
  21 ns a crossing instead of 63, and enough rate to reach 5.8 GHz directly.
* Either way the wizard's lane clocking has to be patched for two boards: as generated for the Brain-1 it runs
  lane 1's receiver on lane 0's recovered clock (`Brain-1_Jason/tcl/build.tcl` does it and checks it).

## 8. To measure next

1. Optical SFP+ modules and fibre in place of the copper cable: latency and error ratio, Brain-1 pair and ZCU102.
2. A transceiver receiver with its clock recovery held, as a 1-bit sampler: does it sample at a fixed phase of the
   transmit clock, and what does it make of a limited 5.8 GHz or IF signal?
3. A 5.8 GHz carrier as a 16.25 Gb/s bit pattern out of the ZCU102, on a spectrum analyzer, then through a filter.
4. Event timing to one bit (section 3), if a roof FPGA is kept.

## 9. Three ways to bridge roof and lab, compared (follow-up, 2026-11-22)

Jason: compare latency, reliability and ease of use for (1) amplifiers and switches in the lab with one coax to the
roof antenna; (2) amplifiers and switch on the roof with coax to something like the Costas board in the lab, the
switch at the antenna or in the lab, one or two coax; (3) a Kria version of the Costas board on the roof with
transceivers and fibre to the lab.

Worked for a 30 m run of LMR-400 (10.5 dB at 0.35 dB/m, 118 ns each way), a 1 km link at -42 dBm at the antenna and
+20 dBm radiated (REVB section 1).  Latency is the round trip added to the prover's turnaround; each 100 ns is 15 m of
position slack (c t / 2).  Transceiver figures are measured (section 2); filter delays and noise figures are
calculated; nothing here was built.

**The answer: (2) with two dishes and two coax per link, as REVB already chose.**  (1) is the easiest to build and
the hardest to make work; (3) has the best radio and the simplest cabling, costs about 100 ns more than coax, and
puts everything that can hang on the roof.

| | 1: all in the lab, one coax, one antenna | 2a: LNA and PA at the mast, **two dishes, two coax**, no switch | 2b: LNA, PA and a duplexer at the mast, one antenna, two coax | 2c: the same on **one coax** | 3: Kria radio on the roof, fibre |
|---|---|---|---|---|---|
| added round trip, 30 m | 236 ns, plus the duplexer | **236 ns**, plus about 1 ns of amplifiers | 236 ns, plus the duplexer | 236 ns, plus three duplexers | about 340 ns (2 x 147 fibre, 2 x 21 transceiver); 425 with Brain-1s |
| position slack added | 35 m and up | **35 m** | 36-37 m | 37-41 m | 51 m |
| receive noise figure | 11.6 dB: the cable is ahead of the LNA | 1.1-1.5 dB with 20-25 dB of mast gain (3.2 dB with 13 dB) | as 2a, plus the duplexer's loss | as 2b | as the box behind the antenna |
| transmit | PA must make +30.5 dBm (1.1 W) for +20 dBm radiated | PA at the dish | PA at the dish | PA at the dish | PA at the dish |
| own transmitter into own receiver | 83 dB above the wanted signal at one junction, and the antenna's reflection comes back the same way | separate cross-polarized dishes and channel spacing (REVB S1: 40-60 dB) | the duplexer alone | the duplexers alone; also has to keep the amplifier pair from oscillating | as 2a |
| on the roof | antenna | two dishes, one small amplifier unit, power up the coax | one antenna, amplifier unit with filters | the same | dishes, radio pods, FPGA, power, a box at 60 C in the sun |
| cable runs for the prover's three links | 3 coax | 6 coax | 6 coax | 3 coax | one duplex fibre and power |
| what can fail up there | nothing active | an amplifier, water | an amplifier, a filter drifting off channel | the same, twice the filters | a processor that hangs, lock, thermal drift, the link's alignment |
| lightning into the lab | on the coax | on the coax | on the coax | on the coax | not on the fibre (the power feed still) |
| to bring up | plug in | one RF board to design (REVB: a FEM, a bias-T, a band filter) | a duplexer fixes the channel plan | two matched duplexers per link | two FPGAs, link gateware, remote management |

**On "switch".**  A T/R switch does not do the job at the prover, wherever it sits.  The carriers are on all the
time (the far end's loop needs them), so the receiver has to listen while the transmitter transmits.  Rev A's switch
passes the board's own transmitter into its own receiver 25 dB down in either state (-17 dBm against the far board's
-55), and the bench's conclusion was "the prover needs its TX and RX on separate antennas" (QPV_TIMING_REVIEW).
One antenna therefore means a frequency duplexer, with the two directions of a link on different channels, and its
filters cost latency: by the repo's own figure of 17 ns for an 80 MHz fourth-order filter, about 7 ns per pass at
200 MHz and 2 ns at 700 MHz.  That is why the one-antenna columns above carry extra delay and the two-dish column
does not.

**Why (1) is hard.**  Three things stack at the single junction in the lab.  The cable's 10.5 dB comes straight off
the receive signal-to-noise ratio and cannot be bought back.  The transmitter has to be 10.5 dB stronger at that
junction and the wanted signal is 10.5 dB weaker, so the ratio between them is 21 dB worse than at the antenna: 83 dB
here.  And the transmitter's own reflection from the antenna arrives back 236 ns later.  REVB said of the loss alone
that it is "more than the whole link budget's margin at 1 km".  For a run of 10 m or less (3.5 dB) it is a
reasonable bench arrangement.

**One coax or two with the amplifiers on the roof.**  Two coax and two dishes need no duplexer, no control line and
no stability analysis: the transmit coax feeds the PA, the receive dish feeds the LNA, each powered through a
bias-T.  One coax needs a duplexer above the amplifiers, one below them and one in the lab, and the amplifier pair
with its two duplexers is a loop: its gain (an LNA and a PA, 40 dB or more) has to stay below the duplexers'
isolation with margin at every frequency.  It saves three cable runs at the prover and costs three filter passes
each way (10-40 ns on the round trip) and a fixed channel plan.  I would not.

**What (3) buys and costs.**  It is the only option where the radio itself is as good as with the box behind the
antenna, and a single fibre replaces six coax runs and their lightning path.  Against that:

* about 100 ns more than coax at 30 m (16 m of slack), of which 58 ns is glass being slower than coax and 42 ns is
  the two transceiver crossings (measured, K26-class configuration on a ZCU102);
* an event's timing is quantized to the transceiver's word clock, 2.56 ns at those rates, unless it is placed to the
  bit (not built), and between two free-running oscillators each crossing waits up to one word more: on the Brain-1
  pair the reply time also depended on the answer's value by up to 0.18 ns and one reply in seven million was a word
  late (section 3).  Timing the lab end from the clock it recovers, through a jitter cleaner on the carrier, would
  remove the wait;
* the link needs the housekeeping found on the bench: alignment after any interruption, the equalizer held;
* the roof box holds a processor that can hang (REVB row 37) and a radio whose windows are trimmed for one level and
  one temperature, with nobody near it.

**Where each fits.**

| run, one way | coax loss | coax round trip | fibre with K26-class transceivers | |
|---|---|---|---|---|
| 5 m | 1.8 dB | 39 ns | 91 ns | (1): no roof electronics needed |
| 10 m | 3.5 dB | 78 ns | 140 ns | (1) still, or (2a) |
| 30 m | 10.5 dB | 236 ns | 336 ns | (2a) |
| 60 m | 21 dB | 470 ns | 630 ns | (2a) with more mast gain; (3) if the six coax runs are the obstacle |

For V0, whose latency does not count, (3) is the natural choice on isolation and cabling alone, and a Brain-1 is
enough there.

## Sources

* Measurements: `Quantum-FPGA/Brain-1_Jason/README.md` sections 8 and 9 and `results/`;
  `Quantum-FPGA/ZCU102_Jason/README.md` and `results/log_16g25.out`, `log_8g125.out`, `log_12g5.out`.
* This repository: REVB_DESIGN_SPACE.md section 4 (P1/P2/P3, 0.35 dB/m, 3.9 ns/m), SYSTEM.md section 1 (the prover's
  budget, 4.9 ns/m of fibre), README.md and bringup/LATENCY.md (20-25 ns), PLAN.md section 19 (the roadmap, E-band).
* E-Band Communications: [E-Link LLEAP](https://e-band.com/products/e-link-lleap/) ("41.5 ns/ODU, 83 ns/link",
  1.25 Gbps, QPSK, +26 dBm, -60 dBm) and [E-Link 1000Q-FP](https://e-band.com/products/e-link-1000q-fp/) (range).
* AMD, [Low Latency Transceiver Designs for Quantitative Finance](https://www.amd.com/en/blogs/2019/low-latency-transceiver-designs-for-fintech.html):
  its 152 / 274 bit-time figures for 16- and 32-bit words agree with the 150 and 258-259 measured here.
