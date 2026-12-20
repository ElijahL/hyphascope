# Hyphascope electronics

Describes the hardware side of things

```mermaid
flowchart TD
    A[Fungus] --> B[Amplifier AD8232]
    B --> C[Analog-to-digital converter ADS1115]
    C --> D[Raspberry Pi]
```

## Modules

### Amplifier

We need an amplifier to minimise an error in readings.  

Currently AD8232 is used, but the component is designed for ECG so it doesn't work for slow fungal signalling well. Considering moving to INA333


### Analog-to-digital converter

ADS1115

Settings used by [`sampler.py`](../sampler.py):

| Setting | Value | Why |
|---|---|---|
| I²C address | `0x48` (ADDR tied to GND) | The default address. Change with `ADC_ADDRESS` if ADDR is wired elsewhere. |
| Input | A0, single-ended | Reads the AD8232 output against ground |
| Sample rate | 1 Hz (`SAMPLE_HZ`) | Fungal dynamics are slow; faster mostly means bigger files |

Possible addresses:  
| ADDR connected to | Address |
|---|---|
| GND | `0x48` | 
| VDD | `0x49` | 
| SDA | `0x4A` | 
| SCL | `0x4B` | 

### Raspberry Pi

Runs `sampler.py` (the only process that touches the hardware), the SQLite
database and the read-only API. It does no signal processing; spike detection
happens on the host that pulls `/readings`.

Enable I²C with `raspi-config` and check the ADC shows up with
`i2cdetect -y 1` (see the top-level README).


## Future plans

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
