# Motor Units, the Neuromuscular Junction and EMG

The electromyogram is the extracellular field of muscle fibres as they fire, and what it shows depends on a chain of biology that starts at the spinal motor neuron and ends at the muscle fibre membrane. This chapter follows that chain. It covers how one motor neuron and the fibres it drives form a motor unit, why the junction between nerve and muscle has to amplify the signal rather than pass it along directly, how the nervous system grades force, and what the EMG spectrum shows when a muscle fatigues. The needle and surface recordings are read in terms of the field theory of the [previous chapter](extracellular-recording-and-fields.md).

## Motor Units

### Anatomy

A **motor unit** is one motor neuron together with every muscle fibre it innervates. Depending on the muscle, a unit contains from as few as 5 fibres to as many as 1000. Fine control of a small muscle, such as the muscles of the hand, uses units with few fibres, while the large postural muscles use units with many.

Each branch of the motor axon ends on its fibre at a **motor end plate**. The end plates of a unit do not spread randomly along the muscle. They cluster in a band near the middle of the muscle, about 2 cm wide, called the **motor point**. Because the end plates of one unit lie in the same band, all of its fibres receive their input close to the same place and time, and they activate nearly together. This synchrony is what makes the units' signals recognisable in the recordings later in the chapter.

The sizes matter for everything that follows. The nerve terminal is about 1 µm across. The muscle fibres are 10 to 100 µm in diameter, which is between ten and a hundred times the terminal's diameter. The muscle action potential travels along the fibre at about 4 m/s and spreads inward along the transverse tubules (T-tubules), so that the whole fibre is activated and can trigger calcium release from the interior.

The junction itself works through a chemical message. Calcium entering the nerve terminal is the second messenger that triggers the release of acetylcholine (ACh) from synaptic vesicles. Bernard Katz won a Nobel Prize for his work on synaptic release, including the role of calcium. The ACh receptors on the muscle are not voltage-gated. They are **chemically gated** channels, which open when ACh binds, and their density is about ten times that of the sodium and potassium channels of the squid axon.

### Why the junction must amplify

The junction is not a simple electrical connection, and the reason can be stated with one conservation law and one number. Kirchhoff's current law says that the current leaving the nerve terminal must equal the current entering the muscle fibre, \\(I\_m = I\_N\\). The current density, however, depends on how far that current spreads. Current per unit membrane area is the total current divided by the circumference over which it flows, and that circumference is proportional to the diameter of the cell. A muscle fibre that is much wider than the nerve terminal therefore sees a much smaller current density for the same current:

\\[
\frac{d\_{nerve}}{d\_{muscle}} = \frac{1.5}{50} = 0.03, \qquad J\_m\\,(2\pi a\_m) = J\_N\\,(2\pi a\_N) \quad \Rightarrow \quad J\_m \approx 0.03\\,J\_N\\]

The nerve terminal is about 33 times narrower than the muscle fibre, so the current density the muscle receives directly is only about 3% of the density at the terminal. The figure below shows this geometry on the left, and the amplifying junction on the right.

The threshold for excitation is set by the safety factor. A nerve impulse must deliver several times the current needed to excite the next cell, so that small variations do not cause failure. With a safety factor of 6 to 10, the muscle needs a current density of about one over the safety factor, or 10 to 17% of the nerve's density. Direct electrical coupling delivers only 3%, which is three to six times too little. The junction has to supply the rest.

It does so by amplification. The small current from the nerve releases ACh, which opens many chemically gated channels on the muscle membrane. The current that flows through those channels is driven by the electrochemical gradients that the muscle already maintains, so the output current comes from the muscle's own reserves, not from the nerve. The junction therefore behaves like a voltage follower or impedance transformer: the nerve sets the state of the junction with a low-power signal, and the muscle supplies the current. This is why the neuromuscular junction is a chemical synapse even though electrical coupling would seem simpler.

![Motor unit and the neuromuscular junction as a chemical amplifier](figures/p2-motor-unit-nmj.png)

*Figure: left, a motor unit: one motor neuron (black) branching to several fibres, with the end plates clustered in the motor point band. Right, the junction as an amplifier. The same current from a 1 µm terminal spreads over a fibre about 33 times wider, so the direct current density is about 3% of the terminal's density, which is below the 10% needed. ACh release changes the picture.*

### Acetylcholine as the first transmitter analysed

ACh at nicotinic receptors is the transmitter of the neuromuscular junction, and it was the first neurotransmitter to be worked out in detail. Four properties made it accessible.

1. **Structure.** Freeze-fracture imaging of the junction, at Woods Hole, showed its structure.
2. **Receptor purification.** Cobra venom binds nicotinic receptors tightly, which gave a practical route to isolating them.
3. **Quantal release.** Release comes one vesicle at a time. Values for the number of molecules per vesicle vary between sources. One figure given is about 30 molecules, while most textbooks give several thousand. The exact number matters less than the principle it illustrates: transmitter is released in discrete packets, and each packet produces a small, fixed response in the muscle.
4. **Blockade.** Curare binds the ACh receptor and blocks it, so the junction can be silenced pharmacologically.

### Toxins at each step

Each of the common toxins acts at a different step of the same chain, and the result of blocking each step is different. Matching the toxin to the step is a good way to check the logic of the junction.

| Agent | Action | Result |
| --- | --- | --- |
| Botox (botulinum toxin; tetanus toxin is related) | Blocks ACh **release** | Paralysis |
| Curare, cobra venom | Bind the ACh **receptor** | Block transmission |
| Nerve gas | Inhibits **acetylcholinesterase**, the enzyme that breaks down ACh | ACh stays, over-excitation |
| Black widow latrotoxin | Causes mass **exocytosis**, independent of Ca²⁺ | Vesicles depleted |

Botulinum toxin acts on the terminal's release machinery, so the nerve signal arrives but no transmitter is released, and the muscle goes silent. Curare and cobra venom leave release intact but occupy the receptors, so the released ACh has nothing to act on. Nerve gas works after release: it blocks the enzyme that clears ACh from the cleft, so the transmitter stays and the muscle is over-excited. Black widow latrotoxin forces vesicles to fuse without the calcium signal, which can empty the terminal. The four outcomes are very different even though all four affect the same junction, because each one interrupts a different link.

### Red and white fibres

A motor unit's fibres are not all the same. Muscles contain fatigue-resistant, slow **red** fibres and fast, fatigable **white** fibres, and the difference is in both the energy supply and the speed of contraction.

Red fibres contain a lot of myoglobin, which gives them their colour, and they make most of their ATP through oxidative phosphorylation. They contract slowly and are very resistant to fatigue. White fibres have a different ATPase, cycle ATP faster and contract faster, but they fatigue sooner.

| | Red (slow) fibres | White (fast) fibres |
| --- | --- | --- |
| Energy and colour | Much myoglobin, oxidative metabolism | Different ATPase, faster ATP cycling |
| Speed | Slow | Fast |
| Force per area | About 32 N/cm² | About 32 N/cm² |
| Power (force × velocity) | Lower | Higher, because the fibres are faster |
| Fatigue | Very resistant | Fatigue quickly |
| Fibres per neuron | Fewer | More; one neuron can drive up to about 1000 |

The force per unit area is about 32 N/cm² in both types, so white fibres are not stronger. They are more **powerful**, because power is force times velocity and white fibres shorten faster for the same force. The distinction is easy to reverse, so it is worth stating directly: strength is set by force per area and power by force times speed.

The recruitment order follows from the motor neurons. Smaller motor neurons have lower thresholds and are recruited first, so the small red units come on at low effort and keep firing for the whole contraction. White units are recruited later, at higher effort, and their larger neurons drive more fibres, which is why their contribution to the EMG is larger.

## EMG: What the Electrodes Record

The EMG is the extracellular field of the muscle fibres as they fire, so it follows the same rules as the field of an axon. Each active fibre is a source of current, and the field of a whole motor unit is the sum of the fields of its fibres. A needle electrode sits close to a few units and records their individual waveforms. A surface electrode sits far away and records a low-passed sum of every unit under it. Because that sum is random-looking with zero mean, its spread, or the mean of its rectified version, measures how hard the nervous system is driving the muscle.

### Needle EMG

A needle electrode picks up signals from within a radius of about 2 to 10 mm. Within that range, the dipole fields of the active fibres fall off steeply with distance, so the signal is dominated by the fibres nearest the tip. The waveform the needle records from one motor unit is called a motor unit action potential (MUAP), and its shape tells the clinician whether the unit is healthy.

| Muscle | What the needle sees | Why |
| --- | --- | --- |
| Healthy | Clean, well-aligned MUAPs | Fibres of one motor unit fire together and at similar times, so their fields add to a consistent shape |
| Unhealthy | Poorly aligned MUAPs, especially at fibre ends: small and polyphasic | Fibres no longer fire in step, so their contributions arrive at different times and partly cancel |
| Reinnervated | Very large MUAPs | Surviving neurons sprout and take over neighbouring fibres, so one unit's fibres sit in adjacent clusters and their fields add |

In a healthy muscle, the fibres of a unit fire together, so their dipole fields add into a single, clean waveform with a few clear phases. When the fibres are out of step, the same fields arrive at different times, so the sum breaks into several small, out-of-phase bumps. This is the polyphasic pattern of a diseased muscle. In reinnervated muscle, the fibres of one unit have been spread into clusters, which sit close together, so their fields add in phase and produce a very large potential.

### Surface EMG

A surface electrode is placed on the skin over the muscle, in a pair about 1 to 3 cm apart. It cannot resolve individual units. What it records is a low-pass filtered average of all the motor units under the electrode. The tissue between the fibres and the skin acts as a spatial and temporal filter, smoothing out the sharp, high-frequency features of each MUAP, so the surface signal has less high-frequency content than the needle signal. This filtering is also why the surface spectrum sits lower than the needle spectrum, a point developed in the section on fatigue.

The electrodes are made of Ag–AgCl with conducting gel. The gel carries ionic current in the skin, and the metal carries electronic current in the wires. Each electrode-electrolyte junction has a half-cell potential, which acts as a small battery at the electrode. [The electrode-interface chapter](electrode-interface.md) describes why Ag–AgCl is the standard choice: its half-cell potential is among the lowest. The remaining DC offset is larger than the EMG itself, and a high-pass filter removes it before amplification. The amplifier design that allows this is covered in the [amplifier chapter](amplifiers.md).

![Needle and surface EMG, amplitude statistics and activation dynamics](figures/p2-emg-overview.png)

*Figure: top left, needle recordings of a healthy (green), poorly aligned (blue) and reinnervated (red) motor unit, with the healthy shape clean and the reinnervated shape very large. Top right, surface EMG from two motor units at a low rate, at a higher rate, and with more recruited units, which all raise the signal's spread. Bottom left, the amplitude histogram of the raw surface signal is Gaussian (black) and the rectified distribution (red) has its mean at about 0.8σ. Bottom right, a brief burst of neural drive (black) produces an activation (purple) that rises and decays over about 150 ms.*

### Firing rate and recruitment

The nervous system grades force in two ways, and both raise the EMG.

- **Recruitment.** More motor units join the contraction. The units are recruited in order of size, so the later units are larger and produce larger MUAPs. A recruited unit adds its own MUAPs, and the larger units raise the amplitude of the total signal.
- **Firing rate.** The units already active fire more often. There are more MUAPs per second, so their waveforms overlap more, and the sum grows larger.

The firing-rate range of a motor unit is roughly from about 5 pulses per second, where it is recruited, up to about 50 to 60 pulses per second at maximum. The firing rate also shows up in the spectrum, because it sets how often the same waveform repeats.

The first panel of the figure below shows recruitment and rate together. Each unit's firing rate rises with effort from a unit-specific starting point. The red units start at low effort and the white units start later, at higher effort, and all the lines reach the same maximum. The middle panel shows why the red and white units differ. The right panel shows the consequence for the EMG. The raw signal broadens as more units become active, and its rectified, low-passed envelope grows with effort.

![Recruitment and firing rate, red and white fibres, and the rectified EMG envelope](figures/p2-recruitment-rectified.png)

*Figure: left, firing rate against effort for four motor units: the red units start at low effort and the white units join later, and all reach about 55 pulses per second at maximum. Middle, the red and white fibres compared on force per area (equal), contraction speed, power and fatigue resistance. Right, a raw EMG burst, its rectified version and the low-pass envelope, which tracks how hard the muscle is being driven.*

### The raw EMG is Gaussian

The raw surface EMG is a sum of many overlapping MUAPs, each with random timing. Because the sum involves many independent contributions, its amplitude distribution approaches a Gaussian by the central limit theorem:

\\[
P(V) = \frac{1}{\sqrt{2\pi}\\,\sigma}\\,e^{-V^2/2\sigma^2}\\]

The probability that a sample lies between \\(V\_1\\) and \\(V\_2\\) is the area under \\(P(V)\\) between those values. The distribution has three moments that matter. Its total area is 1, so it is a probability density. Its mean is zero:

\\[
\int V\\,P(V)\\,dV = 0\\]

This is because each MUAP is biphasic or triphasic and its positive and negative parts roughly balance, so the mean of the raw signal carries no information. Its second moment is the variance:

\\[
\int V^2\\,P(V)\\,dV = \sigma^2\\]

The standard deviation \\(\sigma\\) is therefore the quantity to measure. Both recruitment and firing rate raise it. For a train of pulses that arrive at random times, the variance is proportional to the rate at which the pulses arrive, multiplied by the energy of each pulse (Campbell's theorem). A higher firing rate means more pulses per second and so more variance. A larger recruited unit means each pulse carries more energy, which again raises the variance. The standard deviation of the raw surface EMG is therefore a measure of the intensity of muscle activity, the net neural drive \\(u(t)\\), and the mean of the raw signal is useless as a measure because it is always zero.

### Rectified EMG and its mean

Rectifying the EMG takes the absolute value \\(\|V\|\\). The Gaussian then folds over onto the positive axis, and its mean is no longer zero:

\\[
p(\|V\|) = \frac{2}{\sqrt{2\pi}\\,\sigma}\\,e^{-V^2/2\sigma^2}, \qquad V \geq 0\\]

The mean of the rectified signal is the first moment of this distribution:

\\[
\overline{\|V\|} = \int\_0^\infty V\\,p(\|V\|)\\,dV = \frac{2}{\sqrt{2\pi}\\,\sigma}\cdot\sigma^2 = \sqrt{\frac{2}{\pi}}\\,\sigma \approx 0.8\\,\sigma\\]

The mean of the rectified EMG is proportional to \\(\sigma\\), so it measures the same neural drive, but unlike the raw mean it is a positive number that can be read directly. This is why EMG is usually rectified and then averaged, or rectified and low-pass filtered to give an envelope. The envelope follows the drive \\(u(t)\\) and is the usual basis for estimates of muscle effort.

### Activation dynamics

Muscle activation \\(a(t)\\) does not follow the neural drive \\(u(t)\\) instantly. Calcium release, cross-bridge formation and the mechanical build-up of force all take time, so a brief burst of drive produces an activation that rises and decays over about 150 ms. A simple model treats this as a first-order low-pass filter:

\\[
\dot{a}(t) + \frac{1}{\tau\_{act}}\\,a(t) = \frac{1}{\tau\_{act}}\\,u(t)\\]

The solution from rest, \\(a(0) = 0\\), is a weighted average of the past drive, with an exponential weight that decays into the past:

\\[
a(t) = \frac{1}{\tau\_{act}}\int\_0^t e^{-(t-s)/\tau\_{act}}\\,u(s)\\,ds\\]

A burst of drive much shorter than \\(\tau\_{act}\\) produces an activation that peaks after the burst ends and then decays with the time constant \\(\tau\_{act}\\), which is the behaviour in the bottom-right panel of the EMG figure. The model assumes the same time constant for activation and deactivation, which is a simplification; musculoskeletal models often let the two differ.

## Fatigue and the EMG Spectrum

The power spectrum of the EMG describes how fast the signal fluctuates. A sharp, brief MUAP has a broad spectrum with much energy at high frequencies, while a slow, smeared waveform has its energy at low frequencies. Fatigue shifts the spectrum toward lower frequencies, and the shift is one of the most used markers of muscle fatigue.

![EMG power spectra of the needle, the surface and the fatigued surface](figures/p2-emg-spectrum.png)

*Figure: normalized EMG power spectra against frequency. The indwelling (needle) spectrum (green) is broadest and peaks highest, at roughly 200 to 300 Hz, with a long tail toward 1000 Hz. The surface spectrum (blue) peaks lower, near 100 Hz. The fatigued surface spectrum (red, dashed) peaks lower still, near 70 to 80 Hz, and is narrower.*

| Recording | Spectrum | Why |
| --- | --- | --- |
| Indwelling (needle) | Broadest, peaks highest at about 200 Hz and above, tail toward 1000 Hz | The electrode is close to the fibres, so the MUAPs are sharp |
| Surface | Peaks lower, near 100 Hz | Tissue between the muscle and the skin low-pass filters the signal |
| Surface, fatigued | Shifts lower still, near 70 Hz | Motor units fire more synchronously, giving broader, lumped waveforms |

The surface spectrum sits below the needle spectrum because the tissue between the fibres and the skin removes the sharp features of each MUAP. The tissue filters the field in space and in time, so the high-frequency content, which comes from the rapid edges of the MUAPs, is attenuated before it reaches the electrode. The needle is close to the fibres and sees those edges directly.

With fatigue, the motor units fire more synchronously. The MUAPs of different units bunch together in time instead of interleaving, so their sum becomes one broader, lumped waveform rather than a train of separate, sharp events. A broad waveform has less energy at high frequencies, so the spectrum moves down. The fatigued spectrum of the figure is narrower as well as lower, which is consistent with this picture. The change in the spectrum therefore reflects the timing of the units as much as their individual shapes.

## Summary

- A motor unit is one motor neuron and the 5 to 1000 fibres it drives. Its end plates cluster in the motor point band, so its fibres activate together.
- The junction must amplify. Conservation of current spreads the terminal's current over a fibre about 33 times wider, giving about 3% of the terminal's current density. The fibre needs roughly 10 to 17%, so the nerve releases ACh, which opens chemically gated channels and draws current from the muscle's own gradients:

\\[
J\_m\\,(2\pi a\_m) = J\_N\\,(2\pi a\_N) \quad \Rightarrow \quad J\_m \approx 0.03\\,J\_N\\]

- Each common toxin acts at one step: botulinum toxin at release, curare and cobra venom at the receptor, nerve gas at the enzyme that clears ACh, and black widow latrotoxin at exocytosis.
- Red fibres are slow and fatigue-resistant and are recruited first. White fibres are fast and fatigable and are recruited later. They have the same force per area, so white fibres are more powerful, not stronger.
- A needle sees single units: healthy units are clean, diseased units are small and polyphasic, and reinnervated units are very large.
- A surface electrode records a low-passed sum of the units under it, with gel, Ag–AgCl electrodes and a high-pass filter to remove the half-cell offset.
- Force is graded by recruitment and firing rate, and both increase the standard deviation of the raw EMG:

\\[
P(V) = \frac{1}{\sqrt{2\pi}\\,\sigma}\\,e^{-V^2/2\sigma^2}, \qquad \overline{\|V\|} = \sqrt{\frac{2}{\pi}}\\,\sigma \approx 0.8\\,\sigma\\]

- The activation lags the neural drive as a first-order low-pass filter, \\(\dot{a} + a/\tau\_{act} = u/\tau\_{act}\\), with a response of about 150 ms.
- The EMG spectrum is broadest for the needle, lower for the surface, and lower again with fatigue, because the tissue filters the surface signal and fatigued units fire more synchronously.

## References

- Plonsey, *Bioelectricity: A Quantitative Approach*, chapter 16 (motor units and the neuromuscular junction).

## See Also

- [Extracellular Recording and Fields](extracellular-recording-and-fields.md): the field of a fibre, which the EMG follows.
- [The Electrode–Electrolyte Interface](electrode-interface.md): the half-cell potentials and Ag–AgCl electrodes used in surface EMG.
- [Biopotential Amplifiers](amplifiers.md): the amplifier and high-pass filter that a surface EMG recording requires.
- [Electrical Stimulation of Excitable Tissue](excitation.md): the stimulation side of the same excitable membrane.
- [Neurophysiology Foundations](../neural-control-of-movement/neurophysiology.md): motor neuron pools and the recruitment of motor units.
- [Neural Recording and Decoding](../neural-control-of-movement/recording-decoding.md): where EMG sits among the other biosignals.
