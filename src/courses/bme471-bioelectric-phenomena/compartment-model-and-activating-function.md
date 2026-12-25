# The Compartment Model and the Activating Function

Two ideas from the cable equation carry most of the weight in extracellular stimulation. The first is that a continuous fibre can be replaced by a chain of short compartments, each with its own membrane, so that the fibre becomes a finite list of coupled ordinary differential equations that a computer can solve. The second is that an electrode outside the fibre does not drive the membrane through the voltage it creates but through the curvature of that voltage along the fibre, the second spatial derivative called the **activating function**. Both ideas follow from the same core-conductor physics as [The Cable Equation and Propagation](cable.md), and the compartment model is the form in which stimulation problems are actually simulated.

## The compartment model of an axon

### From the cable to a chain of compartments

The compartment model is the cable equation made discrete. Cut the fibre into pieces of length \\(\Delta x\\). Each piece, or compartment, carries one membrane element: a capacitance in parallel with the ionic currents that cross the membrane. Neighbouring compartments are joined by the axial resistance \\(R\_i\\) of the cytoplasm between their centres. Kirchhoff's current law applied at each node then gives one ordinary differential equation per compartment. The result is exactly what one would write into a program. No spatial derivatives remain, only a finite list of coupled equations.

![Compartment geometry for unmyelinated and myelinated fibres](figures/p2-compartment-model.png)

*Figure: the compartment model. Top, an unmyelinated fibre cut into pieces of length Δx, with the whole membrane active in every compartment (l = Δx). Bottom, a myelinated fibre: the internode is a long stretch of inactive membrane, and only the short node of constant length l carries ion channels. In both cases each compartment is one membrane box joined to its neighbours by axial resistance.*

The discrete form is more than a computational convenience. As \\(\Delta x\\) shrinks, the second difference of voltage between neighbouring nodes approaches the second spatial derivative of the continuous cable, so the compartment model converges to the cable equation of Part 1. It also handles a structure that the continuous model treats awkwardly. In a myelinated fibre most of the membrane is wrapped in myelin and is electrically inert. In a compartment model that simply means most compartments have no ion channels, and the same equations apply without modification. The model therefore does not need a separate theory for myelinated fibres. It only needs to know where the active membrane is.

### The equations at each node

It helps to picture three rows of nodes. The top row holds the outside potentials \\(V\_{e,n}\\), joined by the extracellular resistances \\(R\_e\\). The middle row holds the membrane elements, each connecting an inside node to the outside node above it. The bottom row holds the inside potentials \\(V\_{i,n}\\), joined by the axial resistances \\(R\_i\\). Each membrane element is a capacitance \\(C\_m\\) in parallel with the ionic current \\(I\_{ion}\\).

Apply Kirchhoff's current law at compartment \\(n\\). The current injected at the node, \\(I\_{st,n}\\), must equal the sum of the current leaving the inside node through the membrane (capacitive plus ionic) and the axial current leaving it towards each neighbour:

\\[
C\_m\frac{d(V\_{i,n} - V\_{e,n})}{dt} + I\_{ion,n} + \frac{V\_{i,n} - V\_{i,n-1}}{R\_i} + \frac{V\_{i,n} - V\_{i,n+1}}{R\_i} = I\_{st,n}\\]

The left side has the membrane voltage \\(V\_{i,n} - V\_{e,n}\\) inside the capacitive term, because the capacitor sees the difference between inside and outside potentials, not the inside potential alone. This is the first point to hold on to. The axial resistances respond only to differences between inside potentials, so an outside potential that varies along the fibre will enter the inside currents through the same resistances.

To start, set \\(R\_e = 0\\). The outside is then a single equipotential, \\(V\_{e,n} = 0\\), and it is convenient to measure every voltage from rest, \\(V\_n = V\_{i,n} - V\_{rest}\\). Each compartment then obeys a compact equation. Because the fibre extends equally in both directions from the stimulated compartment, compartment \\(-1\\) mirrors compartment \\(1\\), and the stimulated compartment \\(0\\) receives its axial current from both sides. That symmetry is why the factor 2 appears:

\\[
\dot V\_0 = \frac{1}{C\_m}\left[-I\_{ion,0} + \frac{2}{R\_i}(V\_1 - V\_0) + I\_{st}\right], \qquad \dot V\_n = \frac{1}{C\_m}\left[-I\_{ion,n} + \frac{V\_{n-1} - 2V\_n + V\_{n+1}}{R\_i}\right]\\]

The interior equation is the discrete Laplacian of \\(V\\) divided by \\(R\_i C\_m\\), with the membrane current as a sink. The stimulated compartment is special only because its second difference has a boundary value of \\(V\_{-1} = V\_1\\) in place of a neighbour that does not exist.

The far end needs its own boundary condition. Two cases appear in practice. If \\(V\_N = 0\\), the end is held at rest, a closed end whose voltage is clamped. If \\(V\_N = V\_{N-2}\\), the end is a mirror, a reflecting end in which no net current leaves the fibre. The two conditions give different voltages near the end, a point that matters once the fibre is finite and the stimulus is close to it.

### Per-area quantities

The equations above are in terms of single compartments, but the membrane properties in the tables are per unit area. Write the axial resistance and membrane capacitance of one compartment in terms of the fibre geometry: radius \\(a\\), diameter \\(d = 2a\\), and active membrane length \\(l\\) (the length of membrane in the compartment that carries ion channels):

\\[
R\_i = \frac{\rho\_i\\,\Delta x}{\pi a^2}, \qquad C\_m = c\_m\\,\pi d\\,l\\]

The axial resistance grows with the length of the compartment and falls with the cross-section of the cytoplasm. The membrane capacitance is the specific capacitance \\(c\_m\\), in µF/cm², times the active membrane area \\(\pi d l\\). Dividing the node equation by the active membrane area converts every term to a current density. The axial term becomes

\\[
\frac{1}{R\_i\\,\pi d\\,l} = \frac{\pi d^2}{4\rho\_i\\,\Delta x\\,\pi d\\,l} = \frac{d}{4\rho\_i\\,\Delta x\\,l},\\]

and the result, written for the membrane voltage relative to the outside, is

\\[
\frac{d(V\_{i,n} - V\_{e,n})}{dt} = \frac{1}{c\_m}\left[-i\_{ion,n} + \frac{d}{4\rho\_i\\,\Delta x\\,l}\left(V\_{i,n-1} - 2V\_{i,n} + V\_{i,n+1}\right) + \frac{I\_{st,n}}{\pi d\\,l}\right]\\]

Lower-case \\(i\_{ion}\\) is now the ionic current density in µA/cm². Check the units. The left side is in mV/ms. Each term in the bracket is a current density in µA/cm², and dividing by \\(c\_m\\) in µF/cm² gives µA/µF, which is V/s, or mV/ms. The equation is dimensionally consistent, and that is a useful check when you derive a variant.

### Unmyelinated and myelinated fibres

The two kinds of fibre differ in one number, the active membrane length \\(l\\):

| | Unmyelinated | Myelinated |
| --- | --- | --- |
| Active membrane per compartment | All of it: \\(l = \Delta x\\) | Only the node: \\(l\\) constant (about 1 µm) |
| Coupling term in the equation | \\(d/(4\rho\_i\\,\Delta x^2)\\) | \\(d/(4\rho\_i\\,\Delta x\\,l)\\) |
| Spacing that keeps the wave shape | \\(\Delta x \propto \sqrt{d}\\), so \\(v \propto \sqrt{d}\\) | \\(\Delta x \propto d\\) (internode about \\(100\\,D\\)), so \\(v \propto d\\) |

The velocity rules follow from a scaling argument that the chapter can carry out in full. For the same spatial wave to look the same at every diameter, the coupling term must stay constant as the fibre is scaled. For an unmyelinated fibre, \\(l = \Delta x\\), so the coupling term is \\(d/(4\rho\_i\Delta x^2)\\), and it stays constant only if \\(\Delta x\\) scales as \\(\sqrt{d}\\). For a myelinated fibre, the nodal length \\(l\\) is fixed, so the coupling term is \\(d/(4\rho\_i\Delta x\\,l)\\), and it stays constant only if \\(\Delta x\\) scales as \\(d\\). Once the spatial scaling is fixed, the time the wave takes to step from one compartment to the next is the same for every diameter, because the dynamics of each compartment are unchanged. Conduction velocity is the step length divided by that time, so it scales with the step length: \\(\sqrt{d}\\) for unmyelinated fibres and \\(d\\) for myelinated ones.

The result is a set of rules of thumb, with \\(d\\) in µm and \\(v\\) in m/s:

\\[
v\_{myel} \approx 4.5\\,d \\;\\;(6\\,d \text{ for } d > 11\ \mu\text{m}), \qquad v\_{unmyel} \approx 1.1\sqrt{d}\\;\\; (10\text{–}490\ \mu\text{m, squid axon})\\]

The unmyelinated constant is an empirical fit to squid axons, which is why its range is quoted. The myelinated coefficient is coarser: it rises from about 4.5 to about 6 above 11 µm. Treat both as rules of thumb, not identities.

![Conduction velocity against fibre diameter for the two rules of thumb](figures/p2-velocity-rules.png)

*Figure: conduction velocity against fibre diameter for the two rules of thumb. The red line is the myelinated fibre, which rises in proportion to d. The dashed curve is the unmyelinated fibre, which rises as the square root of d. Read the crossover as the diameter below which the unmyelinated fibre is faster.*

The two curves cross where the rules of thumb are equal. With the constants quoted above, \\(4.5\\,d = 1.1\sqrt{d}\\) gives \\(d \approx 0.06\ \mu\text{m}\\). The schematic plot uses a larger constant for the unmyelinated curve, about \\(2.2\sqrt{d}\\), and it crosses near 0.25 µm. The exact crossover depends on the constant chosen, but the conclusion holds for both: only at sub-micron diameters is an unmyelinated fibre faster than a myelinated one would be. That is why very small fibres are not myelinated, since the square-root law is competitive there.

### Saltatory conduction

Myelin changes the membrane in two ways. It raises the membrane resistance, because the lipid sheath leaks much less current than bare membrane, and it lowers the capacitance, because the membrane between the nodes is thicker and holds less charge per unit area. Both changes mean that the current entering the internode does not have to charge much capacitance or escape much through leak. The inward sodium current at one node therefore cannot leak out through the internode. It is forced along the inside of the fibre to the next node, where it exits through the membrane and depolarizes that node to threshold. The action potential therefore jumps from node to node. This is saltatory conduction, and it is why velocity scales with the internodal length, which in turn scales with diameter, rather than with the square root of diameter. The cable equations behind this picture are not needed to follow the mechanism: the compartment model captures it through the active length \\(l\\) alone.

The rest of the cable behaviour, the heat block, collision and anode break, carries over unchanged from Plonsey's treatment, and it is not repeated here.

## Extracellular stimulation and the activating function

### The extracellular potential of a point electrode

Suppose a point electrode sits at distance \\(z\\) from an axon, with the return (ground) electrode far away. Near the stimulating electrode, the current spreads radially in every direction. At a distance \\(r\\) from the electrode, the current density is that of a monopole source:

\\[
\vec J = \frac{I\_{st}}{4\pi r^2}\\,\vec a\_r = -\sigma\nabla\Phi \\;\Rightarrow\\; V\_e(x) = \frac{\rho\_e\\,I\_{st}(t)}{4\pi\sqrt{x^2 + z^2}}, \qquad \rho\_e \approx 300\ \Omega\cdot\text{cm}\\]

Here \\(x\\) is the position along the axon, measured from the point on the axon nearest the electrode, and \\(\sqrt{x^2 + z^2}\\) is the distance from the electrode to the point on the axon. The electrode is a point source of current, so the potential falls off as \\(1/r\\), exactly as for the monopole derived in Part 1. Three assumptions make this expression usable in stimulation work:

1. The fibre membranes do not significantly change the extracellular resistivity \\(\rho\_e\\).
2. The activity of the nerve has only a small effect on the extracellular potential, so \\(V\_e\\) can be computed from the electrode alone and treated as independent of the axon's own action potential.
3. Not many fibres are active at the same instant, so the extracellular potential of the whole population does not change the local field.

Under these assumptions, \\(V\_e\\) is a known function of position and time, and the only unknown is how the membrane responds to it.

### Adding the electrode to the compartment model

The compartment model assumed \\(V\_{e,n} = 0\\). With an electrode present, that is no longer true, so the definition of the membrane voltage changes. Define the membrane voltage as the inside potential minus the outside potential, relative to rest:

\\[
V\_n = V\_{i,n} - V\_{e,n} - V\_{rest}\\]

Substitute \\(V\_{i,n} = V\_n + V\_{e,n} + V\_{rest}\\) into the axial terms of the node equation. The axial currents depend on the differences of inside potentials, so each difference picks up two contributions: a second difference of \\(V\\) and a second difference of \\(V\_e\\). For a myelinated fibre, where the active length is \\(l\\), this gives

\\[
\dot V\_n = \frac{1}{c\_m}\left[-i\_{ion,n} + \frac{d\\,\Delta x}{4\rho\_i\\,l}\left(\frac{V\_{n-1} - 2V\_n + V\_{n+1}}{\Delta x^2} + \frac{V\_{e,n-1} - 2V\_{e,n} + V\_{e,n+1}}{\Delta x^2}\right)\right]\\]

The second bracketed term is the stimulating influence of the extracellular field. It is a second difference of \\(V\_e\\) sampled at the nodes, and it appears in the equation in exactly the same form as the cable term. The outside potential therefore acts like a source of axial current, even though the electrode is not inside the fibre. Physically, where the extracellular potential curves, the membrane sees a difference in driving force between neighbouring points on the fibre, and an axial current must flow to make the inside potentials follow it.

For an unmyelinated fibre, the active length is \\(l = \Delta x\\), and letting \\(\Delta x \to 0\\) turns the second differences into partial derivatives. The equation becomes

\\[
\frac{\partial V}{\partial t} = \frac{1}{c\_m}\left[-i\_{ion} + \frac{d}{4\rho\_i}\left(\frac{\partial^2 V}{\partial x^2} + \frac{\partial^2 V\_e}{\partial x^2}\right)\right]\\]

The first term in the parentheses is the cable term that carries the action potential along the fibre. The second is the activating function. Its partial derivative is taken with respect to \\(x\\) along the fibre, and it is the only place the electrode enters the equation.

The simulation procedure follows directly from the two forms. For an unmyelinated fibre, compute \\(V\_e(x,t)\\) at each point along the fibre, compute the activating function \\(f = \partial^2 V\_e/\partial x^2\\), and solve the cable equation together with the Hodgkin–Huxley gate equations, using \\(f\\) as the extracellular forcing term. For a myelinated fibre, skip the step of forming \\(f\\) and solve the compartment equation directly, with \\(V\_e\\) sampled at the nodes. The two procedures give the same answer, because the second difference of \\(V\_e\\) at the nodes is a finite-difference estimate of \\(f\\).

### The activating function of a point electrode

The activating function is defined as

\\[
f = \frac{\partial^2 V\_e}{\partial x^2}\\]

For the point electrode, write \\(V\_e = K(x^2 + z^2)^{-1/2}\\) with \\(K = \rho\_e I\_{st}/(4\pi)\\). Differentiate once:

\\[
\frac{\partial V\_e}{\partial x} = -K\\,x\\,(x^2 + z^2)^{-3/2}\\]

Differentiate again, combining the two terms over the common factor \\((x^2 + z^2)^{-5/2}\\):

\\[
\frac{\partial^2 V\_e}{\partial x^2} = -K\left[(x^2 + z^2)^{-3/2} - 3x^2(x^2 + z^2)^{-5/2}\right] = K\\,(x^2 + z^2)^{-5/2}\\,(2x^2 - z^2)\\]

Written out in full,

\\[
f = \frac{\rho\_e I\_{st}}{4\pi}\\,(x^2 + z^2)^{-5/2}\\,(2x^2 - z^2)\\]

The expression has three features that matter for every stimulation problem.

The first is the zero crossing. The factor \\(2x^2 - z^2\\) changes sign at \\(x = \pm z/\sqrt{2}\\). Between those points \\(f\\) has one sign, and outside them it has the other. The central lobe is therefore \\(z\sqrt{2}\\) wide along the fibre. Seen from the electrode, the two points \\(\pm z/\sqrt{2}\\) subtend an angle of \\(2\arctan(1/\sqrt{2}) \approx 70^\circ\\), so the central lobe is the part of the fibre that lies within a cone of about 70° about the perpendicular from the electrode.

The second is the scaling with distance. At \\(x = 0\\), \\(f = -\rho\_e I\_{st}/(4\pi z^3)\\). The central value therefore falls as \\(1/z^3\\), much faster than the potential itself, which falls as \\(1/z\\). Moving the electrode twice as far from the fibre reduces the centre of \\(f\\) by a factor of eight.

The third is the relative size of the central lobe and the flanks. Put \\(u = x/z\\), so that \\(f \propto (2u^2 - 1)(u^2 + 1)^{-5/2}\\). Differentiating with respect to \\(u\\) gives \\(u(9 - 6u^2)(u^2+1)^{-7/2}\\) up to a constant, so the flank extrema sit at \\(u = \sqrt{3/2}\\). There \\(\|f\|\\) is about 0.2 of the central value. The central lobe is therefore about five times larger than the largest flank lobe, a ratio that drives the cathode and anode asymmetry in the next section.

### Reading the sign of \\(f\\)

The membrane responds to \\(f\\) through the cable equation above. The coefficient multiplying \\(f\\) is positive, so where \\(f\\) is positive the membrane is driven toward more positive voltage, and where \\(f\\) is negative it is driven toward more negative voltage. Depolarization is the direction that can bring the membrane to threshold, so the sign of \\(f\\) tells you where the fibre is excited. A positive \\(f\\) depolarizes, and a negative \\(f\\) hyperpolarizes.

This explains why a uniform extracellular potential does nothing. A constant \\(V\_e\\) has zero second derivative, so \\(f = 0\\) everywhere, and the membrane is not stimulated. Only spatial variation in the extracellular potential matters. An electrode in a uniform bath would produce no stimulation at all, but an electrode close to a fibre produces a strongly curved \\(V\_e\\) along it.

The same reasoning explains why the sign of the stimulus alone does not decide where the fibre fires. The sign of \\(f\\) depends on the sign of the current and on where you stand relative to the electrode.

### Cathodes, anodes and the flanks

The procedure for any electrode arrangement is the same. Sketch three curves along the axon: the extracellular voltage \\(V\_e\\), its slope \\(\partial V\_e/\partial x\\), and its curvature \\(\partial^2 V\_e/\partial x^2\\). The slope is the electric field along the fibre, \\(E = -\partial V\_e/\partial x\\), taking only the component along the axon. The curvature is the activating function, and the curvature is what the membrane responds to. These three curves are linked by the rules of calculus: the slope is zero at the peak of \\(V\_e\\), and the curvature is largest in magnitude at the peak of the potential.

![Extracellular potential, its slope and its curvature for an anode, a cathode and a close pair](figures/p2-activating-function.png)

*Figure: top row, the extracellular potential along the fibre for a cathode (left) and an anode (right). Bottom row, the activating function f = ∂²Ve/∂x² for each. Read the bottom row as the place where the fibre is excited: positive lobes (red) depolarize, negative lobes (blue) hyperpolarize. The central lobe is about five times the size of the flank lobes, which is why the cathode is the efficient electrode.*

Under a cathode, the extracellular potential has a trough, the activating function has a large positive peak, and the flanks are weakly negative. The positive centre depolarizes the membrane under the electrode, and the fibre fires there. The negative flanks are virtual anodes: the membrane there is hyperpolarized even though it is not under the electrode.

Under an anode, the signs reverse. The potential has a peak, the activating function has a deep negative trough under the electrode, and the flanks are weakly positive. The trough hyperpolarizes the membrane directly under the anode, which will not fire there. The positive flanks are virtual cathodes, and they can depolarize the membrane at a distance. Because the flank lobes are only about 20 percent of the centre, a virtual cathode needs a much larger current than a real cathode to reach threshold. That is the reason cathodes are the stimulating electrodes for axons: they excite with the least current. Crank an anode up high enough and its virtual cathodes do reach threshold, so an action potential starts on the flank and travels in both directions, but this is the high-current regime and not the efficient one.

### Distance and too much current

The centre of \\(f\\) scales as \\(1/z^3\\), and the flanks scale with it. A given cathode therefore has three regimes as a function of the distance between the electrode and the fibre, for a fixed current:

- **Too close, or too strong:** the flank lobes of \\(f\\) are so hyperpolarized that the membrane at the flanks cannot be brought to threshold by the action potential that starts beneath the cathode. The action potential cannot propagate outward. This is **virtual anode block**: the strong hyperpolarization of the virtual anodes stops the wave from leaving the stimulated region.
- **Middle distance:** the central lobe depolarizes the membrane above threshold, and the flanks are not deep enough to block. The action potential starts beneath the cathode and travels both ways along the fibre.
- **Too far:** the central lobe of \\(f\\) never reaches threshold, so no action potential starts.

The regimes depend on the current as well as the distance. A larger current raises the centre and the flanks together, so an electrode that is too far away at one current can stimulate at a larger current, and an electrode that stimulates well can block if the current is raised further. Stimulation thresholds are therefore not a property of the electrode alone.

### Several electrodes and bipolar stimulation

The activating function is linear in the currents, so the activating functions of several electrodes add. Writing \\(x\_i\\) and \\(z\_i\\) for the position and distance of electrode \\(i\\),

\\[
f = \frac{\rho\_e}{4\pi}\sum\_{i=1}^{N}\left((x - x\_i)^2 + z\_i^2\right)^{-5/2}\left(2(x - x\_i)^2 - z\_i^2\right)I\_{st,i}(t)\\]

Each term is the single-electrode activating function, shifted to its electrode and weighted by that electrode's current. The superposition is exact because the extracellular potential is linear in the currents, and the activating function is linear in the potential. In three dimensions only the distance from each electrode to the fibre enters the formula, and which side of the fibre an electrode sits on does not matter, so the problem reduces to two dimensions.

The most common arrangement uses two electrodes with opposite currents, \\(I\_{st,1} = -I\_{st,2}\\). This is bipolar or dipole stimulation. How the pair fires depends on their separation.

![Activating function of a bipolar pair, close together and far apart](figures/p2-close-pair.png)

*Figure: the activating function (dashed) and the membrane current for a close cathode–anode pair. The cathode is on the right, the anode on the left. Read the curve from the sign of the lobes: the depolarized peak under the cathode marks where the action potential starts, and the deep negative trough beside the anode blocks any wave that tries to travel toward it.*

When the electrodes are close together, the anode's hyperpolarization sits directly beside the cathode's depolarized region. An action potential that starts under the cathode and heads toward the anode runs into the strong negative trough of \\(f\\) and is squashed. Only the half travelling away from the anode survives, so firing is **unidirectional**. When the electrodes are far apart, each one acts as an independent monopole, and the activating function of the cathode alone is nearly symmetric about its centre. The action potential then leaves the cathode in both directions, giving **bidirectional** firing.

The distinction matters for stimulation design. A close pair gives directional control of which way the impulse travels along the fibre, which a single electrode cannot do. A far pair produces firing in both directions.

### Straight and curved axons

The activating function at a node can be estimated from the second difference of \\(V\_e\\) at the nodes and the nodes beside it:

\\[
f\_n \approx \frac{V\_{e,n+1} - 2V\_{e,n} + V\_{e,n-1}}{\Delta x^2}\\]

This form makes the geometry transparent. Consider a cathode beside two fibres. For a cathode, \\(V\_e\\) is most negative at the point nearest the electrode and rises toward zero as the distance grows. If a fibre bends away from the electrode, the nodes next to the nearest node are farther from the electrode. Their potentials are therefore less negative than the nearest node's, and the second difference at that node is large and positive. The bent fibre fires before the straight one at the same current, because its nearest node sees the sharpest curvature.

If instead a fibre curls around the electrode, every node sits at the same distance from it. Then \\(V\_e\\) is the same at every node, the second difference is zero, and the activating function vanishes. Such a fibre is not stimulated unless the current is raised very high, because the cable term has nothing to respond to. The second-difference approach is the same one used throughout this chapter. If you need to decide which of two fibres fires first, sketch the current flow, find the nearest node of each fibre, and compare the potential at that node with the potentials at its two neighbours. The fibre whose neighbours are farther away has the larger second difference, and so the larger activating function.

## Summary

- **Compartment model.** Each compartment has one membrane element, \\(C\_m\\) in parallel with the ionic current, joined to its neighbours by \\(R\_i\\). Kirchhoff's law at each node gives one ODE per compartment, and the closed or reflecting end sets the boundary condition.
- **Per-area form.** With \\(R\_i = \rho\_i\Delta x/(\pi a^2)\\) and \\(C\_m = c\_m\pi d\\,l\\), the axial term becomes \\(d/(4\rho\_i\Delta x\\,l)\\) times a second difference in \\(V\\). The active length \\(l\\) decides the fibre type.

\\[
\dot V\_n = \frac{1}{c\_m}\left[-i\_{ion,n} + \frac{d}{4\rho\_i\\,\Delta x\\,l}\left(V\_{n-1} - 2V\_n + V\_{n+1}\right) + \frac{I\_{st,n}}{\pi d\\,l}\right]\\]

- **Velocity.** The spatial scaling that keeps the wave shape gives \\(\Delta x \propto \sqrt{d}\\) for unmyelinated fibres and \\(\Delta x \propto d\\) for myelinated ones, so \\(v\_{unmyel} \approx 1.1\sqrt{d}\\) and \\(v\_{myel} \approx 4.5\\,d\\) (with \\(d\\) in µm). Myelin makes the fibre fast by making only the nodes active.
- **Activating function.** The extracellular potential enters the membrane equation through \\(f = \partial^2 V\_e/\partial x^2\\). Where \\(f > 0\\) the membrane depolarizes, and where \\(f < 0\\) it hyperpolarizes.

\\[
V\_e = \frac{\rho\_e I\_{st}}{4\pi\sqrt{x^2 + z^2}}, \qquad f = \frac{\rho\_e I\_{st}}{4\pi}\\,(x^2 + z^2)^{-5/2}\\,(2x^2 - z^2)\\]

- **Cathode and anode.** A cathode gives a positive central lobe that fires the fibre under the electrode, with weak negative flanks. An anode gives a negative centre and weak positive flanks (virtual cathodes). The central lobe is about five times the flanks, so cathodes stimulate axons with the least current.
- **Distance and current.** The central lobe scales as \\(1/z^3\\). Too close or too strong gives virtual anode block; a middle distance fires both ways; too far gives no stimulation.
- **Superposition and bipolar stimulation.** Activating functions add. A close cathode–anode pair fires one way, and a far pair fires both ways.
- **Geometry.** A fibre that bends away from the electrode fires before a straight one, and a fibre that curls around the electrode at constant distance is not stimulated.

## References

- Rattay, chapter 6: the compartment model of an axon.
- Rattay, chapter 7: extracellular stimulation and the activating function.
- Plonsey, chapter 7: heat block, collision and anode break in the cable.

## See Also

- [The Cable Equation and Propagation](cable.md): the continuous cable equation, the membrane current as curvature, and the myelin velocity argument that this chapter discretizes.
- [Hodgkin–Huxley Kinetics and Excitation](hodgkin-huxley.md): the gate equations that run inside each compartment, and the anode break.
- [Fields, Volume Conductors, and Sources](fields.md): the monopole potential that gives \\(V\_e\\).
- [Models of the Node of Ranvier](node-models.md): the membrane models placed at each active node of a myelinated fibre.
- [Electrical Stimulation of Excitable Tissue](excitation.md): the passive cable driven from outside, the length constant, and which fibre fires first.
- [Selective Stimulation in the CNS](selective-stimulation-cns.md): how the activating function, waveform and frequency choose between cell bodies, axons and synapses.
