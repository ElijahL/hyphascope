# Hyphascope electronics

How the analog signal from the mycelium becomes a row in `fungal.db`, which
modules do each step, and why they were chosen. The software side is in the
top-level [README](../README.md).

```
[electrodes] --> [AD8232 front end] --> [ADS1115 ADC] --I²C--> [Raspberry Pi: sampler.py] --> fungal.db --> api.py --> host
```

## Modules

### Electrodes

Pick up the voltage across the mycelium or its substrate. The type (for example
subdermal needle electrodes), their spacing, the reference electrode and how
they're placed are **not decided yet**. See the TODO list below.

### AD8232: analog front end

A single-lead biopotential amplifier (built for ECG) used here as an
instrumentation amplifier.

- **Why:** fungal potentials are in the µV–mV range. The AD8232 amplifies the
  *difference* between two electrodes (about ×100 in its instrumentation stage)
  and rejects noise common to both leads. Because it does that job at the
  electrodes, the ADC can read its output single-ended.
- **Output:** centred on its internal reference (about mid-supply) and swings
  within the 3.3 V supply.
- **Caveat:** the AD8232 and common breakout boards filter for ECG. A high-pass
  around 0.5 Hz would remove most slow fungal activity, which lasts minutes to
  hours. Check the board's filter parts before trusting the recordings (see
  TODO).

### ADS1115: analog-to-digital converter

16-bit, 4-input ADC on I²C. It's what turns the AD8232 output into numbers,
because the Raspberry Pi has no analog inputs.

Settings used by [`sampler.py`](../sampler.py):

| Setting | Value | Why |
|---|---|---|
| I²C address | `0x48` (ADDR tied to GND) | The default address. Change with `ADC_ADDRESS` if ADDR is wired elsewhere. |
| Input | A0, single-ended | Reads the AD8232 output against ground |
| Gain | 1 (±4.096 V full scale, about 125 µV per step) | Covers the whole 3.3 V swing of the amplifier output without clipping |
| Sample rate | 1 Hz (`SAMPLE_HZ`) | Fungal dynamics are slow; faster mostly means bigger files |

- **Why the ADS1115:** cheap, widely available as a breakout, well supported
  by Adafruit's CircuitPython driver, and 16 bits is plenty after the AD8232's
  gain.
- **Input limit:** with the board powered from 3.3 V, no input may go above
  3.3 V (+0.3 V) or below GND (−0.3 V), whatever the gain setting says.

### Raspberry Pi

Runs `sampler.py` (the only process that touches the hardware), the SQLite
database and the read-only API. It does no signal processing; spike detection
happens on the host that pulls `/readings`.

Enable I²C with `raspi-config` and check the ADC shows up with
`i2cdetect -y 1` (see the top-level README).

## TODO

- [ ] Choose the electrodes and reference electrode, and write down placement
      and spacing
- [ ] Wiring table: Pi ↔ ADS1115 ↔ AD8232, and which boards run on 3.3 V
- [ ] Decide what to do with the unused AD8232 pins (LO+/LO− leads-off
      detection, SDN shutdown, right-leg drive)
- [ ] Check the AD8232 breakout's high-pass cutoff against how slow fungal
      signals are, and change or bypass it if needed
- [ ] Parts list (BOM), schematic and photos of the build

## Consider

- **Environment logging:** a temperature and humidity sensor (for example a
  BME280) on the same I²C bus. Both strongly affect fungal signals, so logging
  them makes recordings easier to interpret.
- **Real-time clock:** a DS3231 module. The Pi has no RTC, and the `/readings`
  cursor uses Unix time; after a boot without network the clock can be wrong
  or jump, so samples could be stored out of order and skipped by the cursor.
- **ADS1115 differential mode instead of the AD8232:** read the electrodes
  directly as A0–A1 at gain 16 (±0.256 V, about 7.8 µV per step). This is
  DC-coupled, so no slow signal is filtered out, and it frees A2–A3 for a
  second channel.
- **More channels:** the ADS1115 has four inputs; a control channel on blank
  substrate helps tell real activity from artifacts.
- **Noise control:** a Faraday cage or shielding, twisted or shielded electrode
  leads, and keeping the Pi's switching power supply away from the front end
  (battery or isolated power).
