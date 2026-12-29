Skoda key fob recording

**2022 Kamiq, EU.** The key sends on 434.41 MHz: OOK, Manchester, about 1,700 bit/s, three copies a press, each a long
wake-up (some 215 equal bits) and a frame of 97 bits. There are three presses each of Lock, Unlock and Trunk. No KAT decoder
reads them yet.

Two of the files are not what they seem:

- `2022_Skoda_Kamiq_EU_Trunk_A7A1E687.fob` is another kind of signal: 433.94 MHz, OOK, pulse width (PWM), 36 bits at about
  835 bit/s, six copies. It probably comes from another device nearby and not from the key, so do not take it for the key's
  Trunk button. The three other Trunk files are the key's.
- `2022_Skoda_Kamiq_EU_Lock_63C6A2E6.fob` is a press of Lock, but its stored pulses are only a weak echo of the key at
  432.92 MHz. Its raw samples (`capture.iq`) hold the key's own signal, with one whole copy.
