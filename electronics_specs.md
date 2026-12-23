## Requirements and Specifications for the components of the PCB

### DSP
Model currently considered: Texas Instruments TAS5805M

* Enough output power for all the drivers

### Microcontroller - ESP32
Requirements:
* Bluetooth connection
* I2C bus for control of the DSP (configuration, volume, status)
* I2S bus for the digital audio stream to the DSP (SCLK, LRCLK, SDIN)

### Battery
Currently implemented: 2S LiFePo4 -> 6.4V 1500mAh

*Parameters*:
* Voltage: higher means more potential loundess of drivers. Compare to driver's impedance and power ratings.
* Capacity: compare to cumulative consumption of all components to estimate battery life.
* Max discharge current: Limits peak and avg current that the driver can use. A big capacitor can allow the driver short bursts that the battery can't support.

> [!Note]
> Typical voice or musical audio content is made of complex transients with quieter passages between short and loud peaks. Rule of thumbs: AVG power consumption of a driver = ~1/8 of max sine power consumption. Example: a 20W Pmax driver requires ~2.5W at max loudness.

### Power supply
Currently implemented: S13V20F5 buck/boost -> 5V/2A output
*Parameters*:
* Output voltage: must match the available inputs of other components. Combined with the driver impedance, has a strong effect on the max power available to the drivers -> loudness.
* Max output current: must be enough to power all components. Has a strong effect on max loudness of the drivers if the DSP is powered by the regulated output and not directly by the battery.

> [!Warning]
> The DSP requires 3.3V for digital power supply

> [!Note]
> The selected DSP input voltage range is 4.5V-26V. It can therefore directly be supplied by the battery, thus improving loudness,but increasing power consumption

> [!Note]
> Consider adding a boost converter to supply the DSP with 12V. -> More potential loudness (++), but low efficiency of converters at light load (--) and higher IDLE consumption of the DSP with higher supply voltage (--).

### Drivers

> [!Note]
> **Number of drivers is still open.** Implications:
> * **1 driver:** mono. The DSP's two outputs can be combined into one channel ("PBTL" mode) for more power. Simplest option, but sound spreads less evenly around a rounded speaker.
> * **Full-range driver + passive radiator:** the passive radiator has no electrical connection and no channel. It improves bass at no electrical cost, but has implications on Qts parameter (?).
> * **Full-range driver + woofer:** the DSP splits the frequencies between them (crossover) and uses one channel per driver. Better bass, but the result is mono.
> * In all cases, all drivers share the same battery current and DSP power.

*Parameters*:

**Physical**
* Size: compatible with portable lightweight speaker -> max 50-60mm
* Weight and mounting depth: a heavy magnet adds weight to absorb in a drop (R1.1), and the depth must fit the rounded enclosure.
* Moisture resistance: cone and surround materials that tolerate humidity and washing, such as polypropylene or treated paper (R1.2, IP45).

**Electrical**
* Impedance: compatible with DSP -> min. 4&#937;
> [!Note]
> The minimal driver load is not a fixed property of the DSP. It is limited by the Over Current Error (OCE) threshold (5A per channel). At lower supply voltage, lower loads can be used as long as this threshold isn't reached. Example: PVDD = battery voltage, Driver impedance = 2&#937; -> I = 6.4/2 < 5A.
* Power handling (RMS): must be at least the power the DSP actually delivers per channel -> ≥ 5W with the DSP powered directly from the 2S battery. 

**Acoustic**
* Sensitivity (dB SPL @ 1W / 1m): has the biggest effect on loudness for a given power; +3dB is the same as doubling the power -> ≥ 84-86dB. Values given "@ 2.83V" are 3dB higher than @ 1W for a 4&#937; driver.
* Resonnant frequency *Fs*: if we choose a single full-range driver, the lower the better. Sound Pressure Level (SPL) drops below that freq. -> 100-200Hz
* Upper frequency response: for a single full-range driver it must also cover the treble -> up to ~15-20kHz.
* Xmax (max cone travel): limits bass level before distortion, especially with DSP bass boost -> as high as possible.
* Qts and Vas (Thiele-Small parameters): needed to size the enclosure (sealed, ported or passive radiator). A small Vas suits the 15-20cm enclosure (R2.1).

> [!Note] Qtc = Qts*(1+(Vas/Vb)^0.5) must be around 0.707 for best trade-off between transients and bass quality.


