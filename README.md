## Unknown Devices Raijū — Eurorack Module

[Download the latest firmware](https://github.com/unwndevices/Raiju/releases "Download the latest firmware here") · [Download the manual](https://github.com/unwndevices/Raiju/tree/main/manual "Download the latest manual") · [Purchase](https://unwn.dev/shop/modules/synth-voices/raiju/ "Raijū is available for purchase here")

Hardware and firmware repository for Raijū, an 8HP Eurorack module by Unknown Devices. Raijū combines an ADSR envelope generator with a complex triangle-core FM oscillator and a 3-stage wavefolder, all running on an ESP32.

---

### Specs

**ADSR Envelope Generator**
- Attack, Decay, Sustain, Release — up to 120 seconds per stage
- Switchable exponential/linear curve shape
- Configurable EOS (end-of-stage) output

**FM Oscillator**
- Triangle-core carrier with noise modulator (2-operator FM)
- Shape knob: morphs from bandpass-filtered triangle → full FM depth (index 0–10)
- Color knob: 3-stage wavefolder intensity
- Pitch decay envelope with configurable range and amount

**I/O**
- Gate/trigger input
- 1V/oct CV input (soft-quantized to semitone steps)
- CV inputs for all parameters
- Envelope output (left channel) + audio output (right channel) via I2S DAC

**Integrated Web Configurator** (WiFi access point, no computer required)
- Adjust modulator waveform, FM ratio, pitch envelope range, CV routing
- Load, save, and back up presets
- OTA firmware updates

---

### Signal Chain

```
Gate/CV Input
     │
     ▼
FM2 Oscillator  ←─── Pitch CV + ctagADEnv (pitch decay envelope)
  Triangle carrier
  Noise modulator × FM Index
  SVF bandpass filter
     │
     ▼
Wavefolder (b259)
  Sample-and-hold fold + soft saturation + 1-pole LPF
     │
     ▼
I2S DAC @ 39,100 Hz
  Left:  ADSREnv output (amplitude envelope)
  Right: audio output
```

---

### Repository Structure

```
firmware/          PlatformIO/Arduino firmware for ESP32
  src/             C++ source
    synthesis/     Audio engine: FM oscillator, ADSR, wavefolder, voice
    drivers/       Hardware abstraction: ADC, multiplexer, buttons, LEDs, I2S
  html/            Web configurator UI (Gulp build pipeline)
  data/            Built web assets served from SPIFFS
Raiju-tools/       Cross-platform Python/wxPython desktop flasher
manual/            User manual and hardware schematics
```

---

### Building the Firmware

Requires [PlatformIO](https://platformio.org/).

```bash
cd firmware

# Build release firmware
pio run

# Build dev firmware (debug symbols, verbose serial logging)
pio run -e dev

# Flash to connected ESP32
pio run -t upload

# Monitor serial output (115200 baud)
pio device monitor
```

**Web UI assets** (served from SPIFFS — build and upload separately):

```bash
cd firmware
npm install       # first time only
gulp json && gulp css && gulp js && gulp html
pio run -t uploadfs
```

---

### Desktop Flasher (Raiju-tools)

Flash firmware without PlatformIO using the standalone GUI app.

```bash
cd Raiju-tools
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python nodemcu-pyflasher.py

# Build standalone executable
pyinstaller --noconfirm --windowed build-on-mac.spec   # macOS
pyinstaller --noconfirm --windowed build-on-win.spec   # Windows
```
