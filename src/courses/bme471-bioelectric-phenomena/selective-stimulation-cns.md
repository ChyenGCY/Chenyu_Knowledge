# Selective Stimulation in the CNS

A small electrode placed in the brain touches several kinds of neural element at once: cell bodies, local interneurons, axons passing through the region, and the terminals of axons that synapse onto cells there. With ordinary square pulses, all of them have similar thresholds, so a stimulus that excites the cell you want also excites the fibres you do not want. This chapter asks what the elements are and how their differences in geometry, polarity preference, afterpotentials and response to waveform can be exploited to favour one element over another.

## The elements an electrode can excite

![The elements an electrode can excite, the two waveforms, and the selectivity curve](figures/p2-cns-elements.png)

*Figure: left, the elements around a single electrode. A is a local cell whose axon projects away from the region; B is a local cell that projects only locally; C is an axon of passage running past the electrode; D is a presynaptic terminal that synapses onto neurons in the region. Read the figure as a map of what the current can reach: the electrode is the same in every case, and the difference is which structure is closest to the current.*

Four kinds of element are typically near a stimulating electrode in the central nervous system:

- **Local cells with long projecting axons** (A). The cell body and dendrites lie near the electrode, and the axon leaves the region.
- **Local cells that project locally** (B), such as interneurons whose output stays within the same area.
- **Axons of passage** (C), which are fibres from elsewhere that run through the region. An axon of passage can be stimulated at any point along its length, and its action potential travels in both directions.
- **Presynaptic terminals** (D), which release transmitter onto neurons in the region. Stimulating a terminal does not make it fire a postsynaptic action potential directly. It changes the postsynaptic cell through the synapse.

The problem is that experimental studies suggest these elements all have similar thresholds, in both amplitude and frequency, when a plain square pulse is used. A stimulus that is just above threshold for one element is above threshold for the others as well. The solution is to model the structures, understand how each responds, and try different waveform shapes that separate the responses.

### Why square pulses do not discriminate

A plain square pulse has a single polarity and a single duration. Any element that is depolarized to threshold will fire, and the threshold depends mostly on how much current reaches the membrane and how close the electrode is. The electrode does not know which structure is which, so all of them respond at similar currents. Selectivity needs a property that the structures do not share. The candidates are geometry (diameter, orientation and end conditions), the polarity each element prefers, the afterpotential each element leaves behind after firing, and the shape of the waveform. Each of these is taken up in the sections below.

## Modelling the structures

### Input impedance

The response of a cell to a steady injected current can be described by its input impedance. Inject a constant current \\(I\\) into the cell through an intracellular electrode and measure the change in membrane potential:

\\[
\Delta V = I \cdot Z\_{in}\\]

The input impedance \\(Z\_{in}\\) is the effective resistance the cell presents to the current at the injection site. It depends on the membrane resistance and on the size of the cell, because a larger membrane area in parallel lowers the impedance, while a higher membrane resistance raises it. A cell with a high input impedance is driven far from rest by a small current, which makes it easier to stimulate by a nearby electrode.

Three cells of the spinal cord and brain give the following values:

| Cell | Input impedance | Second column |
| --- | --- | --- |
| Cerebellum: Purkinje cell | about 60 MΩ | 65 ms |
| Hippocampus: pyramidal cell | about 23 MΩ | 6 ms |
| Spinal cord: motor neuron | about 16 MΩ | 25 ms |

The impedances are in megohms. The second column is most naturally read as each cell's membrane time constant, the time over which its response to a step decays. The three values differ by almost a factor of four, and the Purkinje cell is the most resistive of the three, so the same electrode current produces the largest change in its membrane potential.

### End conditions in a finite cable

The input impedance of a neuron depends on how its processes end, not only on the cell body. A dendrite or axon is a cable, and the value of the input impedance at the injection site depends on what lies at the far end of the cable. Three models are useful.

| Model | End condition | Effect |
| --- | --- | --- |
| A: infinite cable | None | Voltage decays as \\(e^{-x/\lambda}\\) |
| B: finite, sealed end | No current out, \\(J = 0\\) (Neumann) | Current piles up, so \\(V\\) stays higher |
| C: finite, shorted end | Voltage held, \\(\Phi = 0\\) (Dirichlet) | The end pulls \\(V\\) down to zero |

The sealed end (B) is the highest. In a finite cable with no current leaving the end, all of the injected current must flow toward the other side of the cable or charge the membrane, so the local voltage is larger than for an infinite cable where current keeps flowing away from the site. The shorted end (C) does the reverse. The voltage is held at zero at the far end, so the cable acts as a sink, and the voltage at the injection site is smaller than for the infinite cable. In the worked model, the sealed end gives a voltage at the injection site about a third larger than the infinite cable, and the shorted end gives about a quarter less. The ordering, sealed above infinite above shorted, is what matters for selectivity.

The end condition therefore sets the input impedance. Two cells of the same diameter and length can have very different impedances if one ends in a sealed branch and the other in a shorted one. The end condition is a property of the cell's geometry and not of the electrode.

### Diameter

The response of a dendrite or axon depends strongly on its diameter. Dendrites taper from about 12 µm near the soma to less than 1 µm about 400 µm out, and the relative voltage they carry decays with distance from the soma. A thin process therefore carries less of the injected voltage, and its response is smaller.

For extracellular stimulation, the effect of diameter is more striking. Consider a current of 1 mA from an electrode 0.5 cm from the axon, which gives a peak extracellular potential of about 20 mV in the model. The membrane response grows strongly with fibre diameter. A 10 µm fibre responds far more than a 2 µm fibre under the same stimulus. The 2 µm fibre has internodes of about 200 µm, the 6 µm fibre has internodes of about 600 µm, and the 10 µm fibre has internodes of about 1000 µm. The larger internodal distance increases the change in extracellular potential across each internode, so the activating function sampled at the nodes is larger. The lower internal resistance of the larger fibre also helps, because the axial current it carries is less attenuated. The result is that the larger fibre is the one that responds, and selectivity by diameter is a real option when fibres of different size lie beside the electrode.

### Orientation

The response of a fibre depends on its orientation relative to the electrode, not only on its distance. A fibre that bends away from the electrode near the stimulus sees the extracellular potential change faster along its length than a straight fibre at the same distance. The activating function is larger at the bend:

\\[
\left.\frac{\partial^2 V\_e}{\partial x^2}\right\|\_{straight} < \left.\frac{\partial^2 V\_e}{\partial x^2}\right\|\_{bend}\\]

The reason is the same as in the discussion of the activating function. Where the fibre bends, its nearest point is closer to the electrode than its neighbours, so the second difference of the extracellular potential is larger, and the membrane is driven harder. Diameter and orientation together mean that two fibres at the same distance from an electrode can respond very differently, and the geometry of the fibre is a key handle on selectivity.

## Indirect stimulation through synapses

Stimulating presynaptic terminals (element D) excites or inhibits postsynaptic cells through their synapses. This is **indirect stimulation**, and it cannot be ignored, because a terminal in the stimulated region can drive a cell that is not itself stimulated by the current. The synaptic current is described by a conductance that rises and falls with time:

\\[
I\_{syn} = f\_{syn}\\,\bar g\_{syn}\\,(V\_{post} - E\_{syn}), \qquad f\_{syn}(t) = \frac{t}{t\_p}\\,e^{\\,1 - t/t\_p}\\]

The factor \\(f\_{syn}\\) is the fractional transmitter release. It is an alpha function, which rises quickly, peaks at \\(t = t\_p\\) with a value of 1, and then decays more slowly. The maximum conductance \\(\bar g\_{syn}\\) sets the strength of the synapse, and the reversal potential \\(E\_{syn}\\) sets its direction: an excitatory synapse has a reversal potential above threshold and depolarizes the postsynaptic cell, while an inhibitory synapse has one below rest and hyperpolarizes it.

The time profile is what makes indirect effects useful. Excitatory postsynaptic potentials are typically fast, and inhibitory ones are typically slow. Stimulating an area that contains both excitatory and inhibitory terminals onto a single cell therefore produces a fast depolarizing bump followed by a slow hyperpolarizing dip. The membrane sees both, and which one dominates at a given time depends on the timing of the stimulus.

High-frequency stimulation enhances the inhibition. Each stimulus adds to the slow inhibitory response, and at high rates the inhibitory potentials sum into a sustained hyperpolarization. This has two consequences. First, it blocks the cell's natural action potentials in its dendrites, because the sustained hyperpolarization holds the membrane below threshold. Second, it does not block stimulator-induced action potentials, because those are started directly in the axon and not in the dendrites. The stimulator can therefore continue to drive the axon while the cell's own output is suppressed.

## Three routes to the same output

The electrode can produce an output from a cell in three ways, which are shown in the figure above:

- **A:** stimulate the cell body directly.
- **B:** stimulate an axon of passage, whose action potential travels in both directions.
- **C:** stimulate the presynaptic terminals of one cell, C1, which in turn activate a second cell, C2.

All three can have similar thresholds with square pulses, so they are not separated by amplitude alone. They can be separated by polarity, which the next section takes up, and by frequency and waveform, which come after it.

## Choosing the target: polarity

Local cells and axons prefer opposite polarities, and this is the most basic selectivity mechanism.

**Local cells prefer anodic current.** The action potential of a local cell starts at a node of Ranvier that lies relatively far from the electrode. The anode's virtual cathode depolarizes the axon at that distance, and the action potential begins there.

**Axons prefer cathodic current.** The action potential of an axon starts directly under the electrode, where the cathode's depolarized centre is largest. The cathode is the efficient electrode for axons, as the previous chapter showed, because it takes the least current.

Polarity is a clean lever because it is a property of the stimulus and not of the element. Changing the sign of the current changes which structure is driven most easily, and a stimulator that can reverse polarity can switch between the two targets without moving the electrode.

## Choosing the target: frequency and afterpotentials

After an action potential, each element is left with a voltage change that decays over several milliseconds. This afterpotential changes the threshold for the next stimulus, and the change depends on the element.

![Afterpotentials of a myelinated axon and a cell body, with the stimulus threshold after a spike](figures/p2-afterpotentials.png)

*Figure: the membrane potential of a myelinated axon (top) and a cell body (bottom) after a spike at about 2 ms, with the second pulse of a 100 Hz train marked at about 12 ms. The dashed line is the threshold at rest, and the dotted line is the effective threshold after the spike. Read the dotted line as the threshold the second pulse must reach: it lies below the resting threshold for the axon, so the axon is easier to fire, and above it for the cell body, so the cell body is harder to fire.*

The axon has a depolarizing afterpotential, of about 5 mV lasting about 15 ms. After an action potential, the membrane of the axon remains slightly depolarized, so less additional current is needed to reach threshold. The effective threshold is therefore decreased. The cell body, by contrast, has a hyperpolarizing afterpotential of about 5 mV lasting about 15 ms. Its membrane sits further from threshold after firing, so the effective threshold is increased.

The consequence depends on the stimulus rate. At about 100 Hz, the first pulse fires both the axon and the cell body, since both are near threshold. The second pulse arrives while the cell body is still hyperpolarized and the axon is still depolarized, so it fires the axon only. A stimulus train at this rate therefore drives the axon and leaves the cell body silent, and the selectivity is produced by timing alone.

Two caveats apply. Some cell bodies still fire after their refractory period, just less often on average. And driving axons at 100 Hz may be unphysiological, because natural firing rates are much lower. The frequency effect is a real selectivity mechanism, but it is a property of the model and the stimulus, and it should be checked against the physiology before it is relied upon.

## Choosing the target: waveform shape

The most powerful lever is the shape of the waveform. The waveforms used for selectivity are charge-balanced but asymmetric: a long, low-amplitude pre-phase followed by a short, high-amplitude phase of the opposite polarity. Both phases carry roughly equal charge, so that no net charge is delivered to the tissue.

![Asymmetric charge-balanced waveforms for cell bodies and axons, and the selectivity curve](figures/p2-selective-waveforms.png)

*Figure: left, the two charge-balanced waveforms. The red waveform has a long, low cathodic pre-phase followed by a short anodic phase, which selects cell bodies. The blue waveform has a long, low anodic pre-phase followed by a short cathodic phase, which selects axons. Right, the selectivity curve: the percentage of cells activated against the percentage of fibres activated. The red curve bows toward cells, the blue curve bows toward fibres, and the dashed symmetric biphasic pulse lies between them. The further a curve bows from the diagonal, the more selective the waveform.*

| Waveform | Pre-phase | Main phase | Selectively activates |
| --- | --- | --- | --- |
| (1) | Long, low cathodic | Short anodic | Cell bodies |
| (2) | Long, low anodic | Short cathodic | Axons (fibres of passage) |

The mechanism for the axon waveform is easiest to understand as a two-step process: the pre-phase prepares the membrane, and the main phase fires it. For an axon, the first phase is anodic. It hyperpolarizes the membrane from about −70 mV toward −100 mV. This opens the inactivation gates, the \\(h\\) gates of the Hodgkin–Huxley model, which had been closed at rest. The effect is the same as anode break. At the end of the anodic phase the axon is primed: its sodium channels have recovered from inactivation, and it is more excitable than before. The cathodic main phase then fires the axon easily. The picture is a crouch followed by a jump: the membrane goes down first, and the cathodic phase then drives it up with more force.

For a cell body the order is reversed: the cathodic phase comes first, and the anodic phase fires the cell. The cell body is not an axon, and its response to a cathodic pre-phase is different from that of an axon, so the sign of the pre-phase is the discriminating feature.

The effect can be checked in a Hodgkin–Huxley simulation. A 0.2 ms cathodic pulse alone needs 33 µA/cm² to fire the axon. After a small anodic pre-phase that cannot fire the axon by itself, the same cathodic pulse needs only 29 µA/cm². The pre-phase lowers the threshold of the main phase, and the difference is large enough to matter in a stimulator.

The phases can be ramped at their leading edges, and usually are rather than being perfect rectangles. The ramp does not change which phase comes first, and the order is what does the selecting. The polarity of each phase should be labelled on any sketch, so that a reader can tell which phase is anodic and which is cathodic.

Because the two waveforms differ only in the polarity of their phases, a brain region containing both axons and cell bodies can be made to favour one or the other simply by changing the waveform shape. The stimulator does not need to move, and the electrode does not need to change.

## Anode or cathode near the cortex

The choice of polarity also decides what a surface electrode does to a cortical cell. The logic starts from one rule that governs every stimulation problem: **current must leave the membrane where the sodium channels are.** Current leaving the membrane gives an outward flow across the membrane, and that outward flow depolarizes it. The sodium channels that make the action potential possible are concentrated at the axon hillock, so the hillock is where the membrane must be depolarized.

![Anode and cathode at the cortical surface, and the normal firing of a pyramidal cell](figures/p2-pyramidal-hillock.png)

*Figure: a pyramidal cell with an electrode at the cortical surface. Left, an anode above the cell pushes current in at the dendrites; the current flows down and exits at the axon hillock, depolarizing it and starting the action potential there. Centre, a cathode above the cell pulls current out of the dendrites, so current enters at the hillock and hyperpolarizes it, which silences the region. Right, normal firing: synapses on the dendrites let current in, it flows down and exits at the hillock, and the action potential travels down the axon and back into the dendrites.*

**Axons.** Use a cathode. It pulls current out of the membrane directly under the electrode, and the outward current depolarizes it. It also takes the least current, as the previous chapter showed.

**Cortical cells.** Use an anode placed at the surface. The reasoning begins with where the action potential of a pyramidal cell starts. It starts at the axon hillock, which contains a dense population of sodium channels. Normally, synapses on the dendrites admit current into the cell. That current flows down the dendrite and exits the membrane at the hillock, and the outward current there depolarizes the hillock to threshold. The action potential therefore starts at the hillock and travels down the axon, which is the cell's output. It also travels backwards into the dendrites, where it signals to the synapses that the cell has fired. This backward spread is linked to synaptic plasticity.

An anode placed above the cell mimics this process from outside. It pushes current into the dendrites, the current flows down the cell, and it exits at the hillock. The anode is, in a sense, a leaf blower that drives current along the cell toward the hillock. A cathode placed right next to the hillock would also work, because it sucks current out of the hillock directly. This is the vacuum-cleaner arrangement. Which of the two works better depends on where the electrode sits relative to the cell, and both can be used to start the cell firing.

**Silencing a region.** To shut a region down, use a cathode at the surface. It pulls current out of the dendrites. Current then enters the cell at the hillock, which hyperpolarizes it, and the cell is held away from threshold. This is the basis of using a surface cathode to suppress activity.

**Deep brain stimulation.** Deep electrodes, such as those placed in the globus pallidus, are commonly used with stimulators that allow polarity to be reversed. Clinicians try both polarities, because the position of the electrode relative to the cells decides which one works. The same electrode can activate or suppress nearby neurons depending on the polarity and the geometry.

**Very high current.** When the current is very large, the choice of anode or cathode matters less, because the virtual cathodes and virtual anodes produced by the electrode are strong enough to start action potentials on their own. At high current, the polarity is a second-order effect and the geometry of the electrode matters more.

## Summary

- **The elements.** An electrode in the CNS can excite cell bodies, local interneurons, axons of passage and presynaptic terminals. The last of these acts indirectly, through synapses, and can produce excitation or inhibition.
- **The problem.** With square pulses all of these elements have similar thresholds, so amplitude and frequency alone do not separate them.
- **Input impedance.** A cell's response to an injected current is \\(\Delta V = I\\,Z\_{in}\\). The end condition of a finite cable sets the impedance: a sealed end gives a larger response than an infinite cable, and a shorted end gives a smaller one.
- **Geometry.** Larger diameters respond more strongly to extracellular stimulation, because their internodes are longer and their internal resistance is lower. A fibre that bends away from the electrode responds more than a straight one.
- **Synaptic inputs.** Synapses follow the alpha-shaped conductance \\(I\_{syn} = f\_{syn}\\,\bar g\_{syn}(V\_{post} - E\_{syn})\\) with \\(f\_{syn}(t) = (t/t\_p)\\,e^{1 - t/t\_p}\\). High-frequency stimulation sums slow inhibitory potentials and blocks the cell's own dendritic action potentials, but not the stimulator-driven axonal ones.
- **Polarity.** Local cells prefer anodic current, which fires them far from the electrode. Axons prefer cathodic current, which fires them directly under it.
- **Frequency.** An axon has a depolarizing afterpotential, about 5 mV for about 15 ms, that lowers its threshold. A cell body has a hyperpolarizing afterpotential that raises its threshold. At about 100 Hz the axon fires and the cell body does not.
- **Waveform.** A long, low anodic pre-phase followed by a short cathodic phase selects axons. A long, low cathodic pre-phase followed by a short anodic phase selects cell bodies. The pre-phase hyperpolarizes the axon and recovers its sodium channels, so the main phase fires it with less current (33 µA/cm² falls to 29 µA/cm² in the simulation).
- **Cortical surface.** A surface anode starts action potentials at the hillock of a cortical cell by pushing current in at the dendrites, and a cathode beside the hillock does the same by pulling current out there. A surface cathode silences a region by pulling current out of the dendrites. The universal rule is that the membrane where the sodium channels are must lose current outward.

## References

- Handbook of Neuroprosthetics, chapter 5: selective stimulation of neural elements in the CNS, including the element classes, the waveform and frequency effects, and the cortical polarity arguments.

## See Also

- [The Compartment Model and the Activating Function](compartment-model-and-activating-function.md): the activating function and the fibre geometry that this chapter uses to explain selectivity.
- [Electrical Stimulation of Excitable Tissue](excitation.md): the strength–duration curve, accommodation, and the passive cable driven from outside.
- [Hodgkin–Huxley Kinetics and Excitation](hodgkin-huxley.md): the \\(h\\) gates, anode break, and the sodium channels that the waveform exploits.
- [The Cable Equation and Propagation](cable.md): the cable end conditions and the propagation along an axon.
- [Models of the Node of Ranvier](node-models.md): the nodal membrane that starts the action potential in a myelinated axon.
