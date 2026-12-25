# Tissue Impedance and Conductivity

Living tissue carries current in two ways at once. Ions drift through the extracellular saline and the cytoplasm, which behaves as a resistance, while cell membranes and other polarizable structures store charge the way a capacitor does. Combining the two gives a complex conductivity that describes how a tissue responds at each frequency. This chapter builds that conductivity, explains why tissue is still overwhelmingly resistive at physiological frequencies, and then applies the same reasoning to the skin, to whole-body impedance, and to the four-electrode method that measures conductivity without electrode errors.

## Tissue as a Resistor and a Capacitor

### Resistance

Take a block of tissue of cross-sectional area \\(A\\) and length \\(d\\), with resistivity \\(\rho\\) and conductivity \\(\sigma = 1/\rho\\). If current flows along the length, the block is a resistor:

\\[
R = \frac{\rho d}{A} = \frac{d}{\sigma A}, \qquad \rho = \frac{1}{\sigma} = \frac{RA}{d}\\]

Resistance grows with length because the current has further to go, and falls with area because more parallel paths are available. Conductivity is the property of the material; resistance is the property of the particular block. Every resistance formula in this chapter is the material property divided by the geometry.

### Dielectric capacitance

A dielectric has no free charges that can move through it, but its molecules carry bound charges and dipoles that shift and align under an applied field. The bound charges partly cancel the field of the free charges on the electrode plates. For a fixed voltage, the plates therefore have to hold more free charge, and the capacitance rises by the relative permittivity \\(\varepsilon\_r \geq 1\\). Equivalently, the gap between the plates behaves as if it were smaller by a factor \\(\varepsilon\_r\\):

\\[
Q = CV, \qquad C = \frac{\varepsilon\_0\varepsilon\_r A}{d}, \qquad \varepsilon\_0 = 8.85\times10^{-12}\ \text{F/m}, \qquad E = \frac{V}{d}\\]

When the voltage changes with time, the displacement current is \\(I = C\\,dV/dt\\). For a sinusoid it is convenient to use phasors. Writing \\(V = V\_0 e^{j\omega t}\\) gives \\(dV/dt = j\omega V\\), so the current leads the voltage by 90 degrees and the dielectric passes current in proportion to frequency:

\\[
I = j\omega C V = j\omega\varepsilon\_0\varepsilon\_r\frac{A}{d}V\\]

This is the key difference between a capacitor and a resistor. A resistor passes current in phase with the voltage at every frequency. A capacitor passes almost none at DC and more and more as frequency rises.

### Complex conductivity

Real tissue contains both free ions and polarizable dipoles, so the two paths are in parallel. The total current is the sum of the conduction current and the displacement current:

\\[
I = \frac{V}{R} + C\frac{dV}{dt} \\;\Rightarrow\\; I = \frac{VA}{d}\left(\sigma + j\omega\varepsilon\_0\varepsilon\_r\right)\\]

Divide by the area to get current density, and use \\(E = V/d\\):

\\[
\vec{J} = \sigma^\*\vec{E}, \qquad \sigma^\* = \sigma + j\omega\varepsilon\_0\varepsilon\_r\\]

The complex conductivity \\(\sigma^\*\\) packs both paths into one number. Its real part is the conduction current, in phase with the field. Its imaginary part is the displacement current, 90 degrees out of phase. The ratio of the two parts,

\\[
\text{capacitive fraction} = \frac{\omega\varepsilon\_0\varepsilon\_r}{\sigma}\\]

is the fraction of the current that is capacitive, and it is the single number that decides whether capacitance matters in a given tissue at a given frequency. The rest of this section is about estimating that ratio.

## Why Permittivity Falls With Frequency

Relative permittivity is not a constant. A dipole has to rotate to line up with the field, and it has inertia and viscous friction, so it can only follow fields that change slowly. The simplest model of this is a single relaxation with time constant \\(\tau\\), the Debye form:

\\[
\varepsilon(\omega) = \varepsilon\_\infty + \frac{\varepsilon\_s - \varepsilon\_\infty}{1 + j\omega\tau}\\]

At low frequency the dipoles keep up and the permittivity is the static value \\(\varepsilon\_s\\). Well above \\(1/(2\pi\tau)\\) they cannot follow, and the permittivity drops to \\(\varepsilon\_\infty\\), the value set by fast electronic polarization. The drop is spread over a band of frequencies centred on \\(1/(2\pi\tau)\\), and a fall of this kind is called a dispersion.

Biological tissue has several dispersions, each from a different mechanism and each at a different frequency. The figure below shows the three usual ones, labelled alpha, beta and gamma.

![Tissue as a resistor in parallel with a capacitor, the permittivity dispersion, and the capacitive fraction against frequency](figures/p2-tissue-rc-dispersion.png)

*Figure: the left panel is the tissue as a resistor and capacitor in parallel, with the formulas for \\(\sigma^\*\\). The middle panel is the permittivity of tissue falling from about \\(10^6\\) at 10 Hz to about \\(10^3\\) near \\(10^{11}\\) Hz, with the alpha, beta and gamma dispersions marked. The right panel is the ratio \\(\omega\varepsilon\_0\varepsilon\_r/\sigma\\) in percent: a curve above the dashed line means the capacitive part is larger than the resistive part. Read the right panel by finding the operating frequency on the horizontal axis and asking which curve lies above the line there.*

- **Alpha (below about 1 kHz):** ionic polarization. Counterion clouds around charged cell surfaces and macromolecules shift over distances much larger than a molecule. The effect is very large, which is why the static permittivity of tissue reaches values near \\(10^6\\), far above any synthetic dielectric.
- **Beta (roughly \\(10^5\\) to \\(10^7\\) Hz):** interfacial polarization of the cell membranes. Membranes block the flow of ions, so charge piles up on both faces of every membrane, and the cell and its surroundings behave like a stack of tiny capacitors separated by resistive electrolyte.- **Gamma (roughly \\(10^9\\) to \\(10^{10}\\) Hz):** rotation of water molecules. Water is the largest component of tissue, and its dipoles relax at these frequencies.

Notice what the dispersions do to the capacitive fraction. The conductivity of tissue is roughly constant over the same range, so the capacitive fraction \\(\omega\varepsilon\_0\varepsilon\_r/\sigma\\) is set by the product \\(\omega\varepsilon\_r\\). Where the permittivity is flat, between dispersions, that product rises in direct proportion to frequency. It can fall only across a dispersion, where the permittivity drops faster than the frequency rises.

## Why Tissue Is Still Mostly Resistive

Now put numbers in. Take \\(\sigma = 0.1\\) S/m (which is 10 \\(\Omega\cdot\\)m, or 1 k\\(\Omega\cdot\\)cm), \\(\varepsilon\_r = 10^6\\) as a low-frequency value, and \\(f = 100\\) Hz:

\\[
\sigma^\* = 0.1 + j\\,(2\pi\cdot 100)(8.85\times10^{-12})(10^6) = 0.1 + j\\,(5.6\times10^{-3})\\]

The capacitive part is \\(5.6\times10^{-3}\\) S/m against a resistive part of \\(0.1\\) S/m. The ratio is about 5.6 percent. Even with the enormous low-frequency permittivity, the tissue conducts through its ions and is about 95 percent ohmic at 100 Hz.

The crossover frequency is the point where the two parts are equal, \\(\omega\varepsilon\_0\varepsilon\_r = \sigma\\):

\\[
f\_c = \frac{\sigma}{2\pi\varepsilon\_0\varepsilon\_r}\\]

With \\(\varepsilon\_r = 10^6\\) this gives \\(f\_c \approx 1.8\\) kHz, so the capacitive part overtakes the resistive part only above that. With a permittivity of about 200, the value tissue has near 10 MHz, the crossover is near 9 MHz. Below these frequencies a bulk block of tissue behaves as a resistor for practical purposes.

Tissue is also **anisotropic**, meaning its conductivity depends on direction. Skeletal muscle conducts far better along its fibres than across them, and nerve shows a similar contrast. Anisotropy is treated in the four-electrode section below, where the measured values are given.

### Where capacitance actually matters

Because bulk tissue is so resistive, capacitance matters only where charge is stored in a particularly effective way. There are three such places.

1. **The electrode–electrolyte interface.** Current has to cross from electronic conduction in the metal into ionic conduction in the tissue, and that crossing happens in a thin double layer of charge. The interface capacitance is large, often much larger than the tissue's own, so it dominates the impedance of a recording or stimulating electrode. The [electrode–electrolyte interface chapter](electrode-interface.md) develops this in detail.
2. **A single cell membrane.** A membrane is about 5 nm thick. With an ordinary relative permittivity of 5 to 10, the capacitance per unit area is \\(\varepsilon\_0\varepsilon\_r/d \approx 1\\) µF/cm². The capacitance is large because the dielectric is so thin, not because its permittivity is extreme. This is the capacitance that patch clamp and the Hodgkin–Huxley model describe, and it is why the membrane's time constant is set by \\(C\_m\\) and the membrane resistance together.
3. **The skin.** The outer layer of the skin is a stack of dead cell membranes, and its capacitance is large for the same reason as the membrane. The next sections treat it in detail.

There is no inductance in the body in this picture, which simplifies things considerably. An inductance requires a changing magnetic flux linked to a circuit, and at body scale the magnetic fields associated with the currents are negligible, as the next section shows.

## Skin Depth and Magnetic Fields

### Skin depth

A conductor exposed to an electromagnetic wave does not carry the field uniformly. The time-varying field induces eddy currents, and their magnetic field opposes the field that produced them. The net effect is that the field and current decay exponentially as the wave enters, and the skin depth \\(\delta\\) is the distance over which they fall to \\(e^{-1}\\).

The derivation starts with Maxwell's equations inside a conductor with no free charge. Taking the curl of Faraday's law and using Ampère's law gives a wave equation for \\(\vec E\\):

\\[
\nabla^2\vec E = \mu\sigma\frac{\partial\vec E}{\partial t} + \mu\varepsilon\frac{\partial^2\vec E}{\partial t^2}\\]

When the conduction term dominates the displacement term, that is when \\(\sigma \gg \omega\varepsilon\\), the second derivative in time can be dropped. What is left is a diffusion equation. For a sinusoidal field at frequency \\(f\\) the solution decays as \\(e^{-z/\delta}\\), with the attenuation constant set by the real part of the propagation constant \\(\gamma = \alpha + j\beta\\). The skin depth is \\(\delta = 1/\alpha\\), and for a good conductor it reduces to the familiar expression:

\\[
\delta = \sqrt{\frac{2}{\omega\mu\sigma}} = \frac{1}{\sqrt{\pi f\mu\sigma}}\\]

Keeping the displacement term gives the general result, which is the form Oliver Heaviside wrote down:

\\[
\delta = \frac{1}{2\pi f\sqrt{\dfrac{\mu\varepsilon}{2}\left(\sqrt{1 + \left(\dfrac{\sigma}{2\pi f\varepsilon}\right)^2} - 1\right)}}\\]

The simplified form is valid only when \\(\sigma\\) is much larger than \\(2\pi f\varepsilon\\). Biological tissue has \\(\mu\_r = 1\\), so \\(\mu = \mu\_0\\) throughout.

Check the simplified form against the full one at a frequency where it is doubtful. Take \\(\sigma = 0.1\\) S/m, \\(\varepsilon\_r = 200\\), and \\(f = 10\\) MHz. Here \\(2\pi f\varepsilon = 2\pi\cdot 10^7 \cdot 200 \cdot 8.85\times10^{-12} \approx 0.11\\) S/m, which is larger than \\(\sigma\\). The condition fails, and the full formula gives \\(\delta \approx 0.8\\) m, while the simplified one gives \\(\delta \approx 0.50\\) m. The full formula is the one to use at this frequency, and the answer is that the skin depth is about 0.8 m, comparable to the size of the body.

The skin depth therefore falls as \\(1/\sqrt{f}\\) while conduction dominates, and levels off above a few megahertz, where the displacement current takes over and the attenuation stops growing. To judge whether it matters, compare it with the size of the body rather than with any fixed frequency.

### Why skin depth does not matter below about 10 MHz

A skin depth matters only when it is comparable to or smaller than the object. At 1 kHz the skin depth in this tissue is about 50 m, far larger than the body. At 100 kHz it is still several metres. Only near 10 MHz does it approach the body's size, which is why the threshold sits there. Below that, the magnetic field passes straight through the body, and the field inside is the same as the field outside. The quasi-static approximation, in which the electric field is found from charge and voltage alone, is then accurate, and the tissue can be treated as a pure volume conductor.

## Skin Impedance: The Stratum Corneum

The outermost layer of the skin is the main barrier to current in the body. It has the highest resistance and the largest capacitance of any layer the current meets, and it controls the impedance of every surface electrode.

### Layers of the skin

- **Epidermis**, 10 to 100 µm thick and about ten times thicker on the palms. The **stratum corneum** is the outermost sublayer, made of dead, keratinized cells. Beneath it are living layers of non-dividing and dividing cells.
- **Dermis**, which contains nerve endings, blood capillaries, sweat glands and hair follicles.
- **Subcutaneous tissue**, which is mostly fat.

![Skin layers, the equivalent circuit, the constant-voltage pulse response and the total body impedance](figures/p2-skin-layers-circuit.png)

*Figure: the left two panels show the layers of the skin and the equivalent circuit used for them. The corneum is a resistor \\(R\_p\\) in parallel with a capacitor \\(C\_p\\), and the deeper tissue is a resistor \\(R\_s\\) in series with it. Read the circuit from the surface down: the corneum sits on top, and everything beneath it is a single resistance. The pulse and body-impedance panels on the next figure show what this circuit does.*

### What dominates the impedance

The stratum corneum is the largest part of the skin's impedance, and it is sensitive to its condition.

- **Dry skin** is a poor conductor, because the corneum is a dry, keratinized barrier with few ions to carry current.
- **Wet or sweaty skin** conducts much better, because water and salts enter the corneum and provide paths for ions.
- **Tape stripping** removes the outer layers of the corneum. Repeatedly pressing and pulling cellophane tape lifts off dead cells, and the resistivity drops by a factor of about 300, from 3 MΩ·cm² to 10 kΩ·cm². A high-voltage spark does the same by breaking through the barrier.

The practical lesson is that skin preparation is a way of changing the circuit. Abrading or scrubbing the corneum, with a gritty pad or tape, removes the high-impedance part and leaves only the deeper tissue.

### Equivalent circuit

The corneum is modelled as \\(R\_p\\) in parallel with \\(C\_p\\), and that combination is in series with \\(R\_s\\), the resistance of the deeper tissue. Both \\(R\_p\\) and \\(C\_p\\) live in the corneum, while \\(R\_s\\) is the live tissue below it, which is about 95 percent ohmic.

### Pulse response

The pulse response of this circuit is the cleanest way to see how the two parts behave. Apply a constant-voltage step \\(V\\) at \\(t = 0\\) to the series combination of \\(R\_s\\) and the parallel pair \\(R\_p \parallel C\_p\\). Let \\(v\_p(t)\\) be the voltage across the parallel pair. The current through \\(R\_s\\) is \\(i = (V - v\_p)/R\_s\\), and the same current splits into the resistor and the capacitor of the parallel pair, so

\\[
i = \frac{v\_p}{R\_p} + C\_p\frac{dv\_p}{dt}\\]

Substituting for \\(i\\) and collecting terms gives a first-order equation for \\(v\_p\\):

\\[
C\_p\frac{dv\_p}{dt} + v\_p\left(\frac{1}{R\_p} + \frac{1}{R\_s}\right) = \frac{V}{R\_s}\\]

Its solution starts at zero and relaxes to a steady value \\(v\_\infty = V R\_p/(R\_p + R\_s)\\) with time constant \\(\tau = C\_p R\_p R\_s/(R\_p + R\_s)\\). Substituting back into the current, \\(i = (V - v\_p)/R\_s\\), gives

\\[
i(t) = \frac{V}{R\_p + R\_s} + \frac{V R\_p}{R\_s(R\_p + R\_s)}\\,e^{-t/\tau}\\]

Check the two limits. At \\(t = 0^+\\) the exponential is 1, so the current is \\(V/R\_s\\). This is the spike: the capacitor is still uncharged and shorts out \\(R\_p\\), so the current is limited only by \\(R\_s\\). At \\(t \to \infty\\) the exponential vanishes and the current settles to \\(V/(R\_p + R\_s)\\): the capacitor is charged, blocks the DC current, and the current has to pass through both resistances in series. Between the two lies an exponential decay with time constant \\(\tau\\).

When the voltage is switched off, the capacitor is charged to \\(v\_\infty\\) and discharges through \\(R\_s\\). The current reverses and starts at \\(-V R\_p/(R\_s(R\_p + R\_s))\\). Because \\(R\_p\\) is large compared with \\(R\_s\\), this reverse spike is almost as large as the forward spike of \\(V/R\_s\\), and it is limited by \\(R\_s\\). With the corneum removed, \\(C\_p\\) and \\(R\_p\\) are gone, the current is a clean square pulse of amplitude \\(V/R\_s\\), and nothing decays.

![Constant-voltage pulse response through the skin and the total body impedance against frequency](figures/p2-pulse-and-body-impedance.png)

*Figure: the left panel is the current response to a constant-voltage pulse. The intact skin (solid red) shows a spike to \\(V/R\_s\\) that decays to a plateau at \\(V/(R\_p + R\_s)\\), then a reverse spike at the end. The dashed blue line is the corneum-stripped case, a flat square pulse of \\(V/R\_s\\). Read the peak as a measure of the deep tissue and the plateau as a measure of the corneum added on top of it. The right panel is the total hand-to-hand impedance of the body, falling from about 3.5 kΩ at low frequency to under 1 kΩ near 2 kHz, as explained in the section on total body impedance.*

### Typical values

The low-frequency impedance of the skin is dominated by \\(R\_p + R\_s\\), and the usual values are given as specific resistances, in \\(\Omega\cdot\text{cm}^2\\), so they do not depend on the electrode size.

| Site (dry) | Specific resistance |
| --- | --- |
| Arm | 100–1000 kΩ·cm² |
| Fingertip | 120–130 kΩ·cm² |
| Palm | 60–80 kΩ·cm² |

For a 1 cm² electrode on dry arm skin, the series resistance is therefore somewhere between 100 kΩ and 1 MΩ. Reducing it with gel, abrasion or water is what makes a surface electrode usable.

### Why the corneum's capacitance is so large

The capacitance of the corneum is \\(C\_p \approx 0.02\\) to \\(0.06\\) µF/cm². That is far more than a 10 µm layer of ordinary dielectric would give. Take a 10 µm layer with \\(\varepsilon\_r = 2.5\\). Its capacitance per unit area is

\\[
\frac{\varepsilon\_0\varepsilon\_r}{d} = \frac{8.85\times10^{-12}\cdot 2.5}{10^{-5}}\ \text{F/m}^2 \approx 2\times10^{-4}\ \mu\text{F/cm}^2\\]

which is about two orders of magnitude too small. The explanation is that the corneum is not one thin dielectric. It is a stack of cell membranes, each about 1 µF/cm², arranged in series with the current passing through each one. Capacitances in series combine like resistances in parallel, so the total is the single-membrane value divided by the number of membranes:

\\[
C\_p \approx \frac{1\ \mu\text{F/cm}^2}{N}\\]

With \\(N = 200\\) (about 100 cells each with two membranes) this gives \\(C\_p \approx 0.005\\) µF/cm². The value often quoted, 0.025 µF/cm², corresponds to \\(N = 40\\). The exact count is uncertain, but the conclusion does not depend on it: the large capacitance comes from many membranes in series, not from the bulk permittivity of the dead tissue.

## Total Body Impedance

The impedance between two hands, or between a hand and a foot, is the sum of the impedances of the body segments in series, and each segment contributes according to its resistance.

### Where the impedance is

A segment's resistance is \\(R = \rho L/A\\). Limbs are long and narrow, so their cross-sectional area is small and their resistance is large. The trunk is short and broad, with a large cross section and a correspondingly small resistance. The narrow segments of the limbs, the hands, wrists, forearms, lower legs and feet, therefore carry most of the hand-to-foot impedance, and the trunk contributes only a few percent. This is why the current from a hand-to-hand contact crosses the chest, but most of the voltage drop occurs in the arms.

### Frequency dependence

The hand-to-hand impedance, measured with large dry electrodes, is about 3.5 kΩ at low frequency. It falls steadily with frequency, to under 1 kΩ by about 2 kHz. The mechanism is the shunting of \\(R\_p\\) by \\(C\_p\\). At low frequency the capacitor is almost open, so the current has to pass through the corneum's resistance \\(R\_p\\). At high frequency the capacitor's reactance is small, so the current bypasses \\(R\_p\\) and the impedance drops to the deep-tissue value.

A rough number shows the transition. The reactance of \\(C\_p = 0.025\\) µF/cm² over 1 cm² is

\\[
X\_C = \frac{1}{2\pi f C\_p} \approx 64\ \text{k}\Omega \quad (f = 100\ \text{Hz}), \qquad X\_C \approx 3.2\ \text{k}\Omega \quad (f = 2\ \text{kHz})\\]

At 100 Hz the capacitive path is comparable with the resistive path through \\(R\_p\\), and at 2 kHz it is far smaller, so \\(C\_p\\) has effectively shorted \\(R\_p\\) out. What is left is the deep tissue, and the body impedance settles to a value set by the limbs and by \\(R\_s\\).

## Measuring Conductivity: The Four-Electrode Method

Measuring the conductivity of a tissue sounds simple: pass a known current through it and measure the voltage. In practice the electrodes get in the way. Each electrode adds an impedance at the interface, and that impedance is large and uncertain. A two-electrode measurement sees the sum of the interface impedances and the tissue, with no way to separate them. The four-electrode method solves this by keeping current out of the voltage-sensing electrodes.

### Why four electrodes

Place four electrodes in a line, spaced \\(a\\) apart, and label them \\(e\\), \\(g\\), \\(h\\) and \\(f\\). Current \\(+I\\) enters at the outer electrode \\(e\\) and leaves at the other outer electrode \\(f\\). The voltage \\(V\_{gh}\\) between the inner pair \\(g\\) and \\(h\\) is measured with an amplifier whose input impedance \\(Z\_{in}\\) is very large.

The amplifier draws almost no current, so the interface impedances at \\(g\\) and \\(h\\) carry almost no current and drop almost no voltage. The reading is then the voltage in the tissue at those two points, reduced only by the ratio \\(Z\_{in}/(Z\_{in} + Z\_{\text{interface}})\\), which is essentially one when \\(Z\_{in} \gg Z\_{\text{interface}}\\). The current-carrying electrodes have large interface impedances, but they do not affect the voltage reading, because they are not part of the sensing path.

The interface impedances at the current electrodes change the voltage the source has to supply, but a controlled current is the same whatever those impedances are. The current spreading through the tissue therefore sets the same potential field, and the sensing electrodes read that field unchanged.

### Thick tissue: hemispherical spreading

If the tissue is thick compared with the electrode spacing, with thickness much larger than \\(3a\\), the current from an outer electrode spreads out radially in a hemisphere. Near a point source of current \\(I\\) in a medium of conductivity \\(\sigma\\), the current density at distance \\(r\\) is \\(J = I/(2\pi r^2)\\), since the hemisphere has area \\(2\pi r^2\\). The electric field is \\(E = J/\sigma\\), and the potential of a point source is

\\[
\phi(r) = \frac{I}{2\pi\sigma r}\\]

Use this potential directly instead of integrating the field. The current from \\(e\\) is \\(+I\\) and the current at \\(f\\) is \\(-I\\), so with superposition the potentials at \\(g\\) (distance \\(a\\) from \\(e\\) and \\(2a\\) from \\(f\\)) and at \\(h\\) (distance \\(2a\\) from \\(e\\) and \\(a\\) from \\(f\\)) add up as follows:

\\[
\phi\_g = \frac{I}{2\pi\sigma a} - \frac{I}{4\pi\sigma a}, \qquad \phi\_h = \frac{I}{4\pi\sigma a} - \frac{I}{2\pi\sigma a}\\]

The difference is

\\[
V\_{gh} = \phi\_g - \phi\_h = \frac{I}{2\pi\sigma a}\\]

Solving for the conductivity gives the working formula for thick tissue:

\\[
\sigma = \frac{I}{2\pi a\\,V\_{gh}}\\]

As a worked number, take \\(\sigma = 0.1\\) S/m, \\(a = 1\\) cm and \\(I = 100\\) µA. Then \\(V\_{gh} = I/(2\pi\sigma a) = 10^{-4}/(2\pi\cdot 0.1\cdot 0.01) \approx 16\\) mV. A reading of 16 mV therefore confirms a conductivity of 0.1 S/m for that geometry, and the measurement does not depend on the interface impedances of the current electrodes.

### Thin sheet or membrane: ring spreading

A thin sheet of thickness \\(t\\), with \\(3a \gg t\\), constrains the current to spread in rings rather than hemispheres. A ring of radius \\(r\\) has cross-section \\(2\pi r t\\), so \\(J = I/(2\pi r t)\\) and the potential of a point source in the sheet is logarithmic:

\\[
\phi(r) = \frac{I}{2\pi\sigma t}\ln\frac{1}{r} + \text{const}\\]

The same superposition as before gives the voltage between \\(g\\) and \\(h\\). The source at \\(e\\) contributes \\(\ln 2\\) times \\(I/(2\pi\sigma t)\\), and the sink at \\(f\\) contributes the same amount with the same sign, so the total is

\\[
V\_{gh} = \frac{I\ln 2}{\pi\sigma t}\\]

This form is the one for membranes and thin layers. The voltage scales inversely with the thickness \\(t\\), so halving the thickness doubles the reading for a fixed current. A thin sheet is therefore measured through its sheet conductance \\(\sigma t\\), which is the quantity that governs the current through it.

### Anisotropic media

Muscle and nerve are not isotropic, so the conductivity cannot be described by a single number. Skeletal muscle conducts much better along its fibres than across them. In general, \\(\sigma\\) is a symmetric \\(3\times3\\) tensor, which is a matrix that relates \\(\vec J\\) to \\(\vec E\\). Its off-diagonal terms describe how current in one direction can drive current in another. For fibrous tissue there is a simpler description: choose axes along the principal directions of the tensor, so the off-diagonal terms vanish and the current in each direction depends only on the field in that direction. The analogy is principal moments of inertia: rotate the axes until the cross terms disappear, and three numbers are left.

In a muscle the natural choice is to align one axis with the fibres, \\(z\\), and let \\(x\\) and \\(y\\) run across them. The fibres are roughly equivalent in the two transverse directions, so \\(\sigma\_x = \sigma\_y\\), and the current along the fibres uses a different conductivity \\(\sigma\_z\\). The same logic applies in general, with three different values on the three axes.

Along these principal axes the current density is

\\[
J\_x = \sigma\_x\frac{\partial\Phi}{\partial x}, \qquad J\_y = \sigma\_y\frac{\partial\Phi}{\partial y}, \qquad J\_z = \sigma\_z\frac{\partial\Phi}{\partial z}\\]

With no sources, \\(\nabla\cdot\vec J = 0\\), which gives

\\[
\sigma\_x\frac{\partial^2\Phi}{\partial x^2} + \sigma\_y\frac{\partial^2\Phi}{\partial y^2} + \sigma\_z\frac{\partial^2\Phi}{\partial z^2} = 0\\]

This is not Laplace's equation unless the three conductivities are equal. The trick is to stretch the coordinates. Define new coordinates with scale factors chosen so that each conductivity is absorbed into the metric:

\\[
x' = \frac{(\sigma\_y\sigma\_z)^{1/2}}{\sigma}x, \qquad y' = \frac{(\sigma\_x\sigma\_z)^{1/2}}{\sigma}y, \qquad z' = \frac{(\sigma\_x\sigma\_y)^{1/2}}{\sigma}z\\]

Here \\(\sigma\\) is any convenient constant. Since \\(\partial/\partial x = (\partial x'/\partial x)\\,\partial/\partial x'\\), we have \\(\partial^2\Phi/\partial x^2 = [(\sigma\_y\sigma\_z)/\sigma^2]\\,\partial^2\Phi/\partial x'^2\\), and similarly for \\(y\\) and \\(z\\). Multiplying out, each term picks up the same factor \\(\sigma\_x\sigma\_y\sigma\_z/\sigma^2\\), so the equation becomes

\\[
\frac{\sigma\_x\sigma\_y\sigma\_z}{\sigma^2}\left(\frac{\partial^2\Phi}{\partial x'^2} + \frac{\partial^2\Phi}{\partial y'^2} + \frac{\partial^2\Phi}{\partial z'^2}\right) = 0\\]

This is Laplace's equation in the stretched coordinates, which describe a medium with the single conductivity \\(\sigma\\) in every direction. The anisotropic medium has been mapped onto an isotropic one, and everything known about isotropic media applies in the stretched space. The equipotential surfaces that were stretched along the high-conductivity direction become circles, which is the picture to keep in mind: an ellipse in the tissue maps to a circle in the stretched space.

To use the transform for the four-electrode method, place the electrodes along \\(x\\). The spacing \\(a\\) becomes \\(a' = a(\sigma\_y\sigma\_z)^{1/2}/\sigma\\) in the transformed space. The isotropic formula then gives

\\[
V\_{gh} = \frac{I}{2\pi\sigma a'} = \frac{I}{2\pi a(\sigma\_y\sigma\_z)^{1/2}}\\]

Rearranged, this is a measurement of the geometric mean of the two conductivities perpendicular to the electrode line:

\\[
(\sigma\_y\sigma\_z)^{1/2} = \frac{I}{2\pi a\\,(V\_{gh})\_x}\\]

Repeating the measurement with the electrodes along \\(y\\) and then \\(z\\) gives the other two geometric means, \\((\sigma\_x\sigma\_z)^{1/2}\\) and \\((\sigma\_x\sigma\_y)^{1/2}\\). These three products determine the three conductivities. For example, \\(\sigma\_x^2 = (\sigma\_x\sigma\_y)(\sigma\_x\sigma\_z)/(\sigma\_y\sigma\_z)\\), so \\(\sigma\_x\\) follows directly. The full transform need not be memorized. What matters is the idea: each axis of a fibrous tissue has its own conductivity, and the four-electrode method, applied along each axis, measures them.

![Four-electrode method in thick tissue, with the hemispherical current spread and the electrode layout](figures/p2-four-electrode-geometry.png)

*Figure: four electrodes in a line, spaced \\(a\\) apart. Current \\(+I\\) enters at \\(e\\) and \\(-I\\) leaves at \\(f\\), and the voltage is measured between \\(g\\) and \\(h\\) with a high-impedance amplifier. The red and blue arcs are equipotentials around the current electrodes, and the shaded block is the thick tissue. Read the picture as two hemispheres, one spreading from each current electrode. The voltage at \\(g\\) and \\(h\\) is the sum of the two hemispheres' contributions, and that sum is what fixes \\(\sigma\\).*

### Measured values

Representative conductivities for two muscles, both across and along the fibres, are given in the table below. The original values are in mmho/cm, and \\(1\\) mmho/cm equals \\(0.1\\) S/m.

| Tissue | Across fibres (\\(\sigma\_x = \sigma\_y\\)) | Along fibres (\\(\sigma\_z\\)) |
| --- | --- | --- |
| Skeletal muscle | 0.5 mmho/cm (0.05 S/m) | 6.7 mmho/cm (0.67 S/m) |
| Cardiac muscle | 1.7 mmho/cm (0.17 S/m) | 5 mmho/cm (0.5 S/m) |

Along the fibres, skeletal muscle conducts about 13 times better than across them, and cardiac muscle about 3 times better. A rounder ratio of about 10 is often quoted for muscle and nerve, and the measured ratio for skeletal muscle is the one to use when a number is needed. The point of the table is the direction of the effect: current follows the fibres because the fibres are continuous conductors, while across them current must cross membranes or narrow gaps between cells.

Brain tissue is more complicated, because its fibres run in every direction. Each voxel of brain has its own conductivity tensor, with three values in its principal directions. These tensors can be estimated from diffusion-tensor MRI, which measures how water diffuses along each direction in every voxel. The diffusion tensor is not the conductivity tensor, but it has the same orientation and the same overall shape, so it is used as a guide.

## Summary

- **Tissue is a resistor in parallel with a capacitor.** The complex conductivity is \\(\sigma^\* = \sigma + j\omega\varepsilon\_0\varepsilon\_r\\), and \\(\vec J = \sigma^\*\vec E\\).
- **Permittivity falls with frequency** because dipoles have inertia and cannot follow fast fields. The alpha, beta and gamma dispersions come from counterion polarization, membrane charging and water rotation.
- **Tissue is still mostly resistive.** With \\(\varepsilon\_r = 10^6\\) and \\(\sigma = 0.1\\) S/m, the capacitive part at 100 Hz is about 5.6 percent. Capacitance matters at the electrode interface, across a single membrane, and in the skin.
- **Skin depth matters only above about 10 MHz.** The general formula is \\(\delta = 1/\alpha\\), and \\(\delta = 1/\sqrt{\pi f\mu\sigma}\\) applies only when \\(\sigma \gg 2\pi f\varepsilon\\).
- **The stratum corneum dominates skin impedance.** Its circuit is \\(R\_p \parallel C\_p\\) in series with \\(R\_s\\). A constant-voltage pulse gives a spike of \\(V/R\_s\\) that decays to \\(V/(R\_p + R\_s)\\), and stripping the corneum leaves a flat \\(V/R\_s\\) pulse.
- **Large corneum capacitance comes from stacked membranes.** Capacitances in series combine as \\(C\_p \approx 1\\) µF/cm² divided by the number of membranes.
- **Body impedance falls with frequency** because \\(C\_p\\) shunts \\(R\_p\\) at high frequency, and it is concentrated in the narrow limbs.
- **The four-electrode method keeps current out of the sensing electrodes.** For thick tissue \\(\sigma = I/(2\pi a V\_{gh})\\); for a thin sheet \\(V\_{gh} = I\ln 2/(\pi\sigma t)\\).
- **Anisotropic tissue is handled by rescaling the axes.** The transform \\(x' = (\sigma\_y\sigma\_z)^{1/2}x/\sigma\\) makes the medium isotropic, and measuring along each axis gives \\((\sigma\_y\sigma\_z)^{1/2} = I/(2\pi a (V\_{gh})\_x)\\).

## References

- Reilly, J. P. *Applied Bioelectricity: From Electrical Stimulation to Electropathology*, chapter 2 (tissue impedance).
- Plonsey, R. and Barr, R. C. *Bioelectricity: A Quantitative Approach*, chapter 7 (conductivity and the four-electrode method).

## See Also

- [Fields, Volume Conductors, and Sources](fields.md): the quasi-static approximation, Laplace's equation and the volume conductor that the four-electrode geometry relies on.
- [The Parallel Conductance Model and the Voltage Clamp](membrane-circuit.md): the membrane as a resistor and capacitor in parallel, the same structure used for each stratum of tissue.
- [The Electrode–Electrolyte Interface](electrode-interface.md): the double layer and interface impedance that the four-electrode method avoids.
- [Biopotential Amplifiers](amplifiers.md): the high input impedance that makes the sensing electrodes draw almost no current.
- [The Cable Equation and Propagation](cable.md): how the anisotropic conductivities of a fibre enter the cable model.
- [Bone, Piezoelectricity and Electrical Healing](bone-and-biological-fields.md): the next chapter, on bone and biological fields, which uses the same electrical reasoning.
