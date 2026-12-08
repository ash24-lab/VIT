# Chapter 4 – Physical Layer
## VITMEE Computer Networks Notes

---

# 1. Introduction to Physical Layer

### Definition

The Physical Layer is the first and lowest layer of the OSI model. It is responsible for transmitting raw bits (0s and 1s) through a physical communication medium.

### Examples of Physical Media
- Copper cables
- Optical fibre cables
- Wireless radio waves

### Main Functions of Physical Layer

1. Transmitting raw bits (0s and 1s).
2. Defining electrical and physical characteristics.
3. Defining transmission media.
4. Defining data transmission speed.
5. Defining signal representation.
6. Establishing and terminating physical connections.

### Important Exam Points

- Physical Layer = Layer 1 of OSI model.
- Data unit = Bits.
- It transmits raw bits.
- It deals with electrical, optical and radio signals.

---

# 2. Analog and Digital Signals

## 2.1 What is a Signal?

A signal is a representation of information that can be transmitted from one device to another.

Examples:
- Voice travelling through a telephone.
- Radio waves carrying information.
- Electrical signals travelling through network cables.

There are two main types of signals:

1. Analog Signals
2. Digital Signals

## 2.2 Analog Signal

An analog signal is a continuous signal that changes smoothly over time.

### Examples
- Human voice.
- Traditional radio signals.
- Temperature variations.
- Natural sound waves.

### Characteristics
- Continuous waveform.
- Can have infinitely many possible values within a given range.
- Smoothly changes over time.

**Remember: Analog = Continuous.**

## 2.3 Digital Signal

A digital signal consists of discrete values.

In computer networks, digital signals commonly represent binary values:

- 0
- 1

### Characteristics
- Discrete signal.
- Uses distinct levels.
- Commonly represents binary data.
- Usually represented using square waveforms.

**Remember: Digital = Discrete.**

## 2.4 Analog vs Digital Signals

| Analog Signal | Digital Signal |
|---|---|
| Continuous | Discrete |
| Smooth waveform | Usually square waveform |
| Infinite possible values within a range | Finite distinct levels |
| More susceptible to noise effects | Often easier to regenerate accurately |
| Example: Traditional radio signal | Example: Binary data |

**Important VITMEE Point:** Analog signals are continuous, whereas digital signals are discrete.

---

# 3. Characteristics of Signals

There are three important characteristics of an analog periodic signal:

1. Amplitude
2. Frequency
3. Phase

## 3.1 Amplitude

Amplitude is the maximum strength or height of a signal measured from its reference level.

- Greater amplitude = Greater signal strength.
- Smaller amplitude = Smaller signal strength.

**Remember: Amplitude = Height of the wave.**

## 3.2 Frequency

Frequency is the number of complete cycles of a periodic signal in one second.

**Unit:** Hertz (Hz).

Examples:

- 5 cycles per second = 5 Hz.
- 100 cycles per second = 100 Hz.

### Formula

\[
f = \frac{1}{T}
\]

Where:

- \(f\) = Frequency (Hz)
- \(T\) = Time period (seconds)

## 3.3 Time Period

Time period is the time required to complete one full cycle.

### Formula

\[
T = \frac{1}{f}
\]

Example:

If one cycle takes 2 seconds:

\[
T = 2 \text{ seconds}
\]

\[
f = \frac{1}{2} = 0.5 \text{ Hz}
\]

### Relationship Between Frequency and Time Period

They are inversely proportional.

- Frequency increases → Time period decreases.
- Frequency decreases → Time period increases.

## 3.4 Phase

Phase describes the position of a waveform relative to a reference point in time.

It is measured in degrees or radians.

Examples:

- 0° = No phase difference.
- 90° = One-quarter cycle difference.
- 180° = Half-cycle difference.

**Important:** Amplitude, frequency and phase are the three fundamental characteristics of a sine wave.

## 3.5 Bandwidth

Bandwidth refers to the range of frequencies occupied by a signal or supported by a communication channel.

### Formula

\[
Bandwidth = f_H - f_L
\]

Where:

- \(f_H\) = Highest frequency.
- \(f_L\) = Lowest frequency.

Example:

A channel operates between 100 Hz and 500 Hz.

\[
Bandwidth = 500 - 100
\]

\[
\boxed{Bandwidth = 400 \text{ Hz}}
\]

**Remember:** Bandwidth = Difference between highest and lowest frequencies.

---

# 4. Analog and Digital Transmission

There are four important combinations of data and signals.

| Data | Signal | Transmission |
|---|---|---|
| Analog data | Analog signal | Analog transmission |
| Digital data | Digital signal | Digital transmission |
| Digital data | Analog signal | Modulation |
| Analog data | Digital signal | Sampling and conversion |

## 4.1 Analog Transmission

Analog transmission sends information using continuously varying signals.

Examples:
- Traditional analog radio broadcasting.
- Traditional analog telephone systems.

The signal changes continuously according to the information being transmitted.

## 4.2 Digital Transmission

Digital transmission sends information using discrete signals, commonly representing 0s and 1s.

Examples:
- Data transmission between computers.
- Digital communication systems.

Digital transmission is widely used in modern computer networks.

## 4.3 Digital Data to Analog Signal – Modulation

Modulation is the process of converting digital data into an analog signal using a carrier signal.

Three basic modulation techniques:

### A. ASK – Amplitude Shift Keying

- Changes the amplitude of the carrier signal.
- Represents digital data using different amplitude levels.

### B. FSK – Frequency Shift Keying

- Changes the frequency of the carrier signal.
- Represents digital data using different frequencies.

### C. PSK – Phase Shift Keying

- Changes the phase of the carrier signal.
- Represents digital data using different phase values.

### Comparison of Modulation Techniques

| Technique | What Changes? |
|---|---|
| ASK | Amplitude |
| FSK | Frequency |
| PSK | Phase |

**Easy Memory Trick:**

- ASK → Amplitude changes.
- FSK → Frequency changes.
- PSK → Phase changes.

## 4.4 Analog Data to Digital Signal

Analog information must be converted into digital form for computer processing.

This is done using Analog-to-Digital Conversion (ADC).

The three major steps are:

1. Sampling
2. Quantization
3. Encoding

These steps are explained in Section 6.

---

# 5. Coding (Line Coding)

## 5.1 What is Line Coding?

Line coding is the process of converting digital data (0s and 1s) into digital signals for transmission through a communication medium.

Example:

Binary data:

`101100`

Line coding converts these bits into a corresponding signal pattern.

## 5.2 Types of Line Coding

The important types are:

1. Unipolar Encoding
2. Polar Encoding
3. Bipolar Encoding

## 5.3 Unipolar Encoding

In unipolar encoding, only one polarity of voltage is used to represent the bits.

Example:

- 1 = Positive voltage.
- 0 = Zero voltage.

**Important Point:** It uses only one voltage polarity apart from zero.

## 5.4 Polar Encoding

Polar encoding uses two voltage levels:

- Positive voltage.
- Negative voltage.

Important polar encoding techniques:

### A. NRZ – Non-Return-to-Zero

In NRZ encoding, the signal does not return to zero between consecutive bits.

There are two commonly studied types:

#### NRZ-L (Non-Return-to-Zero-Level)

The voltage level represents the bit value.

Example:

- 1 = Positive voltage.
- 0 = Negative voltage.

#### NRZ-I (Non-Return-to-Zero-Invert)

A transition (change in signal level) represents one of the binary values, conventionally 1.

The absence of a transition represents 0.

### B. RZ – Return-to-Zero

In RZ encoding, the signal returns to zero during each bit interval.

### Difference Between NRZ and RZ

| NRZ | RZ |
|---|---|
| Does not return to zero between bits | Returns to zero within each bit interval |
| Simpler signal representation | Requires more signal transitions |
| Generally more bandwidth-efficient | Generally requires more bandwidth |

### C. Manchester Encoding

Manchester encoding is a line coding technique in which every bit contains a transition in the middle of the bit interval.

Using a common convention:

- 0 = High-to-low transition.
- 1 = Low-to-high transition.

### Important Features

- Every bit has a mid-bit transition.
- Provides clock synchronization.
- Requires more bandwidth than basic NRZ in typical implementations.

**Remember: Manchester = Transition in the middle of every bit.**

### D. Differential Manchester Encoding

In Differential Manchester encoding:

- There is always a transition in the middle of each bit.
- The presence or absence of a transition at the beginning represents the bit value.

A common convention:

- 0 = Transition at the beginning.
- 1 = No transition at the beginning.

## 5.5 Bipolar Encoding

Bipolar encoding uses three voltage levels:

1. Positive voltage.
2. Zero voltage.
3. Negative voltage.

An important bipolar encoding technique is AMI.

### AMI – Alternate Mark Inversion

In AMI:

- Binary 0 = Zero voltage.
- Binary 1 = Alternating positive and negative voltage.

Example:

Three consecutive binary 1s can be represented as:

`+V, -V, +V`

### Important Features

- Uses three voltage levels.
- Binary 0 is represented by zero voltage.
- Consecutive binary 1s alternate between positive and negative voltages.

## 5.6 Comparison of Line Coding Techniques

| Encoding | Main Feature |
|---|---|
| Unipolar | One polarity and zero |
| Polar | Positive and negative voltage levels |
| NRZ | Does not return to zero between bits |
| RZ | Returns to zero during each bit interval |
| Manchester | Mid-bit transition |
| Differential Manchester | Mid-bit transition plus differential representation |
| Bipolar AMI | Alternating positive and negative voltage for 1s |

---

# 6. Sampling

## 6.1 What is Sampling?

Sampling is the process of measuring the value of an analog signal at regular time intervals.

An analog signal is continuous, but a digital system needs discrete values.

Therefore, the analog signal is measured at regular intervals to obtain samples.

Example:

When recording someone's voice, the continuous voice signal is measured at regular intervals to convert it into digital information.

## 6.2 Sampling Theorem – Nyquist Theorem

The Nyquist sampling theorem states:

To reconstruct a band-limited signal correctly, the sampling frequency must be at least twice the highest frequency present in the signal.

### Formula

\[
\boxed{f_s \geq 2f_{\max}}
\]

Where:

- \(f_s\) = Sampling frequency.
- \(f_{\max}\) = Highest frequency in the signal.

The minimum sampling frequency is called the **Nyquist Rate**.

### Example 1

The highest frequency of a signal is 1000 Hz.

Find the minimum sampling frequency.

Step 1: Write the formula.

\[
f_s = 2f_{\max}
\]

Step 2: Substitute the value.

\[
f_s = 2 \times 1000
\]

\[
\boxed{f_s = 2000 \text{ Hz}}
\]

Answer: 2000 samples per second.

### Example 2

A signal has a maximum frequency of 4000 Hz.

Find the minimum sampling rate.

\[
f_s = 2 \times 4000
\]

\[
\boxed{f_s = 8000 \text{ Hz}}
\]

**Shortcut:** Multiply the maximum frequency by 2.

## 6.3 Aliasing

Aliasing occurs when a signal is sampled at a frequency lower than the required Nyquist rate.

It causes different signal frequencies to appear indistinguishable in the sampled data.

### Important Points

- Sufficient sampling frequency → Proper representation is possible.
- Insufficient sampling frequency → Aliasing may occur.

## 6.4 Quantization

Quantization is the process of assigning sampled signal values to a limited number of discrete amplitude levels.

Example:

Suppose a system has four possible quantization levels:

- Level 0
- Level 1
- Level 2
- Level 3

Each sampled value is assigned to the nearest available level.

### Quantization Error

Quantization error is the difference between the original sample value and the assigned quantized value.

## 6.5 Encoding

After quantization, each quantized level is represented using binary bits.

Example:

Four possible levels can be represented using two bits.

| Quantization Level | Binary Representation |
|---|---|
| Level 0 | 00 |
| Level 1 | 01 |
| Level 2 | 10 |
| Level 3 | 11 |

### Three Steps of Analog-to-Digital Conversion

1. **Sampling:** Measure the analog signal at regular intervals.
2. **Quantization:** Assign the samples to discrete amplitude levels.
3. **Encoding:** Convert the quantized levels into binary codes.

### Correct Order

\[
\boxed{Sampling \rightarrow Quantization \rightarrow Encoding}
\]

---

# 7. Important Formulas

| Concept | Formula |
|---|---|
| Frequency | \(f = \frac{1}{T}\) |
| Time Period | \(T = \frac{1}{f}\) |
| Bandwidth | \(f_H - f_L\) |
| Nyquist Sampling Rate | \(f_s = 2f_{\max}\) |
| Bits required for L levels | \(\log_2 L\) |

### Example: Bits Required for Quantization Levels

If a signal has 8 quantization levels:

\[
Bits = \log_2 8
\]

\[
\boxed{Bits = 3}
\]

Therefore, 3 bits are required to represent 8 distinct levels.

---

# 8. Important VITMEE One-Mark Questions

| Question | Answer |
|---|---|
| Which is the lowest OSI layer? | Physical Layer |
| What is the OSI layer number of Physical Layer? | Layer 1 |
| What is the data unit of Physical Layer? | Bits |
| Which signal is continuous? | Analog |
| Which signal is discrete? | Digital |
| What is the unit of frequency? | Hertz (Hz) |
| What are the three signal characteristics? | Amplitude, Frequency, Phase |
| What is the frequency formula? | \(1/T\) |
| Which modulation changes amplitude? | ASK |
| Which modulation changes frequency? | FSK |
| Which modulation changes phase? | PSK |
| Which encoding has a mid-bit transition? | Manchester |
| Which encoding uses alternating polarity for 1s? | AMI |
| What does NRZ stand for? | Non-Return-to-Zero |
| What does RZ stand for? | Return-to-Zero |
| What is the Nyquist theorem related to? | Sampling |
| What is the Nyquist rate? | Twice the highest signal frequency |
| What is aliasing? | Effect caused by insufficient sampling |
| What follows sampling? | Quantization |
| What follows quantization? | Encoding |
| What are the three ADC steps? | Sampling, Quantization, Encoding |

---

# 9. Quick Revision – Must Remember

1. Physical Layer is the first layer of the OSI model.
2. Physical Layer transmits raw bits.
3. Analog signals are continuous.
4. Digital signals are discrete.
5. Amplitude represents signal height or strength.
6. Frequency represents cycles per second.
7. Phase represents the relative position of a waveform.
8. Frequency and time period are inversely proportional.
9. Bandwidth is the difference between highest and lowest frequencies.
10. ASK changes amplitude.
11. FSK changes frequency.
12. PSK changes phase.
13. Line coding converts digital data into digital signals.
14. Manchester encoding has a transition in the middle of every bit.
15. Differential Manchester uses a mid-bit transition and differential representation.
16. AMI alternates positive and negative voltage for successive 1s.
17. Sampling measures an analog signal at regular intervals.
18. Nyquist sampling rate is twice the maximum signal frequency.
19. Aliasing occurs due to insufficient sampling.
20. Quantization assigns sampled values to discrete amplitude levels.
21. Encoding converts quantized levels into binary codes.

---

# 10. Important Topics to Revise Before VITMEE

Prioritize these concepts while revising:

- OSI Physical Layer functions.
- Analog vs Digital signals.
- Amplitude, Frequency and Phase.
- Frequency and Time Period formulas.
- Bandwidth calculation.
- ASK, FSK and PSK.
- Unipolar, Polar and Bipolar encoding.
- NRZ-L and NRZ-I.
- NRZ vs RZ.
- Manchester and Differential Manchester.
- AMI encoding.
- Sampling theorem and Nyquist rate.
- Aliasing.
- Sampling, Quantization and Encoding.
- Number of bits required for quantization levels.

**End of Chapter 4 – Physical Layer**