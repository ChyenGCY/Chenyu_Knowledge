# Extracellular Recording and Fields

A microelectrode placed outside a neuron does not measure the action potential directly. It measures the field produced by the membrane currents that flow during the spike, and that field is dominated by the capacitive current, so the recorded waveform looks like the derivative of the action potential rather than the action potential itself. This chapter explains why the shape and polarity of an extracellular spike depend on where the electrode sits, how the spikes of different neurons are told apart, and how the field of a propagating action potential can be written as monopoles, dipoles and a quadrupole. The last section works that field out in full, since it is the same problem as extracellular stimulation run in reverse.

## Recording Methods

Every extracellular method is set by two quantities: how far the electrode is from the sources, and how much tissue its tip averages over. A tip that sits beside a cell sees that cell's currents directly. A scalp electrode sees a sum over a huge population of sources, and the skull and scalp smear that sum out. The same reasoning covers size. A small electrode is more local, so it records bigger signals from fewer sources, while a large electrode averages over a much larger tissue volume in which contributions of opposite sign partly cancel.

| Method | Where | Electrode area | Amplitude |
| --- | --- | --- | --- |
| EEG | On the scalp, over skull | 2–10 mm² | 10–200 µV |
| ECoG | On the cortical surface | 1–3 mm² | 5–1000 µV |
| Field potential / spikes | Microelectrode in the tissue | 2–50 µm² | 5–5000 µV |
| Intracellular | Inside the cell | 0.4–3.0 µm² | 100–100,000 µV |

The table runs in one direction. Moving down it, the electrode gets smaller and closer to the sources, and the signal gets larger and more local. The intracellular tip sees the full transmembrane potential, which can reach 100 mV, while an EEG electrode sees a few tens of microvolts through the skull. Scalp EEG and cortical ECoG are therefore not different kinds of signal so much as the same kind of field, sampled from farther away and averaged over a larger area. The figure below shows the same ordering on a logarithmic scale, with the electrode area on the horizontal axis and the typical signal amplitude on the vertical axis.

![Recording methods: where each electrode sits, and electrode area against signal amplitude](figures/p2-recording-methods.png)

*Figure: left, where each electrode sits relative to the cortex. Right, the typical electrode area and signal amplitude of each method on log axes. Moving right means a larger electrode; moving up means a larger signal. The boxes overlap at their edges because the real ranges depend on the preparation.*

Cortical neurons have been recorded since the 1950s. Recording in awake, moving animals came with Evarts (NIH, 1968) and Mountcastle (Johns Hopkins, 1975). Each step closer to the source buys a larger, more separable spike, which is why tip size and placement matter so much.

## Why a Spike Looks Like a Derivative

The membrane current density has two parts, a capacitive part and a resistive part:

\\[
J\_m = J\_{cap} + J\_{res} = C\frac{dV\_m}{dt} + G\_m V\_m\\]

The capacitive term is the current that charges and discharges the membrane capacitance. The resistive term is the ionic current through the conductances, and it follows the membrane voltage itself, so it is a broad, slow shape. The capacitive term is different. It is proportional to the rate of change of the voltage, so it is largest where the upstroke is steepest and again during repolarization. Because the sharp features dominate the shape of the field, the extracellular spike resembles the time derivative of the action potential: a sharp, biphasic deflection rather than the single hump of the intracellular waveform.

The left panel of the figure below shows this directly. The intracellular voltage (black) has a single broad peak. Its derivative (grey, dashed) has a sharp positive peak on the upstroke and a negative trough on repolarization. The extracellular spike (blue), recorded near the soma, is proportional to minus the membrane current, and it follows the derivative closely, with its large negative trough at the moment the upstroke is steepest. The sign is inverted because the extracellular electrode sees current leaving the membrane as a potential that is negative near a sink and positive near a source.

The extracellular field is therefore not an image of the action potential. It is an image of the membrane current, and that current is largest at the points of fastest voltage change. This is why an extracellular spike carries the timing and shape of the membrane current rather than a direct copy of the voltage, and why it can still be recognized, sorted and timed.

## Polarity Depends on Position

The same cell can produce waveforms of opposite polarity depending on where the electrode sits. The field depends on where the membrane current enters and leaves the cell, so the electrode's position relative to the sources and sinks decides the sign.

- **Ganglion cell.** The current loops leave one part of the cell and return through another, so the recorded spike depends on which loop the electrode sees.
- **Pyramidal cell.** Recorded along its depth, the waveform flips. Along the apical dendrite, where the membrane acts as a current source, the waveform is **positive-first**, and its amplitude is largest at middle depths along the dendrite. Near and below the soma, which acts as the current sink, the waveform is **negative-first**.
- **The lesson.** A single cell can look like two different units depending on the depth of the electrode, which matters for interpreting depth profiles and for attributing spikes to cells.

The middle panel of the figure below shows the pattern. The three upper traces, recorded on the dendrite, are positive-first, and the two lower traces, recorded near the soma, are negative-first. The sign change lies between the dendrite and the soma, where the membrane current changes from source to sink.

![Extracellular spike against the action potential, polarity against depth, and amplitude against distance](figures/p2-spike-vs-ap.png)

*Figure: left, the intracellular voltage (black), its derivative (grey, dashed) and the extracellular spike near the soma (blue), which tracks minus the membrane current. Middle, the pyramidal-cell waveform at several electrode depths: positive-first along the apical dendrite and negative-first near the soma. Right, peak spike amplitude against electrode position for a fast and a slow pyramidal tract neuron, showing how amplitude falls off with distance.*

## Amplitude Versus Distance

A spike's amplitude falls off steeply with the distance between the electrode and the cell. In the right panel of the figure, the amplitude drops to a small fraction of its peak within roughly 100 to 200 µm on either side. The peak itself depends on the cell. A fast pyramidal tract neuron, which is a larger cell with a larger membrane current, peaks near 356 µV at the closest position and is still visible over a wider range. A slow pyramidal tract neuron peaks near 200 µV and is seen over a narrower range.

The reason is the physics of the source. A cell's membrane current is a localized source of current, and its potential falls off with distance in the manner of the monopole and dipole fields developed in the [fields chapter](fields.md). Larger cells carry more current, so their fields are stronger at any distance and remain detectable farther away. A recording therefore tells you about both the electrode position and the size of the cell. Two units with the same waveform shape but different amplitudes may be the same cell at different distances, or different cells that happen to be at different distances, and the amplitude alone cannot decide between them.

## Telling Units Apart

### Wave shape

The shape of an extracellular spike says something about where in the neuron it originates. The left panel of the spike-sorting figure below compares a spike recorded from a cell body with a spike recorded from an axon.

- **Cell-body spike.** It has the **IS–SD break**, an inflection on the rising phase. The initial segment (IS), where the axon leaves the soma, fires first; the soma and dendrites (SD) fire after it. The two components sum to a rising phase with a visible kink. The spike is followed by a slow undershoot.
- **Axon spike.** It is narrow and has no inflection, since it lacks the soma–dendrite component that produces the kink.

The inflection is a useful marker. When a recording shows the break, the unit is most likely a cell body near the initial segment, and when it does not, the unit is most likely an axon passing the electrode.

### Spike sorting

Several neurons near one electrode produce overlapping spikes that must be assigned to their source. Three methods, progressively more informative, are used.

- **A) Level detectors.** A spike is accepted when its amplitude falls inside a window set by two thresholds. This uses no timing information. It works when the units have clearly different amplitudes, and fails when several units share similar amplitudes, since a window cannot separate them.
- **B) Template matching (DSP templates).** The waveform is compared at several specific times, the so-called goal posts, against amplitude windows set for the expected shape. The method uses the shape of the spike, not just its peak, so it separates units with similar peak amplitudes but different waveforms.
- **C) Stereotrodes and tetrodes.** Two or four closely spaced wires record the same spikes. A unit close to one wire is large on that wire and small on the others, and a unit on the other side has the opposite pattern. The ratio of amplitudes across the wires reflects each unit's location relative to the electrode, not its absolute size. Because the ratio is unchanged when the whole signal is scaled, it separates units even when their absolute amplitudes overlap.

The right-hand panel of the figure shows tetrode sorting. Unit A is large on wire 1 and small on wire 2, and unit B is the reverse. The two units are separated by the ratio, which is a property of geometry, even though their peak amplitudes on a single wire could be similar.

![Cell-body and axon spike shapes and three methods of spike sorting](figures/p2-spike-sorting.png)

*Figure: left, the cell-body spike (red) has an inflection on its rising phase, the IS–SD break, which the narrow axon spike (blue) does not have. The other three panels show sorting by a level window, by a template with timing windows, and by the amplitude ratio across the two wires of a tetrode.*

### Summary of the recording methods

The extracellular spike is the field of the membrane current, so its shape is set by the capacitive term and its polarity is set by the electrode's position relative to the sources and sinks. Its amplitude is set by the size of the cell and by distance. Each recording method is a choice of distance and area on the same underlying field. The rest of the chapter asks a more detailed question: how the field of a whole propagating action potential, rather than a single localized source, is described.

## Extracellular Fields from a Fibre

The field of a propagating action potential can be described in three equivalent ways, depending on the distance from the fibre.

- **Monopoles,** from the second spatial derivative of the membrane voltage, \\(\partial^2 v\_m/\partial x^2\\). The membrane current along the fibre is a source, a sink, then a source.
- **Dipoles,** from the first spatial derivative, \\(\partial v\_m/\partial x\\). The field is two opposing dipoles.
- **A quadrupole,** from the membrane voltage \\(v\_m\\) itself.

The farther away the electrode, the simpler the description is. Close to the fibre all three terms matter. Over one full action potential the monopole strengths sum to zero, so the net monopole term disappears, and the far field is dominated by the dipole term, which falls off as \\(1/r^2\\). The quadrupole term falls off faster still and matters only close to the fibre. The derivation below follows the cable model from the [cable chapter](cable.md) and the source descriptions from the [fields chapter](fields.md), and it ends with the lumped monopole model used to read an electrode's waveform as an action potential passes.

### Step 1: the line source

Each short piece \\(dx\\) of the fibre leaks a membrane current \\(i\_m\\,dx\\) into the surrounding volume. Each piece is a point source of current \\(I\_0 = i\_m\\,dx\\), and a point source in an infinite homogeneous volume conductor gives a potential \\(I\_0/(4\pi\sigma\_e r)\\), where \\(r\\) is the distance from the source to the field point. Summing the contributions of all pieces gives the field of the whole fibre:

\\[
\Phi\_e(x',y',z') = \frac{1}{4\pi\sigma\_e}\int\_A^B \frac{i\_m(x)\\,dx}{\sqrt{(x - x')^2 + (y - y')^2 + (z - z')^2}}\\]

Here \\((x',y',z')\\) is the electrode position, the integral runs along the fibre from \\(A\\) to \\(B\\), and \\(\sigma\_e\\) is the extracellular conductivity. This is the starting point, and it is exact for a line of point sources in an infinite homogeneous conductor. Everything that follows is a way of writing the integrand in terms of quantities that are easier to measure.

### Step 2: replacing \\(i\_m\\) with the membrane voltage

The membrane current \\(i\_m\\) is not directly measured. The useful quantity is the membrane voltage profile \\(v\_m(x)\\), so the next step is to express \\(i\_m\\) in terms of \\(v\_m\\). The cable equations give this. From the intracellular ladder, the internal potential changes along the fibre as the internal axial current flows, \\(\partial\phi\_i/\partial x = -I\_i r\_i\\), and the internal current loses charge through the membrane, \\(\partial I\_i/\partial x = -i\_m\\). Differentiating the first and using the second gives

\\[
\frac{\partial^2 \phi\_i}{\partial x^2} = r\_i\\, i\_m \qquad \Rightarrow \qquad i\_m = \frac{1}{r\_i}\frac{\partial^2 \phi\_i}{\partial x^2}\\]

where \\(r\_i = R\_i/(\pi a^2)\\) is the axial resistance per unit length, and \\(a\\) is the fibre radius. Two assumptions simplify this. First, the extracellular axial resistance is small compared with the intracellular one, \\(r\_e \ll r\_i\\), so the outside is effectively an equipotential along the fibre. Second, the extracellular potential is small compared with the internal potential, \\(\phi\_e \ll \phi\_i\\), so the transmembrane voltage is \\(v\_m = \phi\_i - \phi\_e \approx \phi\_i\\). With these, \\(1/r\_i = \pi a^2\sigma\_i\\), and the membrane current is

\\[
i\_m \approx \pi a^2\sigma\_i\\,\frac{\partial^2 v\_m}{\partial x^2}\\]

This is the central result of the step. The membrane current per unit length is proportional to the curvature of the membrane voltage, with the factor \\(\pi a^2\sigma\_i\\) set by the fibre's cross-section and its intracellular conductivity. The same curvature result appears in the cable chapter for the full ladder; here it is used as the source term of the field. Substituting into the line-source integral gives

\\[
\Phi\_e = \frac{a^2\sigma\_i}{4\sigma\_e}\int \frac{\partial^2 v\_m}{\partial x^2}\\,\frac{1}{r}\\,dx\\]

Two things follow from this equation. The extracellular potential is determined entirely by the membrane voltage profile along the fibre, so the field can be computed without knowing the individual ionic currents. And the result is proportional to \\(a^2\\): the field from a fibre grows with its cross-sectional area, and so with the square of its radius. A thick fibre produces a large extracellular signal even when its voltage profile is no different from that of a thin one. The form printed as Eq. 8.10 in Plonsey contains an error, so the form derived here should be used.

### Step 3: three equivalent source descriptions

The same field can be written as a distribution of monopoles, dipoles or quadrupoles, and each description is useful for a different question.

**Monopole density.** Directly from Step 2, the membrane current is a monopole density, \\(i\_m = \pi a^2\sigma\_i\\,\partial^2 v\_m/\partial x^2\\). As an action potential travels along the fibre, the second derivative is positive at the foot of the rising edge, negative at the peak, and positive at the foot of the falling edge. The monopole density is therefore a source, then a sink, then a source, and the sink sits at the peak.

**Dipole density.** Integrating the line-source integral by parts moves one derivative from \\(v\_m\\) to the kernel \\(1/r\\). The boundary terms vanish because the voltage returns to rest at both ends of the fibre, and what is left is

\\[
\Phi\_e = \frac{1}{4\pi\sigma\_e}\int \left(-\pi a^2\sigma\_i\\,\frac{\partial v\_m}{\partial x}\\,dx\right)\\,\vec{a}\_x\cdot\nabla\left(\frac{1}{r}\right)\\]

Each element of the integral has the form of the dipole potential from the fields chapter, \\(\vec p\cdot\nabla(1/r)/(4\pi\sigma\_e)\\), with a dipole moment \\(\vec p\\) of magnitude \\(\pi a^2\sigma\_i\\,\partial v\_m/\partial x\\,dx\\) pointing along the fibre. The minus sign comes from the integration by parts. The axial dipole density is therefore

\\[
p = -\pi a^2\sigma\_i\\,\frac{\partial v\_m}{\partial x}\\,dx \quad [\text{A}\cdot\text{m}]\\]

This assumes all dipoles lie on the fibre axis. When the fibre's radius is not small compared with the distance to the electrode, the dipoles are better spread uniformly across the cross-section. The volume dipole density is the axial dipole divided by the cross-sectional area,

\\[
\tau\_v = \frac{p}{\pi a^2} = -\sigma\_i\\,\frac{\partial V\_m}{\partial x}\\,\vec{a}\_x\\]

The volume density is independent of the fibre radius. Its value is set by the axial gradient of the voltage and the intracellular conductivity alone, so a thick fibre and a thin fibre with the same voltage gradient have the same volume dipole density. The thick fibre's larger total dipole moment comes entirely from its larger cross-section.

**Quadrupole density.** Integrating by parts once more moves the second derivative onto the kernel as well. What remains depends on \\(v\_m\\) itself, with no spatial derivative. Two opposing dipoles separated by \\(dx\\) form a quadrupole, and its density is

\\[
q(x) = \pi a^2\sigma\_i\\,v\_m(x)\\]

The quadrupole potential falls off faster than either the monopole or the dipole term, so it matters mainly close to the fibre. It is included because it completes the set of three equivalent descriptions and because it is the term that carries the voltage profile itself.

### Lumped sources

The distributions above are smooth, but an action potential can be approximated by a few point-like sources. Integrating the monopole density \\(\pi a^2\sigma\_i\\,\partial^2 v\_m/\partial x^2\\) over each region of the profile gives a total monopole strength for that region. Over a region \\([x\_a, x\_b]\\) the integral collapses to the change in slope,

\\[
m\_1 = \pi a^2\sigma\_i\int\_{x\_a}^{x\_b}\frac{\partial^2 v\_m}{\partial x^2}\\,dx = \pi a^2\sigma\_i\left[\frac{\partial v\_m}{\partial x}(x\_b) - \frac{\partial v\_m}{\partial x}(x\_a)\right]\\]

For a triangular action potential with a constant rising slope \\(A\_{max}\\) and a constant falling slope \\(B\_{max}\\), the slope is zero at rest, jumps to \\(A\_{max}\\) at the foot of the rising edge, drops to \\(-B\_{max}\\) at the peak, and returns to zero at the foot of the falling edge. The second derivative is therefore concentrated at three corners, and the three lumped monopoles are the jumps in slope at those corners:

\\[
m\_1 = \pi a^2\sigma\_i\\,A\_{max}, \qquad m\_2 = -\pi a^2\sigma\_i\\,(A\_{max} + B\_{max}), \qquad m\_3 = \pi a^2\sigma\_i\\,B\_{max}\\]

The three monopoles sum to zero: \\(m\_1 + m\_2 + m\_3 = 0\\). The sum is zero because the slope returns to zero at both ends of the profile, so one action potential carries no net current out of the fibre. The source at the foot of the rise, \\(m\_1\\), is balanced by the sink at the peak, \\(m\_2\\), and the source at the foot of the fall, \\(m\_3\\). The middle monopole is the largest in magnitude, because it is the sum of the other two. The slopes \\(A\_{max}\\) and \\(B\_{max}\\) are magnitudes, always positive, and they are the steepest rising and falling slopes of the profile.

The dipole description has a matching lumped form. The total dipole moment of a region between \\(x\_1\\) and \\(x\_2\\) is

\\[
D = -\pi a^2\sigma\_i\int\_{x\_1}^{x\_2}\frac{\partial v\_m}{\partial x}\\,dx = \pi a^2\sigma\_i\left[v\_m(x\_1) - v\_m(x\_2)\right]\\]

For the rising edge, going from rest to peak, this is negative, \\(D\_{neg} = \pi a^2\sigma\_i(V\_{rest} - V\_{peak})\\), and for the falling edge it is positive, \\(D\_{pos} = \pi a^2\sigma\_i(V\_{peak} - V\_{rest})\\). The two dipoles are equal and opposite, in the same way that the three monopoles sum to zero. In both lumped models each source sits at the centre of its region, which for the triangle means the corner where the slope changes.

### Total field and the triangular approximation

Put the three monopoles at the corners of the triangle and the field at an electrode becomes a sum of three terms, one for each monopole, each divided by its distance from the electrode. Let \\(D\_1\\) be the width of the rising edge and \\(D\_2\\) the width of the falling edge, with the peak height \\(v\_{T\\,max}\\). The slopes are

\\[
A\_{max} = \frac{v\_{T\\,max}}{D\_1}, \qquad B\_{max} = \frac{v\_{T\\,max}}{D\_2}\\]

and the extracellular potential at an electrode a distance \\(r\_1\\), \\(r\_2\\), \\(r\_3\\) from the three monopoles is

\\[
\Phi\_e = \frac{a^2\sigma\_i}{4\sigma\_e}\left(\frac{A\_{max}}{r\_1} - \frac{A\_{max} + B\_{max}}{r\_2} + \frac{B\_{max}}{r\_3}\right)\\]

As the action potential passes the electrode, the three distances change, and \\(\Phi\_e\\) passes through three phases. It is positive while the rising edge is approaching, negative when the peak is closest, and positive again as the falling edge recedes. The triphasic shape is the signature of an action potential recorded from a fibre, and the next subsection uses it to read the waveform.

### Recording with lumped monopoles

The lumped description also explains what an electrode records as the action potential passes it. Consider the traveling triangle with its three monopoles, and let the electrode sit a fixed distance from the fibre. As the action potential approaches, the first positive monopole is closest and dominates, so the electrode sees a small positive deflection. As the peak comes nearest, the negative monopole is the closest source and its contribution is the largest, so the electrode sees a large negative deflection. As the action potential recedes, the second positive monopole dominates, and the electrode sees the second positive deflection. The sign pattern + − + is the sign pattern of the second spatial derivative of the membrane voltage, as the monopole description showed.

The lumped model gives a simple way to sketch the waveform. Draw the two straight edges of the triangle. The places where the edges leave the baseline and meet at the peak are the locations of the monopoles, with the largest monopole at the peak. The steeper edge of the triangle gives the larger of \\(m\_1\\) and \\(m\_3\\), and \\(m\_2\\), which is their negative sum, is always the largest in magnitude. Only the relative sizes are needed to draw the waveform's shape, which is why the lumped model is useful for sketches even when the absolute values are not known.

The geometry of the fibre matters as much as the source strengths, and the lumped model makes this clear. If the action potential travels around a circle centred on the electrode, all three monopoles are the same distance from the electrode. Their weighted sum is then \\(\sum m\_k / r\\), which is zero because the monopoles sum to zero, so the electrode records nothing. The same geometry makes stimulation from that position ineffective, unless the stimulus current is raised very high. If the fibre bends toward the electrode near its point of closest approach, the negative monopole is the nearest source and the two positive monopoles are farther away, so they cancel less of it. The recorded waveform is then larger, and the difference can be on the order of a millivolt. The bent fibre records best, and the circle records nothing.

The right-hand panel of the lumped-monopole figure shows the recorded waveform as the action potential passes, and the left-hand panel shows the triangle and the three monopoles that produce it.

![Lumped monopole model of a traveling action potential and the waveform an electrode records](figures/p2-lumped-monopoles.png)

*Figure: left, the triangular membrane voltage profile of a traveling action potential with the three lumped monopoles beneath it, m1 (+), m2 (−) and m3 (+), where m1 + m3 equals the magnitude of m2. Right, the waveform an electrode records as the action potential passes, which resembles the second spatial derivative of the membrane voltage, plotted against the time the action potential takes to pass the electrode.*

## Summary

- The extracellular spike is the field of the membrane current, \\(J\_m = C\\,dV\_m/dt + G\_m V\_m\\). The capacitive term dominates the sharp features, so the spike looks like the derivative of the action potential.
- Polarity depends on where the electrode sits. Positive-first waveforms are recorded near the sources on the dendrite, and negative-first waveforms near the sink at the soma.
- Amplitude falls off within roughly 100 to 200 µm, and larger cells are detectable farther away.
- The cell-body spike has an IS–SD break on its rising phase, and the axon spike does not. Units are separated by a level window, by a template with timing windows, or by the amplitude ratio across the wires of a tetrode.
- The field of a propagating action potential follows from the cable model. The membrane current is \\(i\_m \approx \pi a^2\sigma\_i\\,\partial^2 v\_m/\partial x^2\\), and the extracellular potential is

\\[
\Phi\_e = \frac{1}{4\pi\sigma\_e}\int\frac{i\_m\\,dx}{r}, \qquad i\_m = \pi a^2\sigma\_i\frac{\partial^2 v\_m}{\partial x^2}\\]

- The same field has three equivalent descriptions: monopoles from \\(\partial^2 v\_m/\partial x^2\\), dipoles from \\(\partial v\_m/\partial x\\), and a quadrupole from \\(v\_m\\). The dipole moment of a segment is \\(p = -\pi a^2\sigma\_i\\,\partial v\_m/\partial x\\,dx\\) and the quadrupole density is \\(q = \pi a^2\sigma\_i v\_m\\).
- The lumped monopoles are \\(m\_1 = \pi a^2\sigma\_i A\_{max}\\), \\(m\_2 = -\pi a^2\sigma\_i(A\_{max} + B\_{max})\\) and \\(m\_3 = \pi a^2\sigma\_i B\_{max}\\), and they sum to zero. The triangular approximation gives the recorded triphasic waveform, \\(\Phi\_e = \frac{a^2\sigma\_i}{4\sigma\_e}\left(A\_{max}/r\_1 - (A\_{max}+B\_{max})/r\_2 + B\_{max}/r\_3\right)\\).
- A fibre produces the largest signal when it bends toward the electrode and no signal when it circles the electrode.

## References

- Neuromethods, the series' chapter on extracellular single-unit recording.
- Plonsey, *Bioelectricity: A Quantitative Approach*, chapter 8 (extracellular fields from a fibre).

## See Also

- [The Cable Equation and Propagation](cable.md): the core-conductor ladder and the membrane current as the curvature of the voltage.
- [Fields, Volume Conductors, and Sources](fields.md)
- [The Compartment Model and the Activating Function](compartment-model-and-activating-function.md): the stimulation side of the same field, which the derivation here runs in reverse.: the monopole and dipole fields used throughout this chapter.
- [Hodgkin–Huxley Kinetics and Excitation](hodgkin-huxley.md): the action potential whose membrane current produces the extracellular spike.
- [The Electrode–Electrolyte Interface](electrode-interface.md): the electrode side of recording, including the interface that the recorded signal passes through.
- [Motor Units, the Neuromuscular Junction and EMG](motor-units-and-emg.md): the same extracellular field applied to muscle fibres, which is the basis of EMG.
- [Neural Recording and Decoding](../neural-control-of-movement/recording-decoding.md): how these recordings are used to decode neural activity.
