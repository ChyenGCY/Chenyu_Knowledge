# Depth Sensing and Biological Vision

Depth is the coordinate that a single photograph throws away, and the methods for recovering it are either passive, using only the light the scene already provides as stereo and focus do, or active, sending something into the scene and measuring the reply. The second half of the chapter turns to the biological system that solves the same problem, where the ideas of disparity, contrast and correspondence reappear in a different form.

## Recovering depth

### Why one image is ambiguous

Under perspective projection, a point's image depends only on its direction from the camera, not on its distance. A small object close to the camera and a large object far away can produce the same picture. Image intensity also mixes illumination with surface properties, and a smooth, uniformly colored surface offers no texture to match between views. These ambiguities explain why depth needs a second view, a known pattern, or a measured travel time.

### Stereo and focus

**Stereo.** Stereo, covered in the geometry chapter, reduces to triangulation. For two parallel cameras with focal length \\( f \\) in pixels and baseline \\( B \\) between their centers, a point at depth \\( Z \\) appears shifted by a disparity \\( d \\) between the two images. Similar triangles give

\\[
d = \frac{f B}{Z}\\]

**Depth resolution.** Disparity falls off as the reciprocal of depth. Differentiating the same relation gives the depth change caused by a one-pixel error in disparity,

\\[
\lvert \Delta Z \rvert \approx \frac{Z^2}{f B} \lvert \Delta d \rvert\\]

so depth resolution degrades with the square of distance. **Worked example.** With \\( f = 580 \\) pixels and a baseline of 7.5 cm, which is illustrative of a consumer depth sensor, a one-pixel error at 1 m corresponds to 2.3 cm of depth. At 3 m the same error corresponds to about 21 cm, and at 3 m the disparity itself is only 14.5 pixels. The figure below plots both relations.

![Disparity against depth, and depth change per pixel of disparity, for a stereo baseline of 7.5 cm and a focal length of 580 pixels](figures/16-disparity-and-depth-resolution.png)

*Left: disparity against depth, which falls as the reciprocal of Z. Right: the depth step produced by a one-pixel disparity error, which grows with the square of Z. The dots mark depths of 1, 2, 3 and 4 meters.*

**Depth from focus.** Depth from focus uses a single camera. A lens focuses at one distance, and a point at another distance produces a blur circle whose diameter grows with its distance from the focal plane. Sweeping the focus and recording, for each region, the setting at which it is sharpest recovers depth. The method is slow, and it is weak on untextured regions, which look sharp at every setting.

### Active sensing and time of flight

**Time of flight.** A signal sent into the scene and returned after a time \\( t \\) has traveled to the surface and back. For a propagation speed \\( v \\), the range is

\\[
d = \frac{v t}{2}\\]

Ultrasonic range finders use the speed of sound, and cheap sonar chips, first built for focusing cameras, became common enough for robots. Light is too fast for simple timing at short range, so practical laser sensors measure phase shifts or very short pulses. A single laser beam gives one slice of depth. A scanner that tilts, or rotates, sweeps the slice through space and builds a three-dimensional image.

### Structured light and the speckle method

**Structured light.** Structured light replaces one camera of a stereo pair with a projector. The projector sends a known pattern, and the camera records where each element of the pattern lands. The projector's plane through each stripe is known, so triangulation can be computed. Write the stripe's plane as \\( \mathbf{n}^\top \mathbf{X} = c \\), and the camera ray through an image point as \\( \mathbf{X} = s \mathbf{r} \\), where \\( \mathbf{r} \\) is the ray direction and \\( s \\) is the unknown distance along it. Substituting gives

\\[
s = \frac{c}{\mathbf{n}^\top \mathbf{r}}\\]

so each illuminated pixel fixes a three-dimensional point. A surface that bends toward the projector bends the stripe in the camera image, and the bend encodes the shape. When many stripes are projected at once, the identification of each stripe with its plane is the hard part, and colored stripes or a sequence of patterns resolve it.

**Speckle matching.** The Kinect sensor projects a pseudo-random pattern of infrared dots instead of stripes. Because the projector and camera have a fixed relation, epipolar geometry still applies. A dot's position in the projector image constrains its image in the camera to a line, and its position along that line depends on depth, so the search is one-dimensional. The pattern is designed so that each small patch of dots is distinct, and a patch matches at one position along the line. The match is scored by normalized correlation. For two patches \\( P \\) and \\( Q \\) of pixel values, with means \\( \bar P \\) and \\( \bar Q \\), the score is

\\[
\rho = \frac{\sum (P - \bar P)(Q - \bar Q)}{\sqrt{\sum (P - \bar P)^2 \sum (Q - \bar Q)^2}}\\]

where the sums run over the patch. The score is 1 for a perfect match and is unchanged by a change of gain or offset in brightness, which matters because the projected dots fade with distance.

A procedure of this kind is straightforward. Detect the dots, pick a dot without a depth, search along its epipolar line for the best correlation, and accept the match if it is strong enough. Then grow the match to neighboring dots by searching near the offset of the matched neighbor, which is much faster than a fresh search each time. The exact procedure of any commercial sensor is not public, so this is a description of the general approach. Because projector and camera are separated, some regions seen by the camera are not lit by the projector. Those pixels have no depth and appear as holes.

The infrared pattern is invisible to people and works in dim light. Sunlight floods the sensor with infrared and washes out the pattern, so these sensors work mainly indoors, and two of them pointed at one scene interfere with each other. A different proposal uses a pair of cylindrical lenses with their axes at right angles. Each defocused dot becomes an ellipse whose orientation depends on depth, so the local orientation of blurred dots encodes distance. The idea is elegant but needs very precise optics, and it is probably not the method of the commercial sensor.

### Passive and active sensing compared

Passive stereo works in sunlight and uses the scene as it is, but it needs texture, and its resolution is limited by the camera sensor. Projected light supplies its own texture, works in the dark and avoids confusion from repeated structures, but it fails in bright sunlight. Shiny and specular surfaces defeat both. A mirror returns light in the wrong direction, so the correspondence, or the projected pattern, is never seen on the surface itself.

### Depth images and point clouds

**Depth images.** A depth image stores one depth per pixel in the sensor's own frame. It is dense, since every pixel has a value, and it records free space as well as surfaces, because the ray to each surface is empty up to that point. Depth discontinuities are edges that ordinary image processing can find. Its weakness is that it belongs to one viewpoint, so combining two depth images requires their relative pose.

**Point clouds.** A point cloud converts each depth pixel into a three-dimensional point using the camera model. Clouds from several sensors with known relative poses merge into one coordinate system. Clouds are viewpoint-independent and easier to reason about geometrically, but they are not dense, and they lose free space, since a point records a surface and not the empty rays before it. Their resolution also varies with distance. A pixel's lateral footprint is \\( Z / f \\), which grows linearly with depth, and its depth step grows with \\( Z^2 \\), so the distant parts of a cloud are sparse and coarse.

**Surface normals.** A point cloud can carry surface normals, which describe the local tangent plane. Fit a plane to the neighbors of a point, weighting each neighbor by a Gaussian of its distance, and take the normal as the eigenvector of the weighted covariance matrix with the smallest eigenvalue,

\\[
C = \sum\_i w\_i (p\_i - \bar p)(p\_i - \bar p)^\top\\]

where \\( \bar p \\) is the weighted mean. The normal is the direction in which the neighborhood varies least. A wider weighting gives smoother normals, just as more smoothing gives a steadier image gradient. Normals are less robust than the point positions themselves, so they are estimated with care.

Matching a scene against a model needs descriptors, the three-dimensional counterparts of the image interest points. A point feature histogram describes an interest point by a histogram of geometric relations between the point, its neighbors and their normals, such as angles and distances. A histogram with five bins in each of three dimensions has 125 values, close in size to the 128 values of a SIFT descriptor. Putative matches are then pruned with RANSAC, as in the two-dimensional pipeline. Libraries such as the Point Cloud Library provide these operations, including RANSAC fits of planes and cylinders that turn a cloud into a description of its geometry.

## The eye as a measuring instrument

### The visual field and the chiasm

Each eye sees about 160 degrees horizontally, and the two fields overlap by about 120 degrees, for a combined field of about 200 degrees. Animals whose eyes sit farther to the side see a wider field with less overlap, and so less stereo information. The optic chiasm then reorganizes the signals. Light from the right half of the visual field falls on the left half of each retina, so the left hemisphere receives the entire right visual field from both eyes. Damage to one hemisphere removes the opposite half of the visual field. The patient often does not notice a gap, because the brain does not represent the missing region and tends to fill it in.

### The retina, the optic disc and the blind spot

The lens focuses the image on a nearly spherical retina, and muscles that change the lens shape adjust the focus. The retina is inverted. Its ganglion cells, which produce the spikes that leave the eye, lie nearest the light, and the photoreceptors lie at the back against a black pigment layer that absorbs stray light. The inversion costs some light, because photons pass through the inner layers first, but the pigment reduces scatter inside the eye and sharpens the image.

The axons of the ganglion cells gather at the optic disc and leave the eye through it. The disc has no receptors, which makes a blind spot. It lies about 15 degrees from fixation, on the temporal side of the visual field of each eye. The blind spot is easy to find. With one eye closed, fixate a mark and move a small target slowly into the region where the blind spot lies, and the target vanishes. Retinal blood vessels cast shadows on the receptors, but these shadows are stationary on the retina, and the brain discounts them. Anything stabilized on the retina fades from view, as experiments with stabilized images show.

### Rods, cones and dark adaptation

**Rods and cones.** The retina contains about 120 million rods and roughly six million cones. Rods are far more sensitive and respond to single photons, but they carry no color information and are absent from the fovea. Cones give color and fine detail, and they work at higher light levels.

**Dark adaptation.** Dark adaptation shows the two systems directly. After moving from bright light into darkness, the threshold for a faint light falls in two phases. The cone phase falls quickly and then levels off. At around eight minutes, though the time varies between people, the threshold falls again as the rods take over. A single system with one gradual adaptation curve would not produce this break.

The pupil also adjusts, but its range is limited. Its diameter runs roughly from 2 to 8 millimeters, a factor of about four, so most of the adaptation happens in the retina. The rod's chemistry shows how a single photon can be detected. A photon isomerizes retinal, a vitamin A derivative bound to the protein opsin, and the change starts a cascade that closes sodium channels in the outer segment. The photoreceptor then hyperpolarizes and releases less transmitter. The cascade amplifies one event enough to register.

### The fovea, the periphery and acuity

**The fovea.** The fovea is a central region of only a few degrees, where cones are packed in a nearly hexagonal array, the densest and most regular sampling of the visual field. It has no rods, so its sensitivity to dim light is poor. A simple test shows this. A star too faint to see when looked at directly is visible off to one side, where rods are dense.

The periphery has many rods and fewer, larger cones. Its resolution is low, but it is good at detecting motion. Hold a hand out to the side and wiggle the fingers: they are noticed at once, while fixed fingers cannot be counted. The eyes then move, in rapid saccades, to bring the target onto the fovea. The impression of sharp vision across the whole field is built by the brain from successive fixations and by filling in.

### Dynamic range and center-surround cells

The eye operates across roughly fourteen orders of magnitude of light level when all adaptation states are included. At any one moment, however, it responds over a range of about 100 to 1, perhaps 1000 to 1, while a typical real scene can span 100,000 to 1 from its darkest part to its brightest. Luminance, the quantity involved, is measured in candelas per square meter. Photography shows the problem. An indoor scene exposed for the window is too dark inside, and one exposed for the room blows out the view. The eye sees both at once, because different regions of the retina set their operating points independently.

**Center-surround cells.** Much of this adaptation is carried by the receptive fields of ganglion cells. An on-center cell is excited by light in a central disc and inhibited by light in a surrounding ring, and an off-center cell does the reverse. Such a cell responds to the contrast between a patch and its surround rather than to absolute brightness. A uniform increase in light changes the center and the surround together, and the response changes little.

**The center-surround model.** A simple model is the difference of two Gaussians, a narrow one for the center and a wide one for the surround, each normalized to unit area. The profile integrates to zero:

\\[
D(x) = G(x; \sigma\_c) - G(x; \sigma\_s), \qquad G(x; \sigma) = \frac{1}{\sqrt{2\pi} \sigma} \exp\bigl(-\frac{x^2}{2\sigma^2}\bigr)\\]

Because \\( D \\) integrates to zero, a uniform field, which covers the whole profile, gives no response. For a bright bar of half-width \\( r \\) centered on the receptive field, the response is the integral of \\( D \\) over the bar,

\\[
R(r) = \operatorname{erf}\Bigl(\frac{r}{\sqrt{2}\sigma\_c}\Bigr) - \operatorname{erf}\Bigl(\frac{r}{\sqrt{2}\sigma\_s}\Bigr)\\]

which rises, peaks at

\\[
r\_{\mathrm{peak}} = \sigma\_c \sqrt{\frac{2 \ln(\sigma\_s / \sigma\_c)}{1 - \sigma\_c^2 / \sigma\_s^2}}\\]

and then falls to zero as the bar grows to fill the surround. With \\( \sigma\_s = 2 \sigma\_c \\) the peak lies at \\( r \approx 1.36 \sigma\_c \\), where the response is about 0.32. The figure below plots the profile and the response.

![On-center profile and the response to a bright bar of increasing half-width, from the difference-of-Gaussians model](figures/16-center-surround-response.png)

*Left: the on-center profile, the narrow center minus the wide surround, in units of the center width. Right: the model response to a bright bar of half-width r. The response peaks at about 1.36 center widths and falls to zero for a uniform field, shown by the dashed line.*

Ganglion responses are recorded with a microelectrode placed beside a cell. A cell codes its signal in its firing rate, the number of spikes per second, and spots placed at different positions reveal the receptive field. A bright spot in the center makes an on-center cell fire strongly, while a bright surround with a dark center silences its background firing. Receptive fields come in several sizes, and the visual system is tuned more strongly to some sizes than to others.

### Contrast sensitivity

**Contrast sensitivity.** Contrast sensitivity is measured with sinusoidal gratings, whose luminance varies as \\( \bar L (1 + C \cos(2\pi f x)) \\). Here \\( \bar L \\) is the mean luminance, \\( C \\) is the Michelson contrast, and \\( f \\) is the spatial frequency in cycles per degree. The threshold contrast \\( C\_t(f) \\) is the smallest \\( C \\) at which the grating is seen, and the contrast sensitivity is its reciprocal,

\\[
\operatorname{CSF}(f) = \frac{1}{C\_t(f)}\\]

The figure below is a grating chart of the kind used for screening. Frequency increases to the right and contrast increases downward. To read it, find the lowest row at which each column is still visible. The boundary of visibility is the sensitivity curve, which peaks at a few cycles per degree and falls at both coarse and fine scales. Human and macaque curves have similar shapes at several luminance levels, which is why primate experiments are informative about human vision.

![Sinusoidal grating chart with spatial frequency increasing to the right and contrast increasing downward](figures/16-contrast-grating-chart.png)

*Each patch is a sinusoidal grating two degrees across. Columns increase in spatial frequency from 0.5 to 16 cycles per degree, and rows increase in Michelson contrast from 1 percent to 32 percent. The lowest visible row in each column is the threshold contrast, and its reciprocal is the sensitivity at that frequency.*

## Vision in the cortex

### The lateral geniculate nucleus

**The LGN.** The lateral geniculate nucleus (LGN) is part of the thalamus, and stained sections show six layers. Layers 1 and 2 are magnocellular, with large cells that respond quickly and are sensitive to motion and coarse structure. Layers 3 to 6 are parvocellular, with small cells that carry fine detail and color. The layers keep the two eyes separate. Layers 1, 4 and 6 receive input from the eye on the opposite side of the head, the contralateral eye, and layers 2, 3 and 5 receive input from the eye on the same side, the ipsilateral eye. The figure below gives this assignment for the left LGN, which receives the right visual field.

![Six layers of the left lateral geniculate nucleus, labeled by eye of origin](figures/16-lgn-layers-and-eyes.png)

*Schematic of the left LGN, with layer 1 at the top. Blue layers, 1, 4 and 6, receive input from the right eye, which is contralateral to this nucleus. Orange layers, 2, 3 and 5, receive input from the left eye, which is ipsilateral. Layers 1 and 2 are magnocellular, and layers 3 to 6 are parvocellular.*

The two eye signals are combined in the cortex, which is where binocular disparity becomes usable for stereo. A subcortical route, which includes the superior colliculus, handles rapid eye movements and responds well to motion in the periphery. It is simpler than the cortical pathway, and it is only part of the story.

### Single cells in V1

The primary visual cortex, V1, is the first cortical stage. Recordings from single cells in trained monkeys, which attend to a spot and are rewarded for detecting a change there, show that V1 cells are selective for orientation. A cell may respond little to a horizontal bar, little to one at 45 degrees, and strongly to a vertical bar. Many cells are also selective for direction of motion: a slightly tilted bar moving up gives a small response, a bar at 45 degrees moving up gives many spikes, and the same bar moving down gives fewer spikes than at rest.

Maps of preference across the cortex show that cells with the same orientation preference cluster into regions. Each small region, called a hypercolumn, contains the full set of orientations and directions for one part of the visual field. Orientation selectivity resembles the oriented edge filters of the earlier chapters, and it is tempting to call V1 an edge detector. That is an oversimplification. V1 cells also respond to direction, to color and to binocular disparity, and each is tuned to a band of sizes and positions that a single filter does not capture.

### Beyond V1: V2 and inferotemporal cortex

Cells in V2 respond to textures, contours and combinations of edges, and their responses are harder to explain in terms of simple features. Further along the ventral route, cells in the inferotemporal cortex respond to whole objects. Some respond strongly to line drawings of a hand, front or back and at several sizes, but not to a spoked figure that does not look like a hand. Such a cell is not a grandmother cell signaling one concept, and a one-to-one code of concepts would be a poor design. The example does show that processing has moved from local features to combinations that correspond to shapes.

The contrast between V1 and inferotemporal cortex is clearest with two silhouettes, a rhinoceros and a lion, of similar size and placement. Early cells respond to them similarly, because the silhouettes overlap in position and in edge orientation. In inferotemporal cortex, one group of cells responds to the rhinoceros and not to the lion. Another responds to a lion in a line drawing and in a smaller filled silhouette, which look different as pictures but show the same kind of animal. At this stage the representation follows the identity of the object rather than the similarity of the picture.

### Faces, fMRI and the human cortex

Single-cell recording is not possible in people, so the human cortex is studied with functional MRI. Magnetic resonance images the nuclear spins of hydrogen, and the functional signal depends on the blood-oxygen-level-dependent (BOLD) effect. Deoxygenated hemoglobin is paramagnetic, so the local changes in blood oxygenation that follow neural activity change the signal, and no injected dye is needed. Activity is reported as a difference from a background condition and shown as a colored overlay on a reconstructed brain.

One well-studied region is the fusiform face area. It responds more strongly to faces than to other objects matched for location, size and intensity, although how specific it is remains debated. Face responses appear early in life. In preferential-looking tests, an infant looks longer at a face-like pattern than at a blank or at a scrambled version of the same parts. Cells in the monkey cortex also respond to faces and not to hands or fruit, so face selectivity has a counterpart in the animal experiments.

### Two pathways

**Two pathways.** Visual information leaves V1 along two broad routes. The ventral route runs through V2 and V4 to the inferotemporal cortex and supports recognition of what is there. The dorsal route runs through V3 to the motion area V5, also called MT, and on into the parietal cortex, which supports where things are and how to act on them. The routes are connected at every level, and the division is a tendency rather than a wall.

Damage can separate the functions. A well-known patient lost the ability to perceive motion after damage to the motion area. Moving objects looked like a sequence of still images. A car was seen at one place and then, a moment later, at another, with no sense of movement between, which made crossing a road dangerous. The same patient recognized cars, cups and toothpaste without difficulty, so the recognition route was intact. The condition is called akinetopsia.

## Summary

- Depth comes from a second view, with disparity \\( d = f B / Z \\), from focus, from time of flight \\( d = v t / 2 \\), or from a projected pattern.
- Depth resolution falls as \\( Z^2 \\) with distance, and point clouds sample surfaces with a spacing that grows with distance.
- Structured light intersects a camera ray with a known plane, and the speckle method matches a known pattern along an epipolar line by normalized correlation.
- The visual field overlaps and crosses at the chiasm. The retina is inverted, and the blind spot is filled in by the brain.
- Rods serve dim light and cones serve color and detail. Dark adaptation has two phases, with a break at about eight minutes.
- Ganglion cells compare a center with its surround, so a difference-of-Gaussians response vanishes for a uniform field.
- Contrast sensitivity is the reciprocal of threshold contrast, and it peaks at a few cycles per degree.
- The LGN has six layers, with magnocellular and parvocellular types and an eye assignment. V1 cells are selective for orientation and direction, inferotemporal cells respond to object identity, and the ventral and dorsal pathways divide recognition from motion and action.

## See Also

- [Cameras, Perspective and Stereo](04-cameras-perspective-and-stereo.md), for the projection and epipolar geometry behind stereo and structured light.
- [Photometry and Shape from Shading](09-photometry-and-shape-from-shading.md), for shape recovered from shading and photometric stereo, another way to measure surfaces.
- [Color, Segmentation and Binary Morphology](15-color-segmentation-and-morphology.md), for the cone-based account of color and the segmentation methods that follow it.
