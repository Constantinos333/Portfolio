# Experiment 01: FM reception at two dipole orientations

**Status: planned.** No captures or RF results are reported below.

## Question

With the antenna in the same position, does rotating the dipole change the displayed relative strength of one public FM broadcast? Can the starting reading be recovered after rotating it back?

## Equipment

- RTL-SDR Blog V3 and the supplied adjustable dipole
- PC running a spectrum viewer, such as SDR# on Windows
- Mount or support that keeps the antenna center and the cable in place

For installation, use the [RTL-SDR Blog quick-start guide](https://www.rtl-sdr.com/rtl-sdr.quick.start.guide/). This experiment is receive-only.

## Method

1. Choose one clearly visible, isolated public FM broadcast. Record its frequency, the date and time (including time zone), the software version, antenna element length, and the indoor setup. Do not put an exact home address in the public notes.
2. Select manual RF gain (disable automatic gain if enabled), and keep gain, sample rate, tuned frequency, FFT settings including averaging, and graph scales the same. Mark one fixed frequency marker if available. If there is no numeric marker, compare matched-scale screenshots qualitatively instead.
3. Set the dipole vertical (**A**). Let the display settle for 10 seconds, then save a spectrum screenshot and record the displayed reading. Rotate the same dipole horizontal (**B**) without changing its center, element length, or cable route. Wait the same interval and capture again. Return it to vertical (**A2**) and repeat. Keep people and other objects in roughly the same positions and record unavoidable changes.
4. Save the original images. Make one annotated figure marking the station, A/B/A2, frequency, common scale, gain, and software. Include all three readings, including a weak or null result.

## Results to fill in after the run

| Run | Orientation | Time and zone | Displayed relative reading and scale | Image |
| --- | --- | --- | --- | --- |
| A | Vertical | Pending | Pending | Pending |
| B | Horizontal | Pending | Pending | Pending |
| A2 | Vertical repeat | Pending | Pending | Pending |

**Receiver and antenna settings:** Pending.

**Observation:** Pending. Only report a numeric difference if the software provides consistent readings on the same scale.

**Limitations:** These are relative, uncalibrated receiver readings, not dBm, absolute antenna gain, or field strength. Indoor reflections, cable movement, and changes over time may affect the result. If A and A2 don’t agree closely relative to any A/B difference, report the comparison as inconclusive and repeat it. One station and one room are not enough to establish the transmitter’s polarization or the dipole’s radiation pattern.
