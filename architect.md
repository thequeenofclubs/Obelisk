# Architect DSP: Technical Architecture and Signal Chain

Architect is a custom real-time digital signal processing system developed for the Obelisk active loudspeaker platform, formerly known as Ragnarock.

The defining characteristic of Architect is that loudspeaker frequency response is not treated as a fixed property. Signal processing adapts continuously according to:

- Human hearing sensitivity at different listening levels
- Measured frequency-dependent loudspeaker capability
- Acoustic characteristics of the enclosure
- Room placement and boundary reinforcement
- Available driver excursion and amplifier headroom
- Spectral composition and instantaneous amplitude of the source material
- Selected operating mode and user-configured processing options

The objective is a consistent, perceptually balanced listening experience with as much clean acoustic output as the hardware allows, without exceeding operating limits.

**Documentation basis:** This reference is a reconstruction from design descriptions up to December 24, 2026, not a source-code audit. Confirmed implementation details are distinguished from inferred processing order and unresolved parameters. Unspecified filter coefficients, equations and implementation details are not supplied.

## 1. System Architecture

### 1.1 Hardware Platform

Architect v6 operates on a Raspberry Pi processing platform with a HiFiBerry DAC+ADC for audio input and output. The HiFiBerry board performs no DSP tasks.

| Component | Specification |
|---|---|
| Processing platform | Raspberry Pi 4 |
| System memory | 4 GB |
| Audio interface | HiFiBerry DAC+ADC (no DSP tasks) |
| Operating environment | Raspberry Pi Linux environment |
| Management software | ValOS |
| DSP software | Architect v6 |
| Internal processing | 32-bit integer and floating-point arithmetic |
| Preferred audio format | 24-bit, 48 kHz PCM |
| Internal processing rate | 384 kHz |
| Output sample rates | 48 kHz and 192 kHz |
| Audio output | DAC feeding two independent amplifiers |
| Amplifiers | 2x Fosi Audio V1.0G |
| Amplifier ICs | 2x TPA3116 |
| Amplifier power supplies | Independent 20 V, 5 A supplies |
| Loudspeaker configuration | Two-way active system |

Architect is not restricted to Obelisk hardware. A deployment on a Linux workstation uses the psychoacoustic processing and equalization with excursion protection disabled, because the connected speakers have independent protection. Architect is therefore a reusable DSP framework, while Obelisk is a specific hardware implementation with dedicated calibration and protection data.

### 1.2 Audio Acquisition

Known digital audio sources:

- Apple AirPlay
- Bluetooth
- HDMI or other digital inputs
- Local system audio in Linux computer deployments

Architect can negotiate digital audio formats with source devices. The preferred operating format is 24-bit, 48 kHz PCM, including over AirPlay. Output sample rates are 48 kHz and 192 kHz, and internal DSP processing runs at 384 kHz. Sufficient bit depth and processing quality take priority over maximum output sample rate.

**Audio precision:** Internal processing uses 32-bit registers and arithmetic. The theoretical quantization dynamic range is approximately 144 dB for 24-bit PCM and 96 dB for 16-bit PCM. ValOS has reported digital silence at approximately -144 dB, consistent with the theoretical scale of 24-bit audio. A reported digital noise floor does not independently establish the effective analog dynamic range of the DAC.

## 2. Signal Chain Overview

The sequence below is the most complete supported reconstruction. The exact order of some intermediate stages has not been independently established.

**Input processing**
1. Digital audio reception
2. Audio format negotiation and decoding
3. Stereo phase/correlation evaluation
4. Stereo-to-mono downmix

**Tonal and acoustic processing**
- Fixed loudspeaker equalization
- Room-placement compensation
- Loudness-dependent isophonic correction
- Bass remapping, when enabled
- Mode-dependent response adjustment

**Protection processing**
1. Frequency-band decomposition
2. Per-band signal-level evaluation
3. Driver-capability lookup
4. Inter-band excursion budgeting and sidechain coordination
5. Independent multiband dynamic compression
6. Band recombination
7. Global broadband hard limiting

**Output processing**
1. DAC output
2. Power amplification
3. Electroacoustic conversion

**Parallel supervisory systems:** ValOS management, driver-headroom monitoring, compression activity telemetry, operating-mode management, startup acoustic placement measurement, and remote control and configuration.

The stereo-to-mono downmix is explicitly identified as the first DSP stage. The multiband protection compressor is downstream of tonal correction, and the global hard limiter is the final protection mechanism before DAC output. The order of fixed EQ, room compensation, isophonic correction and bass remapping requires verification against the implementation.

## 3. Stereo Input and Downmixing

Stereo PCM is converted to mono before further processing, after evaluation of the phase relationship between channels. The purpose is to avoid cancellation of phase-shifted or out-of-phase content.

A conventional mono downmix is:

$$M[n]=\frac{L[n]+R[n]}{2}$$

The equation is not the documented Architect implementation, which includes additional phase checking. The correlation-detection algorithm, thresholds and out-of-phase behavior remain undocumented.

Architect receives decoded PCM and does not perform Dolby Atmos object rendering. When an upstream device converts Atmos content to stereo PCM, the resulting stereo signal is processed.

## 4. Fixed Loudspeaker Equalization

The fixed EQ can be enabled or disabled independently. The EQ compensates for the inherent acoustic response of the loudspeaker system, including the combined behavior of:

- Tang Band W6-1139SIF woofers
- FaitalPRO 3FE25 midrange/high-frequency drivers
- Passive radiator system
- Enclosure acoustics
- Driver integration and crossover behavior

The system employs two W6-1139SIF low-frequency drivers, two 3FE25 drivers and two Dayton Epique E180HE-PR passive radiators. The enclosure is approximately 82 cm tall, with passive radiator tuning around 34 Hz. The active crossover is approximately 280 Hz, reduced from an earlier 600 Hz implementation.

Fixed EQ compensates for the physical loudspeaker; isophonic correction compensates for human hearing.

    obelisk -dsp -eq [true/false]

The number, types and coefficients of the filters have not been established.

## 5. Room-Placement Compensation

Automatic room-placement compensation aims to preserve consistent perceived bass response across different acoustic environments.

### 5.1 Measurement Hardware

Four measurement microphones face the four cardinal directions relative to the loudspeaker. At startup, the speaker emits an acoustic measurement pulse, and each microphone measures the return time of reflected energy. Reflection timing provides estimated distances to nearby surfaces. For an idealized reflection path:

$$d=\frac{ct}{2}$$

where $d$ is the distance to the reflecting surface, $c$ is the speed of sound and $t$ is the measured round-trip time. The actual implementation may require additional geometry and calibration, depending on microphone and source positions.

### 5.2 Boundary Compensation

Required compensation is determined by detected placement, with a nominal adjustment of approximately 3 dB per microphone or boundary contribution. Correction frequency and Q depend on distance to the reflective surface, allowing different boundary configurations to be distinguished instead of applying a single fixed bass adjustment. Examples:

- Corner placement
- Wall placement
- Freestanding placement
- Outdoor placement
- Partially enclosed outdoor spaces

Corner placement provides substantial low-frequency reinforcement from nearby boundaries, and relocation to an open environment reduces the reinforcement. Architect can compensate for part of the tonal difference with additional low-frequency output, provided sufficient driver headroom remains.

### 5.3 Startup-Only Measurement

Room geometry is measured once at startup. Nearby objects are not continuously reinterpreted as changes to the room, which prevents transient environmental changes from causing tonal shifts. For example, a person walking past does not trigger recalculation or a sudden change in bass output. Relocation requires a restart or another trigger of the measurement procedure.

### 5.4 Headroom Implications

Room compensation cannot create additional physical driver capability. Reduced boundary reinforcement requires more direct driver output to maintain perceived bass level, which consumes additional headroom. The same nominal tonal target may be achievable in several environments, while maximum clean playback level differs substantially. The distinction is central to the design.

## 6. Isophonic Loudness Correction

Isophonic correction is a defining feature. Unlike conventional fixed-response systems, Architect adjusts frequency response according to intended listening level.

### 6.1 Psychoacoustic Basis

Human hearing sensitivity varies with frequency and sound pressure level. At lower levels, hearing is substantially less sensitive to deep bass than to midrange frequencies; at higher levels, the relative difference is smaller. The goal is a consistent perceived spectral balance, not necessarily a flat unweighted response.

The required frequency-dependent correction can be written as $G_{\mathrm{iso}}(f,L)$, where $f$ is frequency and $L$ is target listening level. Conceptually:

$$Y(f)=X(f)\cdot10^{G_{\mathrm{iso}}(f,L)/20}$$

The expression is a conceptual transfer function, not a verified internal equation.

### 6.2 Dynamic Response

Low playback levels receive comparatively greater compensation at frequencies of lower hearing sensitivity, and required correction decreases at higher levels. Measured frequency response therefore changes with operating level. The behavior is intentional and is not a failure to achieve a fixed flat response.

### 6.3 Interaction with Protection

Isophonic correction requests additional low-frequency output, and driver protection determines whether the output is physically permissible. At moderate levels, headroom may be sufficient to reproduce the requested correction without compression. At higher levels, protection progressively limits frequencies that would exceed driver capability. The psychoacoustic target is subordinate to physical safety limits, and intended tonal balance is preserved as long as possible without exceeding the limits.

### 6.4 User Control

    obelisk -dsp -iso [true/false]

## 7. Bass Remapping

The bass-remapping subsystem can be enabled or disabled independently and is distinct from fixed equalization and isophonic correction.

    obelisk -dsp -bassrm [true/false]

Inclusion in the processing framework is confirmed. The mathematical implementation is not established. The current version cannot be reliably documented as using harmonic synthesis, frequency translation, spectral redistribution, dynamic equalization or a combination. Exact frequency boundaries and interaction with multiband protection are also unestablished. Source code should supply these details.

## 8. Frequency-Dependent Driver Protection

Driver protection is the most extensively documented part of the architecture. A multiband system, designed around measured physical driver capability, evaluates permissible signal level independently across frequency bands instead of using a single broadband threshold.

### 8.1 Protection Band Structure

| Driver section | Number of bands |
|---|---|
| Low frequency | 30 |
| Midrange/high frequency | 8 |
| **Total** | **38** |

Each band has independent parameters: threshold, attack, release, knee, makeup gain, lookahead, bypass state and mute state. The bands are not entirely isolated: sidechain coordination accounts for the combined excursion demands of simultaneous frequency components.

## 9. Empirical Driver-Capability Model

Protection thresholds are derived from physical measurements rather than relying exclusively on simulation. Approximately 30 hours of measurements were performed on the completed Obelisk.

### 9.1 Measurement Procedure

Cone movement was measured with a reference mark on the driver dust cap and a ruler, across different frequencies and drive levels, to establish actual excursion of the installed drivers. Real-world excursion depends on more than nominal driver specifications, including:

- Enclosure loading
- Passive radiator behavior
- Driver suspension characteristics
- Frequency
- Applied voltage
- Mechanical nonlinearities
- Acoustic loading

### 9.2 Capability Matrix

The capability model is essentially a two-dimensional matrix of frequency against signal level in dBFS, establishing the maximum permissible level at each frequency, $T(f)$, in dBFS.

The underlying empirical model can be represented as $X(f,L)$, where $f$ is frequency, $L$ is input signal level and $X$ is resulting driver excursion. The largest permissible level satisfying the excursion constraint is conceptually:

$$T(f)=\max\{L:X(f,L)\leq X_{\mathrm{limit}}\}$$

The expression describes the protection principle and is not a verified transcription of the lookup code.

### 9.3 Frequency Dependence of Thresholds

Excursion requirement is not constant across frequency. The passive radiator system significantly changes the relationship between driver excursion and acoustic output. Near tuning, the radiators contribute substantially to low-frequency output, so the active woofers can produce relatively high output with reduced excursion.

Permissible output in portions of the 20–45 Hz region can exceed that of the 45–65 Hz region. The result would be counterintuitive for a sealed enclosure with monotonically increasing excursion demand toward lower frequencies, but is consistent with passive-radiator loading. The protection model is therefore based on the completed electroacoustic system, not the raw driver datasheet.

## 10. Multiband Dynamic Compression

Multiband compression enforces the frequency-dependent capability limits. Each band compares signal level with a configured threshold and applies gain reduction above the permitted level.

### 10.1 Basic Operating Principle

With $L_i(t)$ as measured band level and $T_i$ as permitted level, the excess is:

$$E_i(t)=L_i(t)-T_i$$

For an idealized hard ceiling, required gain reduction and linear gain are:

$$R_i(t)=\max(0,E_i(t))\qquad g_i(t)=10^{-R_i(t)/20}$$

Actual behavior is more sophisticated, with knee behavior, timing, lookahead and inter-band coordination. The equations illustrate the fundamental protection objective.

### 10.2 Zero-Attack Compression

Protection compression uses zero attack with approximately 20 ms of lookahead, to prevent dangerous transient excursions before occurrence. Lookahead allows incoming material to be examined before reaching the output stage, so gain reduction is established before an excessive transient is reproduced. Exact buffering and latency implementation are unspecified.

### 10.3 Independent Band Configuration

Each of the 38 bands can have independent compression threshold, attack time, release time, knee, makeup gain, lookahead, bypass setting and mute setting. Behavior can therefore differ substantially between spectral regions: deep bass may require aggressive excursion protection while midrange remains effectively uncompressed.

### 10.4 Selective Bypass and Muting

Bypass disables the processing of a band. Muting removes the contribution of a band while other bands continue operating. The capability also supports modes that intentionally remove selected low-frequency content.

## 11. Inter-Band Sidechain Coordination

Communication between bands is one of the most important aspects of protection. Independent thresholds alone cannot guarantee safe excursion with simultaneous frequencies. For example, a woofer may safely reproduce a 30 Hz tone at one level and a 50 Hz tone at another, while both together create a combined displacement demand exceeding the excursion budget. Automatic sidechain coordination addresses the problem.

### 11.1 Shared Excursion Budget

Each band contributes to total mechanical demand. Protection considers combined effects instead of treating every threshold as an independently available resource; the bands effectively communicate with one another. Gain reduction in one band can influence permitted gain in others.

### 11.2 Conceptual Model

A simplified excursion budget is:

$$B(t)=\sum_i w_i A_i(t)$$

where $A_i(t)$ is activity in band $i$, $w_i$ is the excursion cost of the activity and $B(t)$ is combined demand. The model is illustrative only. Actual displacement depends on phase relationships and time-domain summation, which a simple sum of magnitudes cannot fully represent. The exact algorithm is not established. The confirmed principle is that bands are coordinated so simultaneous content cannot independently consume more excursion than the driver can safely provide.

## 12. Real-World Protection Example

A demanding hip-hop track with an exceptionally strong 808 bass component was observed on December 23, 2026. At the protection compressor input, after loudness and cabinet correction, the bass region reached approximately **+16 dBFS**. The figure is an internal processing level, not a claim that the source PCM exceeded digital full scale. Positive internal levels can occur when gain is applied in a floating-point or otherwise headroom-capable signal path.

The permissible threshold at the relevant frequency was approximately **-11 dBFS**, a difference of approximately 27 dB. Architect responded with substantial frequency-selective compression:

| Frequency band | Reported gain reduction |
|---|---|
| 30–36 Hz | 26.8 dB |
| 36–42 Hz | 6.4 dB |

The entire signal was not reduced by 26.8 dB. Much greater attenuation was applied to the region responsible for excessive excursion demand, and other regions retained considerably more of the original level. The compression was not perceptually obvious during normal listening. The central protection philosophy is removal of the specific spectral energy exceeding physical capability while preserving as much of the remaining signal as possible.

## 13. Broadband Output Limiter

A global broadband hard limiter follows multiband protection as a separate mechanism, preventing the output from exceeding the calibrated digital ceiling.

### 13.1 Output Ceiling

**-0.5 dBFS**, a linear amplitude ratio of $10^{-0.5/20}\approx0.944$, or approximately 94.4% of nominal full scale.

### 13.2 Amplifier Calibration

The amplifier clipping point is approximately +0.05 dBFS, referenced to the DAC digital input. The point was determined by adding a second amplifier in series and measuring amplifier gain above the level corresponding to 0 dBFS from the DAC.

The DAC cannot output a voltage high enough to clip the amplifier, so the gain structure itself provides protection against amplifier clipping. The -0.5 dBFS limiter ceiling sits approximately 0.55 dB below the measured clipping point.

### 13.3 Oscilloscope Verification

Amplifier output was checked on an oscilloscope after attenuation through a resistor network. Observations:

- No clipping at the amplifier output
- Output waveform closely following the input waveform
- Architect protection acting before the amplifier clipping point

With a maximum-volume square-wave input, excursion protection activated at low frequencies before the global ceiling was reached. At 1 kHz, the global limiter constrained the signal to approximately -0.5 dBFS. The results are meaningful evidence of distinct roles: the multiband compressor addresses frequency-dependent driver capability, and the broadband limiter addresses the final digital ceiling.

**Limitation:** The limiter alone does not guarantee freedom from intersample peaks, thermal overload or every form of analog distortion. Such guarantees depend on the DAC, reconstruction behavior, amplifier gain calibration, load conditions and protection implementation. The measurements support the calibration under tested conditions.

## 14. Thermal and Mechanical Protection

The primary low-frequency limitation is mechanical excursion rather than voice-coil heating. The newer-revision W6-1139SIF drivers are described as rated for approximately 60 W RMS and 120 W peak each, differing from older datasheet figures. The amplifier configuration limits power available to each driver. The 3FE25 drivers are described as 8-ohm units, reducing current draw relative to a lower-impedance load at the same output voltage. Protection is designed around these hardware characteristics.

### 14.1 Frequency-Dependent Limiting

Driver excursion generally dominates at low frequencies; amplifier output and thermal capability become more relevant at higher frequencies. Above approximately 100–120 Hz, Obelisk becomes increasingly power-limited rather than excursion-limited. Higher-frequency material therefore frequently passes without substantial compression, even when the low-frequency system approaches its limits.

### 14.2 Protection Hierarchy

1. **Measured driver-capability thresholds** establish the permissible operating envelope.
2. **Multiband compression and sidechain coordination** keep the signal within the frequency-dependent mechanical envelope.
3. **Global hard limiting** prevents the final digital signal from exceeding the calibrated ceiling.

The approach is more comprehensive than a single broadband limiter. A formal guarantee of indefinite safe operation would additionally require verification of sustained thermal behavior, fault conditions and relevant analog electronics.

## 15. Operating Modes

### 15.1 Normal Mode

The standard configuration and default reference, balancing low-frequency extension, maximum output, isophonic correction, driver protection and tonal consistency.

### 15.2 Extension Mode

Prioritizes deeper bass over maximum output, targeting approximately 19 Hz at up to 90 dB SPL (roughly 65–70 phons under the stated listening conditions). Some 40–60 Hz headroom is sacrificed to extend response into the infrabass region. Particularly useful for lower-volume listening and film playback. An output ceiling appropriate to the reduced headroom applies.

### 15.3 Party Mode

Prioritizes maximum usable upper-bass output. The 25–40 Hz band is disabled, producing an artificial rolloff around 42 Hz and removing a substantial excursion demand. Mechanical and electrical resources concentrate on approximately 40–80 Hz. Useful for high-output music playback where bass impact matters more than the deepest frequencies.

### 15.4 Mode Comparison

| Characteristic | Normal | Extension | Party |
|---|---|---|---|
| Main objective | Balanced operation | Maximum extension | Maximum output |
| Deep bass | Enabled | Prioritized | Reduced |
| Approximate lower extension | Configuration-dependent | 19 Hz | 42 Hz rolloff |
| 40–60 Hz headroom | Standard | Reduced | Increased |
| Maximum SPL | Standard | Restricted | Optimized for higher output |
| Typical application | General listening | Movies, quieter listening | Parties, high-output music |

## 16. Automatic Mode Selection

AirPlay metadata can determine an appropriate mode. Available metadata includes source application, media title, duration and other playback information. Detection of a movie with requested level below the Extension ceiling can trigger Extension Mode automatically, and an excessive requested level can cause an exit from the mode. Manual selection overrides automatic behavior:

    obelisk -dsp -mode=extension

A manually forced mode remains active until a mode switch or reboot. Metadata classification rules and transition behavior are undocumented.

## 17. ValOS Integration and Telemetry

ValOS provides management, monitoring and control alongside Architect, including real-time visibility into protection decisions.

### 17.1 Driver Headroom

Available headroom is displayed in dB, separately for low-frequency and midrange/high-frequency drivers. The indicator represents the additional signal reproducible before the relevant protection limit:

$$H_i(t)=T_i-L_i(t)$$

where $H_i(t)$ is remaining headroom, $T_i$ is the applicable threshold and $L_i(t)$ is current level. At zero headroom, protection must prevent further output growth.

### 17.2 Compression Activity

Instantaneous compression activity is reported, showing when and how heavily gain reduction is applied.

### 17.3 Strain Coefficients

Low-frequency strain coefficients indicate consumption of available mechanical capability; approximately 100% strain corresponds to the modeled limit. Output level alone does not reveal proximity to mechanical limits: 35 Hz and 100 Hz signals at the same electrical level can impose very different demands.

### 17.4 Remote Monitoring

ValOS is accessible over the network, including monitoring from a Linux workstation while Obelisk plays music elsewhere. Protection activity is therefore observable rather than entirely hidden.

## 18. Remote Configuration

The cross-platform Obelisk control utility supports Linux, macOS, Windows and iOS. Desktop versions share a consistent command-line interface, and the iOS version provides a graphical interface with toggles and dropdown controls.

| Command | Function |
|---|---|
| `obelisk -setvol [0-100]` | Set volume |
| `obelisk -bt -pair` | Bluetooth pairing |
| `obelisk -bt -connect` | Connect Bluetooth |
| `obelisk -bt -disconnect` | Disconnect Bluetooth |
| `obelisk -bt -remove` | Remove Bluetooth device |
| `obelisk -shutdown` | Shut down speaker |
| `obelisk -reboot` | Reboot speaker |
| `obelisk -dsp -bassrm [true/false]` | Toggle bass remapping |
| `obelisk -dsp -iso [true/false]` | Toggle isophonic correction |
| `obelisk -dsp -eq [true/false]` | Toggle fixed EQ |
| `obelisk -dsp -mode=[mode]` | Select operating mode |

The utility cleanly separates the audio processing engine from the user-facing control interface.

## 19. Measured System Performance

Behavior has been evaluated with physical measurements as well as subjective listening, using calibrated microphones, Room EQ Wizard (REW), frequency sweeps, FFT analysis, spectrograms, oscilloscope measurements, direct cone-excursion measurements and ValOS telemetry.

### 19.1 Maximum Output

Unweighted sine waves at approximately 3% THD, 1 m, speaker on the floor in the room center:

| Frequency | SPL |
|---|---|
| 40 Hz | 105.2 dB |
| 50 Hz | 106.1 dB |
| 70 Hz | 107.3 dB |
| 100 Hz | ~108.7 dB |
| 1 kHz | ~108.7 dB |
| 3 kHz | ~108.7 dB |

Pink noise, corner placement: 112.4 dBA at 1 m, approximately 3.8–4.1% THD.

The figures describe the complete Obelisk system, not Architect operating independently.

### 19.2 Dynamic Frequency Response

Reported performance at 2 m following compression tuning:

| Output level | Frequency-response tolerance |
|---|---|
| 88 dBA | ±1.5 dB |
| 92–93 dBA | ±3 dB |
| 98 dBA | ±5 dB |

The reported overall span is approximately 24 Hz to 24 kHz. The 32 Hz to 19 kHz region has also been described as within approximately ±0.7 dB under the relevant measurement conditions.

The results illustrate the trade between response consistency and maximum output. Lower levels leave more headroom to maintain the desired response, while higher levels bring progressive constraint of the most demanding frequencies. Formal documentation should state measurement weighting, test signal, placement and response reference. The figures are not universally applicable anechoic specifications.

## 20. Compression Tuning and Perceived Bass Impact

In December 2026, permitted output was reduced by around 2 dB at approximately 40–60 Hz, with more output allowed in portions of 20–40 Hz. The resulting bass sounded substantially more powerful and cleaner, consistent with the possibility that the earlier configuration drove the woofers into a nonlinear region. Reduced excursion can lower distortion and improve clarity of fundamentals and transients.

Threshold-based adjustment affects high-output behavior without necessarily changing low-level playback, since the original signal is preserved below the thresholds. A fixed 2 dB cut would affect all levels, whereas a 2 dB reduction in the permitted output of a protection band acts only when the band approaches the limit. The case is one of the clearest demonstrations of the difference between dynamic protection tuning and conventional fixed equalization.

## 21. Architectural Design Philosophy

Several principles distinguish Architect from a conventional fixed-response DSP.

- **Perceptual consistency over fixed electrical response:** A flat electrical or acoustic response is not assumed to be the most perceptually consistent at every level. Tonal balance follows psychoacoustic considerations.
- **Measured capability over nominal specifications:** Calibration uses measurements of the completed loudspeaker, accounting for enclosure and passive radiator behavior that a generic driver model may not represent.
- **Frequency-selective protection over broadband attenuation:** Attenuation targets the frequencies causing excessive mechanical demand, preserving more of the remaining signal than a broadband limiter would under comparable conditions.
- **Dynamic behavior over static compromise:** A fixed tuning must balance extension, output and tonal character across all levels. Architect changes the compromises dynamically, prioritizing extension and perceptual balance at low levels and progressively prioritizing mechanical safety and usable output at high levels.
- **Observability:** ValOS exposes headroom, compression activity and strain, instead of leaving audible distortion as the only indication of approaching limits.
- **Modularity:** Features can be selectively enabled, disabled and configured. The Linux workstation deployment shows that psychoacoustic and equalization functions can operate independently of Obelisk excursion protection.

## 22. Details Requiring Source-Code Verification

| Subsystem | Missing implementation details |
|---|---|
| Input | Decoding, buffering and sample-rate conversion behavior |
| Downmix | Phase-detection algorithm and downmix coefficients |
| Crossover | Filter topology, slopes, phase alignment and routing |
| Fixed EQ | Filter types, coefficients and processing order |
| Isophonic correction | Reference curves, interpolation, level estimation and gain equations |
| Bass remapping | Algorithm and frequency boundaries |
| Room measurement | Pulse design, microphone geometry, reflection detection and correction calculations |
| Protection filters | Frequency boundaries of all 38 bands |
| Excursion model | Lookup-table format, interpolation, calibration margins and excursion limits |
| Sidechain | Method of combining inter-band excursion demands |
| Compression | Detector type, envelope behavior, knee equations and gain smoothing |
| Lookahead | Buffering implementation |
| Output limiter | Peak detection, true-peak handling and release behavior |
| Modes | Parameter differences between Normal, Extension and Party |
| Telemetry | Definitions of strain coefficients and headroom aggregation |
| Fault handling | Behavior on invalid measurements, DSP errors and configuration failures |

The entries are not necessarily missing features, only implementation details not yet described sufficiently for accurate documentation.

## 23. Technical Summary

Architect v6 is a modular real-time audio DSP framework for optimizing the perceptual and physical performance of an active loudspeaker. The architecture combines fixed electroacoustic correction, adaptive psychoacoustic compensation, room-placement correction, configurable bass processing and measurement-based multiband protection.

In the Obelisk implementation, digital PCM audio is received, the stereo channels are evaluated and combined to mono, and tonal correction is applied according to loudspeaker characteristics, placement and intended listening level. A 38-band protection system (30 low-frequency and 8 midrange/high-frequency bands) then evaluates the signal. Each band has independent compression parameters and thresholds derived from physical measurements of the completed loudspeaker, and inter-band sidechain coordination accounts for combined excursion demands. Approximately 20 ms of lookahead and zero-attack compression allow response to demanding transients before arrival at the drivers. A separate broadband hard limiter constrains the final digital output to -0.5 dBFS, below the calibrated amplifier clipping threshold.

Three operating modes prioritize balanced playback, extended infrabass or maximum high-output bass. Four microphones detect reflected pulses for startup room-placement calibration, and ValOS supplies remote management and real-time telemetry. Frequency response, protection behavior and output capability adapt to listening conditions and physical hardware limits.

The fundamental design objective is preservation of the intended listening experience across changing output levels and acoustic environments, without operation beyond measured capability.

## Documentation Status

The reference includes the December 20–24, 2026 descriptions of the excursion model, 38-band compressor, sidechain behavior and final output limiter. Before use as authoritative technical documentation, the signal-processing order and algorithms should be verified against Architect v6 source code. Priority items are the isophonic correction algorithm, bass remapping implementation and inter-band sidechain mathematics, which are central to the distinctiveness of Architect. Confirmed behavior is kept separate from conceptual equations and unresolved details to provide a reliable documentation foundation.
