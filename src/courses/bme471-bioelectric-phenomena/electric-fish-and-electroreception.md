# Electric Fish, Electroreception and Magnetoreception

Some animals make electric fields, some sense fields they did not make, and a few sense the Earth's magnetic field. The electric eel is the strongest example of bioelectric design in this part: thousands of cells, each producing only a fraction of a volt, are stacked in series and timed to discharge together. Weakly electric fish use a far smaller version of the same physics, a dipole field around the body whose distortion by nearby objects the skin can read. The chapter ends with animals that sense fields from outside, sharks, rays and some mammals, and with magnetoreception, where the field is weaker and the mechanism is still not settled.

## The Electric Eel

The electric eel (*Electrophorus electricus*) is a freshwater fish of South American rivers. Much of its body is electric organ, a column of specialized cells that runs along the length of the animal. Each cell in that organ is an **electrocyte**, and the whole organ works as one high-voltage battery.

### Electrocytes as batteries

An electrocyte is a modified muscle cell. It has lost most of its contractile machinery and kept the membrane machinery that produces action potentials. It is driven by acetylcholine released from the nerve endings that reach it, just as a muscle fibre is driven at its end plate. What distinguishes it is where its sodium channels are. In a normal muscle fibre they are spread over the whole surface. In the electrocyte they are concentrated on one face only, the **caudal** (back) surface, and the opposite **rostral** (front) face has almost none.

To see why this matters, treat the electrocyte as a slab with a rostral face and a caudal face. Each face is a membrane with the usual resting potential, inside negative with respect to outside, about −90 mV in the trace used here. Now measure the voltage from the outside of the rostral face to the outside of the caudal face. The path crosses the rostral membrane from outside to inside and the caudal membrane from inside to outside. Those two crossings enter with opposite signs, so the voltage across the whole cell is

\\[
\Delta V\_{cell} = V\_{rost} - V\_{caud},\\]

where \\(V\_{rost}\\) and \\(V\_{caud}\\) are the transmembrane potentials of the two faces. At rest both are about −90 mV, so \\(\Delta V\_{cell} = 0\\). The two faces cancel, and an electrocyte at rest carries no net voltage to the outside world.

During discharge only the caudal face fires. Its potential swings from about −90 mV to about +50 mV, so \\(V\_{caud}\\) goes from −90 to +50 mV while \\(V\_{rost}\\) stays at −90 mV. The cancellation is gone:

\\[
\Delta V\_{cell} = -90 - (+50) = -140\ \text{mV}.\\]

The cell has become a battery with a swing of about 0.14 V. The action potential on the caudal face lasts about 4 ms. The chapter uses the round figure of about 0.1 V per cell in the arithmetic that follows. The trace supports something closer to 0.14 V, so the eventual total should be read as an order-of-magnitude result.

### Series stacking and the 600 V

Voltages add along a series chain. If \\(N\\) identical cells each contribute a voltage \\(v\_{cell}\\), a stack of them contributes

\\[
V\_{stack} = N\\, v\_{cell}.\\]

With about 6000 cells at 0.1 V each, the stack gives about 600 V. At the 0.14 V swing of the trace the same stack would give up to about 840 V, which is why the round number is an estimate rather than a precise value. Series wiring is the right choice for a fish that uses its discharge to stun prey and deter predators at a distance. Water is a poor conductor compared with metal, so a discharge must reach a high voltage before much current flows into a target through it. Series stacking is the natural way for a cell-sized battery to reach that voltage. The arithmetic here counts only the series stack, which sets the voltage. The current delivered depends on how the stack is wired to the water, and that detail is not needed for the voltage argument.

### Why all the cells must fire together

Series voltages add only if the cells contribute at the same time. If cell \\(i\\) fires late by \\(\Delta t\_i\\), its voltage pulse is shifted relative to the others. The sum of the pulses is then smaller at its peak and spread over a longer time, so the output is a lower, longer pulse rather than a sharp high-voltage one. Synchrony is therefore a requirement of the design, not a refinement.

The cells do not all lie at the same distance from the nerve that commands them. A cell at distance \\(L\_i\\) from the nerve trunk receives the signal after a conduction time

\\[
t\_i = \frac{L\_i}{v\_i}.\\]

For all cells to fire at once, these arrival times must match, and the simplest arrangement that achieves this is to make the conduction velocity proportional to the distance. The velocity of a myelinated fibre scales with its diameter. The compartment-model result used in the cable chapter gives approximately

\\[
v\_{myel} \approx 4.5\\,d \quad (6\\,d \text{ for } d > 11\ \mu\text{m}),\\]

with \\(d\\) in micrometres and \\(v\\) in metres per second. Within either branch the velocity is proportional to \\(d\\). Setting every arrival time to a common value \\(T\\) gives

\\[
t\_i = \frac{L\_i}{k\\, d\_i} = T \quad\Longrightarrow\quad d\_i = \frac{L\_i}{k\\, T},\\]

where \\(k\\) is the appropriate constant (4.5 or 6). The fibre diameter must be proportional to the distance it serves. A cell three times as far away needs a fibre three times as thick. This is the "large-diameter, fast nerve to the far cells, smaller nerve to the near cells" arrangement the chapter describes, and it is the simplest explanation of how the eel achieves synchrony.

The choice of myelinated fibres matters. Unmyelinated fibres obey a different law, \\(v\_{unmyel} \approx 1.1\sqrt{d}\\), with the same units. Repeating the argument gives \\(\sqrt{d\_i} = L\_i/(1.1\\,T)\\), so

\\[
d\_i \propto L\_i^2.\\]

With unmyelinated fibres a cell at three times the distance would need a fibre nine times as thick. The steep dependence is why large, fast, myelinated trunks are the practical solution for a body that must distribute a command across many distances. The argument assumes that the delay at the nerve-to-cell junction is the same for every cell, which is a reasonable approximation for cells of one type.

![Electrocytes stacked in series and the electrocyte action potential](figures/p2-electric-eel.png)

*Figure: left, three electrocytes in series. Each has sodium channels only on its caudal (green) face. At rest the two faces cancel; during discharge the caudal face fires and each cell becomes a battery. Right, the electrocyte action potential, from about −90 to +50 mV over about 4 ms. Read the left panel as a chain of voltage sources whose contributions add, and the right panel as the time window in which they must add.*

## Weakly Electric Fish and Electrolocation

The eel shows what electricity can do when it is used to deliver energy. Weakly electric fish use it for sensing. Their discharges are far smaller, and the information is in how the discharge is distorted by the surroundings. Two groups are the classic examples. The wave fish, including the gymnotiform knifefish of South America, emit a continuous sinusoidal field at roughly 50 to 1000 Hz. The pulse fish, including the mormyrid elephantfish of Africa, emit brief pulses about 1 ms long with an interval of about 25 ms between them, which is a pulse rate of about 40 per second.

Strongly electric fish, such as the eel, use their discharge to kill prey and to deter predators. Weakly electric fish use the field only to perceive their surroundings, a process called electrolocation.

### The electric organ and the dipole field

The organ is a band of electrogenic cells in the tail. Like the eel's electrocytes, these cells produce a potential difference along the body, with one pole near the head and the other near the tail. The result is a dipole: the body together with its organ behaves as a source of current, returning through the surrounding water. The potential of a dipole of moment \\(p\\) in a medium of conductivity \\(\sigma\\) is the dipole result from the fields chapter,

\\[
\Phi = \frac{p\cos\theta}{4\pi\sigma r^2},\\]

where \\(r\\) is the distance from the dipole's centre and \\(\theta\\) the angle from its axis. The field lines leave the tail end, sweep around the body and return to the head end. The potential falls as \\(1/r^2\\), so the field is strongest close to the body and drops away rapidly with distance.

### Conductors and insulators

The fish does not sense the field in the open water. It senses its own field as it appears on its skin, and the important quantity there is the current density \\(\vec J = \sigma\vec E\\). An object changes the local current density by changing the conductivity it presents to the field.

A **conducting object**, such as another fish, has a higher conductivity than the surrounding water. It is a low-resistance path, so the field lines converge into it. The current density in the water just beside it rises, and the skin nearest to it sees more current. An **insulating object**, such as a rock, has a much lower conductivity. The field lines bend away from it, and the current density on the nearby skin falls. The receptors in the skin, the tuberous organs, respond to the local current, which they read as a voltage drop across the skin. A conductor raises that drop and an insulator lowers it. The fish therefore knows, from the pattern across its body surface, whether a nearby object conducts better or worse than the water.

The image formed on the skin is the **electric image**. A near object makes a sharp and tall pattern on the skin, because its distortion of the field is large where the skin is close to it. A distant object makes a broad and weak bump that is hard to separate from the background.

![Electric fish field distorted by a conducting object and by an insulating object, and the range of electrolocation](figures/p2-electric-fish-field.png)

*Figure: left, the field of a weakly electric fish with a conducting object (red) below the body. Field lines converge into it, so the current density on the nearby skin rises. Middle, the same field with an insulating object (grey). Lines bend away, and the current density falls. Right, how the dipole signal and a 1/r signal fall with distance in fish lengths. The shaded band marks the range of about one to two fish lengths.*

### Range

The dipole field falls off as \\(1/r^2\\) in potential. The effect of an object on the field is a distortion whose size also drops rapidly with distance, so an object sensed by its distortion has to be close. The range of electrolocation is therefore about one to two body lengths. The right-hand panel of the figure compares the dipole signal with a \\(1/r\\) falloff, which is much gentler. The dipole signal has largely died away by about two body lengths, and that is where the sense stops being useful. Electrolocation is short-range by physics, not by the sensitivity of the receptors.

### Sensitivity

The receptors are sensitive to small differences in the conductivity of the water and objects. A conductivity difference of \\(\Delta\sigma = 0.5\\) mS/m, which is 5 µS/cm, is detectable. The unit conversion is easy to get wrong: since \\(1\ \text{S/m} = 0.01\ \text{S/cm}\\), a value of 0.5 mS/m is \\(5\times10^{-6}\\) S/cm.

The receptors also respond to phase. Each receptor fires near the zero crossings of the sinusoidal field, so the timing of its spikes relative to the field encodes the phase of the signal. This is the basis of the phase measurements described in the next section.

### Wave fish and pulse fish

Engineers analyse a system in two ways, and the two kinds of weakly electric fish correspond closely to them. A pulse is close to an impulse. If the fish emits a brief pulse, the echoes and distortions that arrive afterward reveal the **impulse response** of its surroundings. A wave fish emits a sinusoid, which probes the environment at one frequency at a time. Measuring how the amplitude and phase of the returning sinusoid change gives the **transfer function** of the surroundings at that frequency. A wave fish that can shift its frequency can map the transfer function across a band. Both strategies extract the same information about the object, but the pulse gives it in one stroke, and the wave gives it as a function of frequency.

## The Jamming Avoidance Response

Two wave fish with nearby frequencies create a problem for each other. Each fish's receptors receive the sum of its own field and the other fish's field. When the two frequencies are close, the summed signal beats, its amplitude rising and falling at the difference frequency. Beating obscures the signal each fish needs to electrolocate, so the fish move apart.

![Jamming avoidance response and the beat](figures/p2-jamming-avoidance.png)

*Figure: left, two fish at 300 Hz and 304 Hz come close. Each shifts away, so that the pair ends at 292 Hz and 312 Hz, a separation of 20 Hz instead of 4 Hz. Right, the 4 Hz beat between two close frequencies. The envelope shows only how strongly the two signals reinforce each other, not which one is higher.*

The shift from 300 and 304 Hz to 292 and 312 Hz is a concrete example. Fish A moves down by 8 Hz and fish B moves up by 8 Hz, and the separation grows from 4 Hz to 20 Hz. The response is a rule for avoiding a jam, not a rule for measuring which fish is higher.

### Why the beat is not enough

The beat frequency between two sinusoids is \\(\|f\_B - f\_A\|\\). Its absolute value discards the sign, so the beat alone cannot say whether fish B is above fish A or below it. A fish that knows only the beat cannot tell whether to move up or down. This is why the amplitude envelope alone is insufficient.

### Phase resolves the sign

The phase of the other fish's signal relative to the fish's own signal drifts in time. For two sinusoids with frequencies \\(f\_A\\) and \\(f\_B\\), the relative phase advances at the rate \\(2\pi(f\_B - f\_A)\\), with its sign set by which frequency is higher. Measuring the phase therefore recovers the signed difference, and the direction of the drift says whose frequency is higher. The receptors resolve phase differences as small as about 200 ns. At 300 Hz one cycle lasts 3.3 ms, so a 200 ns timing resolution corresponds to a phase resolution of about 0.02 degrees. That is an enormous precision for a biological receiver, and it is why the fish can tell which way to move.

### A side benefit: capacitance

Phase carries more than frequency. A capacitive load shifts the phase of a sinusoid differently from a resistive one, so the phase of the field reflected from an object contains information about its capacitance. Living tissue contains membranes, which are capacitive, while most inert objects are resistive. Phase differences can therefore distinguish a living object from a non-living one. This is a second use of the same measurement that resolves the jamming problem.

## Animals That Sense Fields They Do Not Make

Electric fish make their own fields. Many other animals sense fields produced by their environment or by other animals. The most striking examples are passive electroreceivers, which detect extremely weak fields without generating any.

### Sharks and rays

Sharks and rays are not electrogenic, so they do not produce electric fields. They sense fields of other animals, and their sensitivity is extraordinary. They detect fields below about 10 Hz as small as about 500 nV/m. To put this in context, a potential of 1 V across 2000 km gives a field of 500 nV/m. Put in terms of distance, the shark's threshold is the field produced by a 1 V difference between San Diego and Seattle, about 2000 km apart.

Such a field exists because a living animal is not electrically inert. Ions move in and out of its body, through the gills and across the skin, and the net flow of charge produces a weak dipole-like field in the surrounding water. A buried fish still leaks ions, and that leakage sets up a field in the sand that a shark can detect.

The evidence for this sense is direct. A flatfish covered with agar, a gel that blocks chemical and mechanical cues, is still attacked when it is buried in the sand. Sharks also attack buried electrodes that carry a small current matched to the field of a fish. The field is the cue.

The sensors are the **ampullae of Lorenzini**. Each ampulla is a jelly-filled canal that opens to the skin through a pore, with receptor cells at its base. The jelly conducts well and the canal wall does not, so the receptor cells see the voltage difference between the pore and the base. That difference is the local potential on the skin, and it is the quantity the shark's sensitivity is measured in. The arrangement is a natural voltage sensor, and a sensor this sensitive is an attractive model for biomedical recording electrodes.

The hammerhead's wide head is a physical advantage in this sensing. A voltage difference across a pair of sensors equals the field times their spacing. A wider head provides a longer baseline and therefore a larger voltage difference for the same field, which improves sensitivity to a faint gradient. The hammerhead also sweeps its head back and forth across the sand. A buried fish produces a dipole-like pattern in the sand, and the sweep locates its source.

### Mammals

Several mammals sense electric fields in the same passive way. The platypus has electroreceptors in the skin of its bill, sometimes called an electric nose. The echidna, the spiny anteater, is also electroreceptive. The star-nosed mole has been tested with artificial worms carrying implanted electrodes, which stand in for prey that produces a field. The mole attacked when the current was switched on, and the worm's dipole was set with normal or reversed polarity so that the response could be tied to the sign of the field rather than to the presence of a current at all.

## Magnetoreception

Some animals sense the Earth's magnetic field, which at the surface has a magnitude of roughly 25 to 65 µT. The evidence for magnetoreception comes from several groups.

| Animal | Evidence |
|---|---|
| Bacteria | Magnetotactic bacteria swim along the field, guided by chains of magnetite (iron oxide) crystals |
| Migratory birds | A Helmholtz coil around the cage changes their orientation during migration season |
| Bees and ants | Use the field to find the hive |
| Homing pigeons | A 60 µT electromagnet mounted on the head makes them fly the wrong way |
| Salmon and sea turtles | Navigation over long distances |

The experiments have a clear logic. A Helmholtz coil produces a uniform field that can be rotated or reversed, so an animal's orientation can be changed in a controlled way. A magnet fixed to a pigeon's head produces a field of 60 µT, comparable to the Earth's field and strong enough to override the geomagnetic cue. The birds then fly as if the magnetic north were somewhere else, which shows that they rely on the field for direction.

The physics of a magnetite receptor is straightforward. A single-domain magnetite crystal behaves like a compass needle, experiencing a torque that aligns it with the field. Chains of such crystals, as in the magnetotactic bacteria, make a reliable compass. The question for vertebrates is where the crystals are and how their alignment is converted into a nerve signal. Magnetite has been proposed in the beak and in the inner ear, possibly in the otoliths, and a second hypothesis proposes a chemical mechanism based on light-sensitive proteins. The mechanism is not settled, and the chapter does not assume either one.

## Summary

- The electric eel's electrocytes have sodium channels only on their caudal face. At rest the two faces cancel. During discharge the cell becomes a battery with a swing of about 0.14 V, which the chapter rounds to 0.1 V.
- Series stacking adds voltages: \\(V\_{stack} = N\\, v\_{cell}\\). About 6000 cells give roughly 600 V, and the true value is an order-of-magnitude result.
- Synchrony is required because pulses add only if they coincide. With myelinated fibres, \\(v \approx 4.5\\,d\\) (6 d above 11 µm), so equal arrival times need \\(d\_i \propto L\_i\\). With unmyelinated fibres, \\(v \approx 1.1\sqrt{d}\\), which requires \\(d\_i \propto L\_i^2\\).
- A weakly electric fish makes a dipole field, \\(\Phi = p\cos\theta/(4\pi\sigma r^2)\\). Conductors raise the local current density \\(J = \sigma E\\) on the skin, and insulators lower it. The sense is short-range, about one to two body lengths, because the dipole potential falls as \\(1/r^2\\).
- Wave fish probe the transfer function with a sinusoid; pulse fish measure the impulse response with a pulse.
- The jamming avoidance response uses the sign of the phase drift, not the beat, to decide which way to move. The phase is resolved to about 200 ns.
- Sharks and rays sense fields as small as about 500 nV/m without generating any. The ampullae of Lorenzini are the sensors, and a wide head improves the baseline.
- Magnetoreception operates in fields of tens of microtesla. Magnetite is the leading candidate receptor, and the mechanism is not settled.

## References

- Rattay, ch. 6: the compartment model and the conduction-velocity scaling used for the synchrony argument.

The sections on the eel, electroreception and magnetoreception name no further textbook.

## See Also

- [Fields, Volume Conductors, and Sources](fields.md): the dipole potential and the current density in a volume conductor.
- [The Cable Equation and Propagation](cable.md): conduction velocity in unmyelinated and myelinated fibres.
- [Ions, Diffusion, and Membrane Potentials](ions-membranes.md): the resting potential that sets each electrocyte face.
- [Hodgkin–Huxley Kinetics and Excitation](hodgkin-huxley.md): the sodium channels and action potential that drive the electrocyte's discharge.
- [Electropathology and Electrical Safety](electrical-hazards-and-safety.md): the other side of electrical stimulation, from the body's own fields to hazards from outside sources.
