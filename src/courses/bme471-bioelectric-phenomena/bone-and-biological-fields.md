# Bone, Piezoelectricity and Electrical Healing

Bone remodels itself to the loads it carries, adding material where stress is high and removing it where stress is low. Becker's account of this, set out in *The Body Electric*, is electrical: mechanical stress makes the collagen in bone generate a piezoelectric voltage, the apatite and collagen together rectify that voltage like a diode, and the resulting steady signal tells cells where to build bone and where to remove it. This chapter follows that argument step by step, separates what is physics from what is interpretation, and ends with the clinical question it was used to answer, namely why a small electrical current placed in a fracture can help it heal.

## Bone as a Composite

### Structure

Bone is a composite, and its mechanical behaviour follows from its structure. Its strength in compression is roughly 100 to 200 MPa, comparable to some cast irons.

From outside in, a long bone has the following layers:

- **Periosteum**, a fibrous membrane on the outer surface that carries blood vessels, nerves and the cells that form new bone.
- **Cortical bone**, the dense, hard outer shell. It is built from osteons: cylinders of concentric lamellae wrapped around a central blood vessel. The osteons run roughly along the long axis of the bone, which is the direction of most loading.
- **Cancellous bone**, the spongy interior of the ends of the bone, made of plates and struts called trabeculae.
- **Marrow**, the soft tissue in the central cavity and between trabeculae.

At the finest scale, collagen fibres are studded with crystals of apatite. Apatite is a calcium phosphate mineral, hydroxyapatite in its usual form, and it is what makes bone stiff and hard. Collagen is a protein that is tough and flexible. The combination is a tough composite: the apatite carries compression and the collagen resists tension and absorbs energy before fracture.

### Composition

By dry mass, bone is roughly 60 to 70 percent mineral and 20 to 30 percent organic matter, most of which is collagen. Fresh bone also contains a substantial amount of water. Living cells occupy a small fraction of the volume, which is mostly mineralized matrix. These proportions matter for the electrical argument, because the two main components that Becker identifies, collagen and apatite, are the materials that the argument depends on.

### Healing a break

Without treatment, a fracture heals by a sequence that the electrical methods later try to speed up. Cells in the marrow and the periosteum divide and produce collagen, forming a soft callus that bridges the gap. Apatite crystals then condense from the surrounding fluid and mineralize the callus, and the bone is remodelled over months to restore its original shape and strength.

## Wolff's Law: Bone Follows Stress

Bone is not a fixed structure. It adds and removes mass in response to the stress it carries, and its internal architecture reorganizes to match. This principle is called Wolff's law after the nineteenth-century anatomist who described it.

In the head of the femur, the internal trabeculae align with the direction of maximum stress when the hip carries load. The osteons in the cortical bone orient along the same direction. The pattern is not an accident of growth. It is what remains after the bone has been remodelled under the loads it has actually carried.

A bent bone shows the same principle in its simplest form. Bending compresses one side of the bone and stretches the other. The compressed side gains bone, and the stretched side loses it. In children, a bent bone that is set close to straight can straighten itself within a few months, without surgery, because remodelling continues while the bone is growing. The bone is laid down on the side that is compressed, and resorbed on the side that is stretched, until the load is shared more evenly.

The remodelling itself is carried out by two cell types. Osteoclasts dissolve bone and osteoblasts lay down new matrix. Wolff's law says that the balance between these two activities depends on stress, but it does not say how the cells sense the stress. The electrical account is an answer to that question.

## What Tells the Cells: Piezoelectricity

Piezoelectricity is the property of a material to produce a voltage when it is mechanically stressed. The name comes from the Greek word for pressure. The effect is reversible: an applied voltage also produces a strain. Quartz and some ceramics show it strongly, and it was found in bone in the middle of the twentieth century. In a piezoelectric material, a stress shifts the centres of positive and negative charge within the crystal structure or the molecular chain, which produces a polarization proportional to the stress:

\\[
P = d\\,T\\]

Here \\(T\\) is the stress and \\(d\\) is the piezoelectric coefficient, which depends on the material and the direction. The polarization appears as a bound charge on the surfaces, and that charge produces a voltage across the material. If the stress is held constant, the bound charge does not stay forever. Current leaks through the material itself, and the charge relaxes with a time constant set by the permittivity and conductivity of the material:

\\[
\tau = \frac{\varepsilon}{\sigma}\\]

This relaxation is the reason a piezoelectric signal is a transient. The voltage rises when the stress changes, and then decays back toward zero over a time \\(\tau\\), even if the stress stays the same. What matters to the cell is the change in stress, not the stress itself.

### The symmetric response of a crystal

A piezoelectric crystal responds to a force in a symmetric way. Applying a force gives a positive voltage spike that decays. Removing the force gives a negative spike of equal size that also decays. Loading and unloading are mirror images, so a crystal driven by a cycling force produces an alternating, or biphasic, signal with zero net average.

### Bone under bending

Bone under a bending load is not a simple crystal, and its response is different. When the bone is bent, the tension side goes positive and the compression side goes negative, as the piezoelectric coefficient predicts. Loading produces a strong positive spike. Releasing the load produces only a small negative rebound. The response is partially rectified: one polarity passes through with most of its size, and the other is suppressed.

The reason for the rectification is that the positive spike is carried through a junction that passes current in one direction more easily than the other, which is the subject of the next section. The consequence is important. Becker's argument is that a biphasic signal would be a poor cue. If the negative rebound were as large as the positive spike, the two would cancel over a loading cycle, and the cell would receive no net instruction. Rectification leaves a single-polarity signal, which can be read as a command.

![Wolff's law and the piezoelectric response of bone compared with a piezoelectric crystal](figures/p2-wolff-piezoelectric.png)

*Figure: the left panel shows Wolff's law on a bent bone. The compression side (green) grows and the tension side (red dotted) is lost. The right panel compares a piezoelectric crystal (blue) with bone under the same loading (red). Force is applied at the first dotted line and removed at the second. The crystal's response is symmetric, with a positive spike on loading and an equal negative spike on release. Bone's response is partially rectified: the positive spike on loading is large, and the negative rebound on release is small. The rectified signal is what Becker's argument uses to say which side of the bone should grow.*

## Bone as a Semiconductor: A Biological PN Junction

### Which component is which

A semiconductor junction passes current more easily in one direction than the other, and that is the property of a diode. In a PN junction, the P-type region has an excess of positive charge carriers (holes), and the N-type region has an excess of negative carriers (electrons). Where the two meet, carriers diffuse across and leave behind a thin depletion region with a built-in potential.

Becker's claim is that bone contains both types, and that they are the two components of the matrix. The test was to remove one component at a time and check what was left:

| Treatment | What is left | Semiconductor type | Piezoelectric? |
| --- | --- | --- | --- |
| Chemically remove apatite | Pure collagen (yellowish, rubbery) | N type | Yes |
| Dissolve collagen | Pure apatite (white, brittle) | P type | No |

So collagen is assigned as the N-type component, and it is also the piezoelectric one. Apatite is the P-type component and is not piezoelectric. The two together form a junction, and the junction is where the piezoelectric signal is rectified.

### Depletion region and bias

When the N and P regions are joined, the depletion region forms a barrier of about 0.7 V, which is the potential that must be overcome before current flows across it. The barrier responds to the direction of an applied voltage:

- **Reverse bias** (positive on N, negative on P): carriers are pulled away from the junction, the depletion region widens, and almost no current flows.
- **Forward bias** (negative on N, positive on P): carriers are pushed toward the junction, the barrier collapses, and current flows.

The diode equation describes this behaviour. Current through an ideal junction is

\\[
I = I\_s\left(e^{V/V\_T} - 1\right), \qquad V\_T = \frac{kT}{q}\\]

where \\(I\_s\\) is the reverse saturation current, \\(k\\) is Boltzmann's constant, \\(T\\) is the absolute temperature and \\(q\\) is the electron charge. At body temperature, 37 °C or 310 K, the thermal voltage is \\(V\_T \approx 27\\) mV. In forward bias the current grows exponentially with voltage, and in reverse bias it saturates at \\(-I\_s\\). The asymmetry is large, and it is what makes the junction a rectifier.

### The test

The test is to place electrodes on a section of bone, drive current one way and then the other, and plot current against voltage. In forward bias the curve rises steeply. In reverse bias it stays nearly flat. Bone under this test behaves like a diode, which is the observation that the rectification argument needs.

### Why a semiconductor in bone matters

The point of the junction is not to conduct current. It is to turn a biphasic mechanical signal into a single-polarity one. A piezoelectric element alone gives a symmetric signal. A rectifier alone does nothing useful without an input. Together they give a DC signal whose sign depends on the direction of the stress, and the sign is what the cells are assumed to read.

## Becker's Control Loop

Becker's argument closes the loop with the bone's own response. Written as a chain, it is

\\[
\text{stress} \to \text{collagen deforms} \to \text{piezoelectric signal (biphasic)} \to \text{PN junction} \to \text{rectified DC} \to \text{growth or absorption} \to \text{stress}\\]

The signal is negative on the compression side and positive on the tension side. A negative DC signal stimulates bone growth, and a positive one stimulates absorption. The loop is closed because the bone's own changes alter the stress that generates the signal, and the feedback is negative in the sense that the bone changes until the signal that drove the change is no longer present. The loop is attractive because it accounts for the whole of Wolff's law with one mechanism.

![Fracture potentials and the bone PN junction](figures/p2-bone-pn-junction.png)

*Figure: the right panel shows the bone junction. The collagen (N, blue) and apatite (P, red) regions meet across a depletion layer of about 0.7 V. Under reverse bias the depletion layer widens and no current flows; under forward bias the layer collapses and current flows. Read the figure by asking which polarity lets current cross the layer, because that is the polarity that passes the rectified signal.*

### Supporting observations

Becker reported several observations that he used to support the loop.

- **Collagen alignment.** Collagen fibres in solution, which start out randomly oriented, line up perpendicular to an applied electric field near the negative electrode. In a bent bone, the collagen lines up on the compression side, where the negative signal is. The argument is that the field from the piezoelectric signal orients the matrix that makes up the bone.
- **Light from bone.** When current is applied, bone emits a small amount of infrared light, as a semiconductor junction does. Bone also fluoresces, absorbing ultraviolet light and emitting visible light, which is a property of some semiconductors.
- **Copper.** The spectrum of apatite plus collagen did not match the spectrum of whole bone. The missing component was copper, which Becker proposed binds apatite to collagen. Losing copper causes osteoporosis.
- **Spaceflight.** Astronauts lose bone in orbit. On the Skylab missions, crews lost about 7 percent of their bone in 12 weeks, even though they exercised hard enough to build muscle. Becker linked this to the absence of Earth's magnetic field and to unnatural currents in the bone away from it.

### Critical assessment

These observations are worth knowing, but several of Becker's interpretations have been replaced in modern bone biology, and a reader should check them before relying on them.

The copper result is the clearest case. Copper's best-established role in bone is as a cofactor for lysyl oxidase, the enzyme that cross-links collagen fibres. Copper deficiency weakens bone for that reason, which is a chemical mechanism rather than the one Becker proposed. The loss of bone in orbit is usually attributed to unloading. Without gravitational load, the mechanical stress that drives remodelling in Wolff's law is greatly reduced, and bone is resorbed. Exercise on Skylab did not fully prevent the loss, which is consistent with the load-based explanation.

The piezoelectric loop itself is also not the accepted main mechanism. Modern work places much of the mechanical signalling in osteocytes, the cells embedded in the matrix, which sense the shear caused by fluid flowing through the canalicular network when bone is loaded. Streaming potentials generated by that flow can also be measured in bone. Collagen is piezoelectric and bone is measurably semiconducting, but whether these effects steer remodelling in living, hydrated bone is debated. The control loop is therefore best read as a clear and testable hypothesis that organized the field, rather than as a settled account.

## Fractures and Electrical Healing

### Electrical potentials after a fracture

After a fracture, charge rearranges around the break. The potentials are small but reproducible, and they have two distinct time courses.

- **The periosteum** shows a fast potential of about \\(-6\\) mV, which decays within a short time after the injury. Becker attributed it to the nerves in the periosteum.
- **The bone itself** shows about \\(-1\\) mV, which lasts only a few hours. Becker attributed it to piezoelectric currents produced by the damage.

The sign is the important part for the argument. Both potentials are negative at the fracture. Becker's logic is that the body's own healing signal is negative, which corresponds to the growth polarity in the loop. If the body already produces a negative signal there, a negative electrode inserted into the fracture supplies more of the same signal. The practical rule that follows is to place the negative electrode in the fracture and drive current through it.

![Fracture potentials after injury in the periosteum and in the bone](figures/p2-fracture-potentials.png)

*Figure: the potentials after a fracture, plotted against time in hours. The red curve is the periosteum, with a fast negative peak of about \\(-6\\) mV in the first hour. The blue curve is the bone, with a smaller negative peak of about \\(-1\\) mV that lasts a few hours. Both return to baseline. Read the figure by noting the sign of both curves and their time scales, since the fast periosteal peak and the slow bone signal correspond to different sources.*

### The three methods

Electrical healing has been tried in three forms, which differ in how much current they deliver and how the current is delivered.

| Method | Current | Notes |
| --- | --- | --- |
| Low current (Becker and colleagues) | 100–200 nA/cm of wire | Silver electrodes, which also kill bacteria |
| High current (Brighton and colleagues) | 10–20 µA | Infections occurred when the voltage exceeded about 1 V; this method holds about 75 percent of the market |
| Pulsed electromagnetic field (Bassett and colleagues) | No implanted electrode | Speeds mitosis, which is also how cancer grows |

All three are reported to work about equally well, with roughly 80 percent success. The reported results also include a failure with currents between the low and high ranges, and this is an observation rather than something either mechanism predicts.

### Why the current level matters

Two mechanisms are offered for the two working ends of the range, and each is a reasonable guess rather than a demonstration.

At high current, the most likely effect is electrochemical. Current passing from a metal electrode into tissue drives reactions at the interface, and the electrode and electrolyte have to exchange electrons with the ions and molecules next to them. The thermodynamic voltage for splitting water is about 1.23 V, and electrode overpotentials can bring reactions on at lower voltages. Above that threshold, reactive oxygen species such as hydrogen peroxide and free radicals are produced near the electrode. That is consistent with the observation that infections appeared when the voltage exceeded about 1 V, and with the guess that high current works through irritation. The interface behaviour is developed in the [electrode–electrolyte interface chapter](electrode-interface.md).

At low current, the effect is thought to be biological rather than chemical. A plausible guess is that the current dedifferentiates marrow cells, returning them to a more flexible state, and stimulates the cells of the periosteum. Such a change would be consistent with a low-amplitude signal acting on cell behaviour without the chemical burden of a high-current reaction.

The pulsed electromagnetic field method needs no electrode at all. A time-varying magnetic field induces an electric field in the tissue by Faraday's law,

\\[
\oint \vec E \cdot d\vec l = -\frac{d\Phi\_B}{dt}\\]

and the induced field in tissue is typically small. The method's effect is therefore presumed to act on cells directly rather than through a large current. Its main reported effect is to speed mitosis, and the same process that repairs bone can also be the process that lets a tumour grow, which is why that effect is a concern. The point of the earlier chapter on tissue impedance applies here: at body scale the induced fields are quasi-static, and a magnetic field passes through the body largely unattenuated, so the question is how much field reaches the cells rather than how much is blocked.

### What the three methods share

All three methods deliver an electrical signal to a fracture, and all reach roughly the same success rate. The two current-based methods differ in an important way: the low-current method depends on the cells' response to a small signal, and the high-current method depends on the chemistry at the electrode. Neither is proved to act through the piezoelectric and PN-junction mechanism that Becker proposed. The methods have reported clinical success whatever the mechanism, and the mechanism is still the subject of research.

## Summary

- **Bone is a composite of apatite and collagen.** Apatite carries compression and collagen resists tension, and collagen fibres are coated with mineral crystals.
- **Wolff's law says bone remodels to its load.** Compressed sides grow and stretched sides are resorbed, and osteoclasts and osteoblasts carry out the change.
- **Piezoelectricity gives a stress-dependent polarization,** \\(P = dT\\), that decays with the material's time constant \\(\tau = \varepsilon/\sigma\\). A piezo crystal gives a symmetric biphasic response, while bone under bending gives a partially rectified one.
- **Collagen (N type, piezoelectric) and apatite (P type) form a junction** with a depletion region near 0.7 V. The diode relation \\(I = I\_s(e^{V/V\_T} - 1)\\) with \\(V\_T \approx 27\\) mV at body temperature describes its rectification.
- **Becker's loop** runs stress, collagen deformation, biphasic signal, rectification and DC, and then growth on the negative side and absorption on the positive side, which feeds back on the stress.
- **The loop is a hypothesis.** Copper's role is better explained by lysyl oxidase, spaceflight bone loss by unloading, and mechanical signalling by osteocytes and fluid flow.
- **Fracture potentials are negative,** about \\(-6\\) mV in the periosteum and \\(-1\\) mV in the bone, which is the basis for placing the negative electrode in the fracture.
- **Three healing methods reach about 80 percent success.** Low current, high current and pulsed electromagnetic fields work at similar rates, and the intermediate current range failed in the reported data.

## References

- Becker, R. O. and Selden, G. *The Body Electric: Electromagnetism and the Foundation of Life*, chapter 6 (bone, piezoelectricity and healing).

## See Also

- [Tissue Impedance and Conductivity](tissue-impedance-and-conductivity.md): the quasi-static approximation, the stratum corneum and the body impedance, all of which bear on the electrical environment of a fracture.
- [The Electrode–Electrolyte Interface](electrode-interface.md): the electrochemistry of current passing from a metal electrode into tissue, which is the basis of the high-current method.
- [Safe Stimulation and Waveform Design](safe-stimulation.md): charge limits and electrode reactions that determine how much current an electrode can deliver before it damages tissue.
- [Fields, Volume Conductors, and Sources](fields.md): the quasi-static fields and volume conductor model used for the induced fields of the pulsed electromagnetic method.
