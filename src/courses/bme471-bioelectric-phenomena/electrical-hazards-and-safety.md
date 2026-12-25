# Electropathology and Electrical Safety

Electropathology is the study of the harmful short-term reactions of tissue to electrical stimulation. Its central idea is that what a current does depends on how much current flows and how fast it changes, not on the voltage that drove it. Power-line frequency, 60 Hz, lies in the band where the heart is most easily thrown into fibrillation, so low-voltage accidents usually kill through the heart, while high-voltage accidents mainly cause burns. The rest of the chapter works through why current is the quantity that matters, why 60 Hz is the dangerous frequency, and what the figures from the historical record and from the electric chair and lightning actually show.

## Current, Not Voltage

Electrical danger is often described in volts, but the body responds to current. A voltage \\(V\\) applied across a body of resistance \\(R\\) drives a current \\(I = V/R\\). That current is what changes the membrane potentials of nerve and muscle and what heats the tissue, so it is the quantity that must be limited.

The body's resistance is not a fixed number. Dry skin is a high resistance, and when it is wet, sweating or broken its resistance can fall by a large factor. The same mains voltage therefore drives very different currents through different people in different conditions. A safety rule based on voltage alone would be unreliable for this reason, and this is the basic argument for limiting current rather than voltage.

At the level of tissue the relevant quantity is the current density. Where a current \\(I\\) crosses a cross-section \\(A\\), the average current density is \\(J = I/A\\). The field and current density are related by \\(\vec J = \sigma\vec E\\), where \\(\sigma\\) is the tissue conductivity. The body can be modelled crudely as a uniform conductor of length \\(d\\) and cross-section \\(A\\), which gives a resistance

\\[
R = \frac{\rho d}{A} = \frac{d}{\sigma A},\\]

with \\(\rho = 1/\sigma\\) the resistivity. The model is rough, because the current does not travel down a uniform column, but it captures the dependence that matters. A longer path raises the resistance, and a larger cross-section lowers it. The path matters as much as the resistance. Current follows the low-resistance routes through the body, and the organs on those routes are the ones it reaches.

## How Often Electricity Kills

The United States figures below show where the harm comes from. The deaths are concentrated in a few causes, and the chapter treats the decline in them as evidence that the causes can be addressed.

| Cause | Deaths per year |
| --- | --- |
| Domestic wiring | 125 |
| Power stations and transmission | 175 |
| Industrial wiring | 75 |
| Other | 400 |
| **Total man-made** | **about 775** |
| Lightning (about 300 strikes a year, one third fatal) | about 100 |

Choking kills about five times as many people as the man-made electrical causes above. Electrical deaths fell from about 1200 a year in 1975 to about 500 in 2000, a drop of more than half. The chapter attributes the decline to three changes.

1. **Ground-fault current interrupters (GFCIs).** A GFCI compares the current flowing out through the live conductor with the current returning through the neutral. Any difference means current is leaking somewhere else, most often through a person to ground. The device interrupts the supply, typically within a few tens of milliseconds, once the imbalance reaches a few milliamperes. Because the trip threshold sits well below the cardiac range of the ladder in the next section, a GFCI removes the current before it reaches a dangerous level.
2. **Fewer CB radio base stations.**
3. **Double-insulated power tools.** A double-insulated tool has two independent layers of insulation between the mains and the user, and no earth wire to the casing. A single insulation failure therefore cannot energize the casing and give the user a path to earth through the tool.

![Electrical deaths, the fatality trend, and the lightning waveform](figures/p2-electrical-deaths-lightning.png)

*Figure: left, annual US deaths by cause, with lightning in orange. Middle, the decline in electrical deaths from 1975 to 2000. Right, the lightning waveform: a rise of about 3 µs to 50 kA, a plateau of about 30 µs, and a continuing current of about 100 A that lasts for about 200 ms. The waveform is the one used in the lightning section below.*

## The Electric Chair

Once it was recognized that electricity could kill, the electric chair was introduced as a method of execution, presented as a more civilized alternative to earlier methods. The period was marked by a rivalry between Edison's direct-current systems and Westinghouse's 60 Hz alternating-current systems. The first execution, in 1890, used 1400 V at 60 Hz for 17 s and was insufficient to kill. By the 1990s, about 4100 electrocutions had taken place in the United States, with about 900 prisoners waiting under sentence in 14 states.

The arrangement used a head electrode of about 30 cm², covered with a saline-soaked sponge, and a calf electrode. The current therefore passed through the brain, the brain stem and the heart. The person is unconscious almost at once, but death is not immediate. The protocol was 2000 V for 30 s, followed by a lower voltage for a minute.

With a current of 5 A, the numbers follow directly. The body resistance is

\\[
R = \frac{V}{I} = \frac{2000\ \text{V}}{5\ \text{A}} = 400\ \Omega,\\]

the power dissipated is

\\[
P = VI = (2000\ \text{V})(5\ \text{A}) = 10\ \text{kW},\\]

and in 30 s the energy delivered is \\(P\\,\Delta t = 10\ \text{kW} \times 30\ \text{s} = 300\ \text{kJ}\\). The heating that this energy produces is governed by the law derived in the next section, and the qualitative point is already clear. A current of several amperes sustained for half a minute deposits enough energy to heat the tissue along the path substantially.

![The electric chair setup and the 60 Hz electric fence pulses](figures/p2-electric-chair.png)

*Figure: left, the electric chair arrangement. The head electrode (about 30 cm²) and the calf electrode put the current path through the brain stem and heart. The annotations give the protocol and the numbers used above: 5 A, 400 Ω and 10 kW. Read the red arrow as the current path, not as a body-wide current distribution.*

## Why 60 Hz Is the Dangerous Frequency

The chapter's central table ranks the effects of 60 Hz current on a person from hand to feet over a 5 s exposure. Each row is a threshold, and the sequence reads from the mildest effect to the most severe.

| Current (mA rms) | Sensation | Muscle | Heart |
| --- | --- | --- | --- |
| about 1 | Perception | Twitch | |
| about 2 | Discomfort and pain | | |
| about 3 | Intolerable pain | | |
| about 10 | | Grip tetanus (cannot let go) | |
| about 11 | | Respiratory interference and tetanus | |
| about 100 | | | Excitation |
| about 200 | | | **Ventricular fibrillation** |
| about 1000 | | | Defibrillation |

Each row has a physiological meaning. A perception threshold of about 1 mA is the current at which the nerve endings in the skin respond, giving a tingle. Discomfort and intolerable pain follow at about 2 mA and 3 mA, and the chapter notes that volunteers endured great pain at that level. The next threshold is more serious: at about 10 mA the muscles of the hand contract in sustained tetanus, and the hand clamps on the conductor. That is why the table highlights grip tetanus. The person cannot let go, which turns a momentary contact into a prolonged one. Around 11 mA the muscles of the chest are also driven in tetanus, which interferes with breathing.

Muscle tetanus here has a precise meaning. A nerve or muscle fibre driven at a rate above the fusion frequency produces a continuous contraction rather than a series of twitches. A 60 Hz current drives each excitable cell at least 60 times a second, and each half-cycle of an alternating current is a stimulus of the opposite sign. The contraction therefore fuses, and it is sustained for as long as the current flows.

The heart thresholds are the most dangerous. At about 100 mA the heart is excited, meaning its normal rhythm is disrupted. At about 200 mA the ventricles fibrillate. In fibrillation the muscle fibres of the ventricles contract out of step, so the chamber quivers and pumps no blood. The rhythm does not recover on its own, and without intervention the victim dies within minutes. At about 1000 mA, a current of one ampere, the effect reverses. A large current depolarizes the whole ventricle at once, so every cell is refractory together and the heart goes silent. When the current stops, the heart can restart as a single coordinated rhythm. This is the principle of defibrillation, in which a strong, brief shock is used to reset the heart.

![Effects of 60 Hz current, and the cardiac threshold against frequency](figures/p2-60hz-effects-threshold.png)

*Figure: left, the 60 Hz effects ladder on a logarithmic current axis. Each horizontal bar is a threshold for one effect: sensation in blue, muscle in green, the heart in red, with fibrillation shaded. Right, the cardiac stimulation threshold against frequency, normalized to its minimum. The curve is U-shaped with its minimum between about 10 and 100 Hz, and 60 Hz sits close to that minimum. The right panel is discussed in the next section.*

### Heating

Electrical heating follows from the same current density. The power dissipated per unit volume is \\(\sigma E^2\\), which, using \\(J = \sigma E\\), can be written \\(J^2/\sigma\\). Over an exposure \\(\Delta t\\), the energy per unit volume is \\(J^2\Delta t/\sigma\\). If the tissue has density \\(\rho\_m\\) and specific heat \\(c\\), and heat loss is neglected, the temperature rise is

\\[
\Delta T = \frac{J^2\\,\Delta t}{\sigma\\,\rho\_m\\,c} \propto \Delta t\\, J^2.\\]

The rise is proportional to the exposure time and to the square of the current density. Two consequences follow. Doubling the current density quadruples the heating rate. A long exposure at moderate current can heat tissue as much as a short exposure at a much larger current. The neglect of heat loss means the formula overstates the rise for long exposures, but the direction of the dependence is correct.

The chapter gives the thresholds of the heating effect. A temperature rise of about 1 °C would be felt as heat, but at 60 Hz the pain of nerve stimulation masks it. Heat is felt alone only at much higher frequencies, around 10⁵ Hz. Tissue damage begins at about 45 °C if the exposure lasts long enough, and at about 70 °C it is permanent after a short pulse of 5 s. These are the numbers that set the burn hazard.

## The Heart's Vulnerable Band

The U-shape in the cardiac threshold curve has a physiological explanation that combines the two properties of excitable membranes developed in the earlier chapters.

### Why the threshold is lowest near 60 Hz

The threshold current for a stimulus of duration \\(t\\) is set by the membrane's strength–duration relation. With a rheobase \\(I\_{rh}\\) and a chronaxie \\(t\_{ch}\\), as defined in the excitation chapter, the threshold current is

\\[
I\_{th} = I\_{rh}\left(1 + \frac{t\_{ch}}{t}\right).\\]

At high frequency each half-cycle is short, so the duration \\(t\\) is much less than the chronaxie. The membrane acts as a low-pass filter: it integrates the rapid changes and does not respond fully to any one half-cycle. The threshold current therefore rises steeply, and this is the high-frequency arm of the curve on the right of the figure.

At low frequency the opposite problem arises. A slowly varying current gives the membrane time to adjust. Sodium inactivation builds up, and potassium channels activate, as they do during accommodation in the Hodgkin–Huxley chapter. A slowly rising current therefore needs a larger amplitude to reach threshold. This explains the rise on the left of the curve.

The minimum lies between these two arms, roughly between 10 and 100 Hz. Mains frequency is close to the minimum, which is why 60 Hz is the worst case. The chapter's phrasing, that power lines are the worst case, follows from this position on the curve.

### The vulnerable period

The heart's muscle cells have a relative refractory period. For much of the cardiac cycle a stimulus cannot excite them, but near the end of the cycle, around the peak of the T wave, part of the ventricle has recovered and part has not. A stimulus in that window can be unidirectional. A wave started by the stimulus can travel around the recovered tissue and return to excite the area it came from, and the circulating wave then sustains itself. This is re-entry, the mechanism behind many arrhythmias, and it is the same refractoriness that makes ordinary propagation one-way.

Fibrillation is therefore not only a matter of current magnitude. The current has to reach the heart at a moment when the tissue is partly recovered, and the 60 Hz current supplies many such moments in each second. The heart's vulnerability is a combination of the threshold curve and the timing of the cardiac cycle.

### Why low voltage kills through the heart and high voltage burns

At low voltage the current is small, because it is limited by the body's resistance. It can still reach the fibrillation band if its path crosses the chest, and the heart is then the weak point. Heating is small at these currents, since \\(\Delta T \propto \Delta t\\, J^2\\) grows with the square of the current density.

At high voltage the current can be far larger, because \\(I = V/R\\) grows with \\(V\\). A large current can push the heart beyond the fibrillation band into the defibrillation range. A current of that size depolarizes the whole heart at once, stopping it, and the heart can then restart if the current is removed. The more typical injury from high voltage is heating at the points where the current enters and leaves. At those points the current density is highest, because the current converges through a small area of skin, and the \\(J^2\\) dependence of the heating then burns the skin and deeper tissue. High voltage causes burns because the current density at contact points is large.

## Electric Fences

Electric fences show the same principle in a deliberate form, with two designs.

1. **Continuous, current-controlled.** The fence delivers about 5 mA at 60 Hz AC. That current sits in the painful, muscle-activating part of the ladder and well below the cardiac threshold of about 100 mA. The design aim is a deterrent that causes pain and does not reach the heart, which makes current control the right choice.
2. **Capacitive discharge at 1 Hz.** The fence stores energy in a capacitor and releases it in a brief pulse once per second. The charge is 4 to 10 kV, and each pulse delivers 0.25 to 10 J. The energy stored in a capacitor is \\(E = \tfrac{1}{2}CV^2\\). A capacitance of about 1.25 µF charged to 4 kV stores 10 J, so the pulse energy is set by the capacitor rather than by a continuous current.

The energy-limited design is the more interesting one. A pulse delivers its energy into the animal or person in microseconds to milliseconds, and the energy, not the current, sets the limit. A single pulse produces one contraction rather than a sustained one, which is why it can be painful without holding the person in tetanus.

## Lightning

Lightning is the other source of very large current, and its numbers are of a different order. The main bolt rises in about 3 µs to about 50 kA and lasts about 30 µs. Roughly a third of the people it strikes die. The power of the main bolt is about 10 TW, which is about 8000 times the 1.21 GW figure that is sometimes quoted from film. A current of 50 kA at a power of 10 TW implies a potential across the channel of \\(V = P/I \approx 200\ \text{MV}\\). After the main bolt, a continuing current of about 100 A persists for about 200 ms.

The main bolt is usually fatal for a person it strikes directly. It often takes a path through a tree or a building, however, and people more often receive the **ground current**. The current from a strike spreads out through the ground from the point of impact, and the potential at the surface falls with distance from the strike. A person standing near the strike has feet at different potentials, so current flows up one leg and down the other. In a standing person this path crosses the lower body and misses the vital organs.

Cows fare much worse. The front and back legs of a cow are far apart along a long body, and the ground current enters the front legs and leaves the back legs. The path therefore crosses the chest, through the heart and lungs. The geometry, not the current alone, decides the outcome: a standing person's legs are close together, while a cow's are spread across the body.

## Summary

- Current, not voltage, drives harm. The body's resistance varies, so \\(I = V/R\\) is the quantity to limit. Tissue heating is governed by current density, \\(J = \sigma E\\), and body resistance can be estimated as \\(R = d/(\sigma A)\\).
- The electric chair protocol of 2000 V and 5 A gives \\(R = 400\ \Omega\\), \\(P = 10\ \text{kW}\\) and 300 kJ over 30 s.
- Heating follows \\(\Delta T = J^2\Delta t/(\sigma\rho\_m c) \propto \Delta t\\, J^2\\). It is proportional to the exposure time and to the square of the current density.
- The 60 Hz effects ladder runs from perception at about 1 mA through intolerable pain at about 3 mA and grip tetanus at about 10 mA, to cardiac excitation at about 100 mA, ventricular fibrillation at about 200 mA and defibrillation at about 1000 mA.
- Cardiac threshold against frequency is U-shaped with a minimum between about 10 and 100 Hz. 60 Hz is near the minimum, and its alternating half-cycles sample the vulnerable part of the cardiac cycle.
- Low-voltage accidents kill through the heart. High-voltage accidents mainly burn, because the current density is greatest at contact points. A large current can also stop the heart, as in defibrillation.
- Electric fences use either a 5 mA continuous current or an energy-limited capacitive pulse, \\(E = \tfrac{1}{2}CV^2\\), of 0.25 to 10 J.
- Lightning's main bolt rises in about 3 µs to 50 kA and lasts about 30 µs, implying a channel potential of about 200 MV. Ground current up one leg and down the other usually spares the heart in a standing person, but a cow's front-to-back path crosses the chest.

## References

- Reilly, ch. 1: the source named for electropathology and electrical accidents.

## See Also

- [Electric Fish, Electroreception and Magnetoreception](electric-fish-and-electroreception.md): the body's own fields, and the currents that animals sense in their surroundings.
- [Electrical Stimulation of Excitable Tissue](excitation.md): the strength–duration curve, rheobase and chronaxie used for the threshold argument.
- [Hodgkin–Huxley Kinetics and Excitation](hodgkin-huxley.md): accommodation and refractoriness, which set the shape of the cardiac threshold curve and the vulnerable period.
- [Safe Stimulation and Waveform Design](safe-stimulation.md): the same current and charge limits applied to implanted electrodes.
- [Fields, Volume Conductors, and Sources](fields.md): current density and the volume-conductor model behind the body-resistance estimate.
- [Biopotential Amplifiers](amplifiers.md): 60 Hz interference, the same frequency that makes mains current dangerous.
