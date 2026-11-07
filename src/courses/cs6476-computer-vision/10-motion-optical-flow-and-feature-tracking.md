# Motion, Optical Flow and Feature Tracking

A still image cannot show motion, but video shows it constantly, and the motion of objects, of the camera and of the scene carries information about structure and about what is moving. This chapter develops the tools for measuring image motion. It starts with the brightness constancy constraint and the aperture problem it runs into, then covers the global and local solutions for dense flow, coarse-to-fine estimation for large motions, parametric motion models, and finally tracking over time.

## Motion in Video

A video is a sampled function of space and time, \\(I(x, y, t)\\). Frames arrive at a regular rate, commonly 24, 30 or 60 per second, and consecutive frames usually differ only slightly. Space and time are not alike, though. Moving across a checked shirt, the intensity changes within a few pixels. If it changed that fast over time, the video would flicker. Motion estimation depends on the slow change of appearance over time.

Several tasks use motion directly. With a static camera, background subtraction separates a moving foreground from a fixed background. Shot-boundary detection flags the abrupt change of content at a cut between camera shots. Motion segmentation groups pixels that move coherently. Consider a snake and a mongoose in a single still picture. Their colours resemble the background, so no spatial boundary separates them. Their motions are coherent and different from each other, and motion is what separates them.

Human perception is the clearest evidence that motion can be inferred from sparse information. Gestalt psychology described grouping rules that apply to motion as well as to static patterns: elements close together, elements of similar colour or shape, and elements that move in the same way, which is the principle of common fate. Common fate can work alone. Two random-dot frames shown one after the other look like noise individually, but if only a square region moves between them, viewers see a square moving back and forth, with a sharp edge that exists in neither frame. Apparent motion also has two regimes. A point displaced a short distance is seen to move continuously through the intermediate positions. A point displaced a long distance is seen to disappear and reappear elsewhere. A set of dots with little static structure can be read as a walking person once the dots move, because the viewer assembles the figure from their coherent motion. The computational goal is to recover the motion field that such displays make visible.

## Optical Flow and Brightness Constancy

**Definition (optical flow).** The optical flow is the apparent motion of brightness patterns between two frames, written as a vector field \\((u, v)\\) that assigns a displacement to each pixel. The flow is not always the physical motion of the scene. It is what the image shows, and the two differ when lighting changes or when a moving surface has no texture.

Optical flow can only be measured where there is contrast. A turntable carrying a striped, patterned object shows apparent motion arrows on the pattern, but none on the blank part of the turntable, even though the blank part rotates just as fast. Without texture, the image gives no evidence of motion.

The estimation problem is to find, for each pixel, a displacement \\((u, v)\\) such that the point at \\((x, y)\\) in frame \\(t\\) reappears at \\((x + u, y + v)\\) in frame \\(t + 1\\). Two assumptions make this tractable.

1. **Brightness constancy.** A point keeps its brightness as it moves: \\(I(x, y, t) = I(x + u, y + v, t + 1)\\).
2. **Small motion.** The displacement is small enough that the right-hand side can be linearized with a first-order Taylor expansion:
\\[
I(x + u, y + v, t + 1) \approx I(x, y, t+1) + u\\, I\_x + v\\, I\_y ,\\]
where \\(I\_x\\) and \\(I\_y\\) are the spatial partial derivatives of the image.

Substituting the expansion into the constancy assumption and defining the temporal derivative \\(I\_t = I(x, y, t+1) - I(x, y, t)\\) gives the **brightness constancy constraint equation**:
\\[
I\_x u + I\_y v + I\_t = 0 .\\]
In vector form, the image gradient \\(\nabla I = (I\_x, I\_y)\\) dotted with the flow equals minus the temporal change. The approximation becomes exact as the motion tends to zero, which is why the choice of frame at which the derivatives are taken matters little.

The constraint is one equation in two unknowns at every pixel. The problem is under-determined, and the next section shows the geometric reason.

## The Aperture Problem

For a single pixel, the constraint \\(I\_x u + I\_y v = -I\_t\\) defines a line in the \\((u, v)\\) plane, perpendicular to the gradient. Every flow vector on that line explains the observed brightness change equally well. The component of the flow along the gradient, called the normal flow, is determined. The component along the edge is not, because sliding a patch along an edge leaves its appearance unchanged.

The name comes from viewing a moving corner through a small aperture. A moving corner viewed through a small circular window can appear to move in a different direction from its true motion, because the window shows only straight edge segments, and the motion along an edge cannot be read from inside a small window.

A related illusion is the barber pole. Its stripes appear to move upward while the pole spins. The aperture effect explains part of this, because the stripes' gradients are nearly perpendicular to the pole's axis and the motion along the pole is ambiguous locally. The full explanation also depends on how the visual system integrates normal flow along the extent of the pattern, and that integration is a further constraint.

Figure 1 shows the constraint lines for a single gradient and for three gradients in one window.

![Constraint lines in the flow plane: one gradient gives one line of consistent flows, and three gradients with different directions meet at a single flow](figures/10-aperture-constraint-lines.png)

*How to read it: each line is the set of flow vectors consistent with one pixel's gradient, and its arrow points along that gradient. In the left panel one line leaves the flow along it undetermined; the dots mark three equally good flows. In the right panel three lines with different directions meet at one point, which is the true flow marked by the star.*

The aperture problem shows that more constraints are needed. There are two broad ways to supply them. A global method assumes that the flow varies smoothly over the whole image and solves for all pixels at once. A local method assumes that the flow is nearly constant in a small window around each pixel and solves a least-squares problem there. The next two sections develop both.

## Global Smoothness: Horn-Schunck Flow

The global method chooses the flow field that minimizes a combined error,
\\[
E = E\_s + \lambda E\_c ,\\]
with two terms. The constraint error sums the squared violation of the brightness constancy equation over the image:
\\[
E\_c = \sum \left( I\_x u + I\_y v + I\_t \right)^2 .\\]
The smoothness error penalizes spatial variation of the flow:
\\[
E\_s = \sum \left( u\_x^2 + u\_y^2 + v\_x^2 + v\_y^2 \right) .\\]
The smoothness term is zero only when the flow is constant over the image, so it prefers fields in which neighbouring pixels move together. The weight \\(\lambda\\) expresses confidence in the data. A large \\(\lambda\\) makes the solution obey brightness constancy closely, and a small \\(\lambda\\) lets smoothness dominate. The same balance is often written with the smoothness weight \\(\alpha^2 = 1/\lambda\\) applied to the smoothness term and no weight on the data term, which is the form in the original Horn-Schunck paper.

Minimizing the error leads to the Euler-Lagrange equations \\(I\_x (I\_x u + I\_y v + I\_t) = \alpha^2 \nabla^2 u\\) and the matching equation for \\(v\\). Replacing the Laplacian by the difference between the average \\(\bar{u}\\) of the neighbouring pixels and the pixel itself, up to a constant factor that is absorbed into \\(\alpha^2\\), gives an iterative update that is simple to implement:
\\[
u^{k+1} = \bar{u}^{k} - \frac{I\_x \left( I\_x \bar{u}^{k} + I\_y \bar{v}^{k} + I\_t \right)}{\alpha^2 + I\_x^2 + I\_y^2} ,\\]
with a similar update for \\(v\\). Each step moves the flow toward the local average and then corrects it along the gradient by the amount that reduces the constraint violation. Iterating until the field stops changing gives a dense solution.

The global approach fills in flow where there is no texture, because smoothness propagates information from the textured regions. Its weakness is at motion boundaries. The smoothness term pulls the flow across a boundary between two moving objects, and the result blurs the boundary.

## Local Least Squares: Lucas-Kanade

The local method assumes that the flow is constant within a small window, for example \\(5 \times 5\\) pixels. Each of the 25 pixels then contributes one brightness constancy equation, and all of them share the same two unknowns \\((u, v)\\). The system is overdetermined and is written as \\(A\mathbf{d} = \mathbf{b}\\), where the rows of \\(A\\) are the gradients \\((I\_x, I\_y)\\) at the pixels, \\(\mathbf{d} = (u, v)^{\mathsf T}\\), and \\(\mathbf{b}\\) holds the negative temporal derivatives \\(-I\_t\\). Its least-squares solution comes from the normal equations, \\((A^{\mathsf T} A)\mathbf{d} = A^{\mathsf T} \mathbf{b}\\). Written out with sums over the window,
\\[
\begin{bmatrix} \sum I\_x^2 & \sum I\_x I\_y \\\\ \sum I\_x I\_y & \sum I\_y^2 \end{bmatrix} \begin{bmatrix} u \\\\ v \end{bmatrix} = -\begin{bmatrix} \sum I\_x I\_t \\\\ \sum I\_y I\_t \end{bmatrix} .\\]
The minus sign comes from \\(\mathbf{b} = -I\_t\\). The sums run over the window, and the \\(2 \times 2\\) matrix is inverted to give \\(\mathbf{d}\\).

Geometrically, each pixel in the window defines a line of acceptable flows, as in Figure 1. When the window contains gradients pointing in different directions, the lines cross at a single point, and that point is the least-squares flow. The solution exists only if the gradient directions vary across the window.

### When the Flow Can Be Solved

The matrix \\(A^{\mathsf T} A\\) is the second-moment matrix that also appears in the Harris corner detector. Its eigenvalues \\(\lambda\_1 \ge \lambda\_2\\) classify the window.

- If both eigenvalues are small, the window is flat. No flow can be recovered.
- If one eigenvalue is large and the other is near zero, the window contains a single edge. Only the normal flow is determined, and the aperture problem remains.
- If both eigenvalues are large and of comparable size, the window contains a corner or well-textured structure. The flow can be estimated reliably.

Figure 2 applies this classification to three synthetic \\(21 \times 21\\) patches, computing \\(A^{\mathsf T} A\\) over the \\(5 \times 5\\) window centred on the point of interest.

![Three patches with the 5 by 5 window and gradient arrows, and bar charts of the two eigenvalues of the window matrix](figures/10-eigenvalue-patches.png)

*How to read it: the top row shows each patch with its window in orange and the image gradients as blue arrows. The bottom row shows the eigenvalues of the window matrix. The flat patch has two tiny eigenvalues, so it cannot be tracked. The straight edge has one large eigenvalue and one zero, so only the normal flow is known. The corner has two large eigenvalues, so both components of the flow are determined.*

**Worked example.** For the edge patch, the window matrix is \\(\begin{bmatrix} 2.5 & 0 \\\\ 0 & 0 \end{bmatrix}\\): the gradient is horizontal everywhere, so the vertical flow is unconstrained. For the corner patch the matrix is \\(\begin{bmatrix} 1.5 & 0.25 \\\\ 0.25 & 1.5 \end{bmatrix}\\), with eigenvalues 1.75 and 1.25. The flat patch, with small noise, gives eigenvalues of about 0.0023 and 0.0014.

Colour images seem to offer more equations, since a \\(5 \times 5\\) window with three channels has 75 rows instead of 25. The extra rows add little information. The channels of a natural image are strongly correlated, so an edge in one channel usually appears in the others with the same gradient direction. The extra equations are then nearly copies of the first ones, and the aperture problem is not reduced.

### Accuracy and Iterative Refinement

The Lucas-Kanade solution depends on the linearization in the Taylor expansion, and the linearization fails for two reasons. The motion may be large, so the expansion is inaccurate. The image may also be curved within the window, so a first-order model is only approximate. The second problem can be reduced by iterating. The refinement proceeds as follows.

1. Solve the linear system at every pixel to get a first estimate of the flow field.
2. Warp the second frame back toward the first using the current flow, so that the warped image should be close to the first frame. Use backward warping so that no holes appear in the warped image.
3. Solve the same least-squares problem between the first frame and the warped frame. The remaining motion is small, so the linearization holds better, and the solution is an increment.
4. Add the increment to the accumulated flow.
5. Repeat until the flow stops changing.

The refinement improves the estimate when the motion is moderate. It cannot rescue large motions, because the first linearization is already too far off. That problem needs a coarse-to-fine strategy.

## Coarse-to-Fine Estimation

The most serious limitation of the local method is large motion. Figure 3 illustrates it with a smooth one-dimensional signal. A Gaussian-bump pattern is shifted by a known number of pixels, and the shift is estimated from the brightness change with the linearized constraint, using the central part of the signal as the window. The results, reported in the text below, show three behaviours.

- A single linearized step underestimates the shift. The estimate peaks near 4 pixels and falls after that, reaching negative values for shifts of 9 pixels and more.
- Iterative warping at full resolution is accurate for shifts up to 8 pixels. At 9 pixels the refinement jumps to a wrong answer and does not recover.
- A three-level coarse-to-fine estimate recovers every shift from 0 to 14 pixels to within the displayed precision.

![Left: a pattern and the same pattern shifted by eight pixels. Right: estimated shift against true shift for one-step and warped single-scale Lucas-Kanade and for a three-level coarse-to-fine estimate](figures/10-pyramid-lucas-kanade-1d.png)

*How to read it: the left panel shows the pattern at time t (dashed) and at time t plus one (solid), shifted by eight pixels. The right panel plots estimated against true shift. The dotted diagonal is the correct answer. The single-step estimate (pale) departs from the diagonal beyond about 2 pixels, the warped single-scale estimate (medium) fails beyond 8 pixels, and the coarse-to-fine estimate (dark) follows the diagonal across the whole range.*

The principle is simple. When the image is halved in each direction, a motion of \\(d\\) pixels becomes \\(d/2\\) pixels. A 7-pixel motion at full resolution is 3.5 pixels at half resolution, 1.75 at a quarter, and less than 1 pixel at one-eighth, where the linearization is accurate. Estimation therefore starts at the coarsest level, where the motion is small, and each finer level refines the estimate from the level above.

### Pyramids and Aliasing

A pyramid is a stack of images at successively coarser resolutions. Sub-sampling an image by keeping every other pixel without filtering causes aliasing: high frequencies fold down into low ones, and the reduced image looks wrong when enlarged. The remedy is to blur before sub-sampling, so that the reduced image represents only the frequencies it can hold. The frequency-domain reasons for this are developed in [Frequency Domain and Aliasing](03-frequency-domain-and-aliasing.md). Repeated blur-and-subsample steps build a Gaussian pyramid.

### Reduce and Expand

The reduce operator builds the next coarser level \\(G\_{k+1}\\) from \\(G\_k\\) with a separable five-tap filter \\(\frac{1}{16}(1, 4, 6, 4, 1)\\), applied along rows and then along columns, and keeps every other sample. The expand operator goes the other way. It inserts zeros between the coarse samples and convolves with twice the filter, \\(\frac{1}{8}(1, 4, 6, 4, 1)\\). Two kinds of fine pixel result.

- A fine pixel directly under a coarse sample collects that sample with weight \\(3/4\\) and its two coarse neighbours with weight \\(1/8\\) each. The weights are \\((1/8, 3/4, 1/8)\\).
- A fine pixel between two coarse samples collects only its two immediate neighbours, each with weight \\(1/2\\). The weights are \\((1/2, 1/2)\\), so the value is the average of the two.

The Laplacian pyramid stores the detail that the expansion cannot reproduce. Its levels are
\\[
L\_k = G\_k - \operatorname{expand}(G\_{k+1}) .\\]
Starting from the coarsest Gaussian level and adding back each Laplacian level in turn reconstructs the original image exactly. Each Laplacian level is a band-pass image that keeps the detail at one scale. Blending two images through their Laplacian pyramids, with a smooth mask, gives seamless composites: the low frequencies blend over a wide region and the high frequencies over a narrow one. The same construction is the basis of coarse-to-fine motion estimation.

### Hierarchical Lucas-Kanade

Hierarchical Lucas-Kanade runs the local estimate on each level of the pyramid, from coarsest to finest. Let \\(d\_k\\) be the flow at level \\(k\\), and start with zero flow at the coarsest level.

1. Predict the flow at level \\(k\\) by doubling and expanding the flow from level \\(k+1\\): \\(d^{\text{pred}}\_k = 2\\, \operatorname{expand}(d\_{k+1})\\). The factor two is needed because pixel displacements double when the resolution doubles.
2. Warp the frame at time \\(t+1\\) at level \\(k\\) by the predicted flow, so that it should match the frame at time \\(t\\).
3. Run Lucas-Kanade between the frame at time \\(t\\) and the warped frame to estimate a small correction \\(\delta d\_k\\).
4. Set \\(d\_k = d^{\text{pred}}\_k + \delta d\_k\\), and move to the next finer level.

On the tree sequence used as a standard test, the single-scale method gives a good flow for the background, where motion is small, but the flow on the tree is wrong, because the tree moves several pixels between frames. With the pyramid, the tree receives a much better flow. Some errors remain at occlusion boundaries, where a pixel is visible in one frame and hidden in the other. No brightness-based method can assign a flow to a pixel that has no counterpart, so these regions need separate treatment.

Sparse versions apply the same local estimate only at selected points, usually corners that pass the eigenvalue test. The Shi-Tomasi tracker, discussed below, is the standard example. A note of caution: current documentation for the pyramidal Lucas-Kanade routine in common libraries takes a list of points and returns their tracked positions, which is a sparse interface. Dense flow comes from separate functions. Code written against an older interface should be checked against the documentation of the version in use.

## Parametric Motion Models

When the scene or the camera motion is constrained, the flow of a region can be described by a few parameters rather than by a separate vector at each pixel. The standard models are the same planar transformations used for homographies and mosaics.

- **Translation** has two parameters, shifting every point by the same vector. One point correspondence determines it.
- **Similarity** adds rotation and uniform scale, four parameters in all. Two point correspondences determine it.
- **Affine** adds shear and non-uniform stretch, six parameters, and preserves parallel lines. Three point correspondences determine it.
- **Homography** is the full projective map, with eight parameters after the overall scale is fixed. It needs four point correspondences and does not preserve parallel lines.

Each point correspondence gives two equations, one per coordinate, which is why the number of points is half the number of parameters. Figure 4 applies the four models to the same grid.

![Four motion models applied to the same grid: translation, similarity, affine and homography, with parameter counts in the titles](figures/10-motion-models-grid.png)

*How to read it: the dashed grey grid is the original, and the blue grid is the same grid under each model. Translation moves the grid, similarity rotates and scales it, and affine maps squares to parallelograms. Under the homography, the lines that were parallel converge, which affine maps never do.*

Several situations give exact or useful models. A camera that rotates about its centre, with no translation, induces a homography for any scene, because the depth never enters. A planar surface induces a homography for any camera motion. A distant plane has nearly constant depth relative to the camera, so its flow is approximately affine. A forward-moving camera produces an expanding flow centred on the direction of motion, called the focus of expansion, and a region at a different depth or moving on its own has its own homography. Cutting an image into regions, each with its own model, is therefore a practical way to describe its motion.

### Rigid Motion and the Role of Depth

The general case starts from rigid motion. Let the camera translate with velocity \\(\mathbf{T} = (T\_X, T\_Y, T\_Z)\\) and rotate with angular velocity \\(\boldsymbol{\omega} = (\omega\_X, \omega\_Y, \omega\_Z)\\) in a static scene. A scene point at \\(\mathbf{R} = (X, Y, Z)\\) in the camera frame then moves relative to the camera with velocity
\\[
\mathbf{V} = -(\boldsymbol{\omega} \times \mathbf{R} + \mathbf{T}) .\\]
Use the pinhole projection \\(x = fX/Z\\) and \\(y = fY/Z\\). Differentiating with the quotient rule gives the image velocity \\(u = dx/dt = (f V\_X - x V\_Z)/Z\\), and similarly for \\(v\\). Substituting the components of \\(\mathbf{V}\\), using \\(X/Z = x/f\\) and \\(Y/Z = y/f\\), and collecting the terms gives
\\[
u = \frac{x\\, T\_Z - f\\, T\_X}{Z} + \frac{xy}{f}\\,\omega\_X - \left(f + \frac{x^2}{f}\right)\omega\_Y + y\\, \omega\_Z ,\\]
\\[
v = \frac{y\\, T\_Z - f\\, T\_Y}{Z} + \left(f + \frac{y^2}{f}\right)\omega\_X - \frac{xy}{f}\\,\omega\_Y - x\\, \omega\_Z .\\]
The image velocity is a sum of a translational term divided by depth and a rotational term that contains no depth at all. The translational part is what gives motion parallax. Stepping sideways, nearby objects move far across the field of view and distant objects barely move, because their depth \\(Z\\) is large. Rotation moves the image in the same way at every depth, and that is why a pure rotation can be recovered from the image without knowing the scene. This fact underlies the construction of panoramas from rotating cameras, which need no depth to align the frames.

### Affine Flow in the Brightness Constancy Equation

Parametric models can be built directly into the local estimate. Suppose the flow over a window is affine, \\(u = a\_1 + a\_2 x + a\_3 y\\) and \\(v = a\_4 + a\_5 x + a\_6 y\\). Substituting into the brightness constancy equation gives
\\[
I\_x (a\_1 + a\_2 x + a\_3 y) + I\_y (a\_4 + a\_5 x + a\_6 y) + I\_t = 0 ,\\]
which is linear in the six parameters. Each pixel gives one equation, and least squares over the window solves for the parameters. Instead of estimating a flow vector at each pixel, the method estimates the parameters that describe how the whole region moves. Because the affine model can represent rotation and deformation within a region, the windows can be larger than in the constant-flow version, which is valid only when the motion really is constant over the window.

### Layered Motion

Real images often contain several motions at once, such as a foreground object moving across a background. A layered approach finds the regions first. It computes local flow estimates everywhere, looks for abrupt jumps in the flow to locate boundaries, breaks the field into segments at those jumps, and groups segments that share a single affine motion. Each group is then a layer with its own motion model.

In one dimension, the flow is a function of position. The true flow has a foreground segment with one linear velocity profile and a background segment with another. The local estimates jump at the boundary between them, and the segments are fitted with separate lines. The method is considerably more involved in two dimensions. The clustering must decide where to break the flow, because too many breaks split one object into pieces and too few merge separate objects. On a standard video of a flowerbed with a house and trees behind it, the segmentation separates the flowerbed plane, the house and its surroundings, and the tree in the foreground, each with its own motion.
## Tracking Over Time

The motion estimators above work between pairs of frames. Tracking follows an object or a point through a sequence. The simplest approach chains pairwise flow: estimate the motion from frame 1 to 2, from 2 to 3, and so on, and link the results. This runs into four difficulties.

- **Flow is hard to compute everywhere.** Points without texture cannot be followed, so the tracker must choose points where the eigenvalue test is satisfied.
- **Displacements can be large.** Between frames an object may move far, so the search must be wide, or the motion must be predicted.
- **Drift accumulates.** Each pairwise estimate has a small error, and the errors add up until the tracker follows something else.
- **Occlusion and disocclusion.** An object can pass behind another and reappear. The tracker must decide whether the reappearing object is the one it lost or a new one.

### The Shi-Tomasi Feature Tracker

The Shi-Tomasi tracker is the simplest practical answer to the first problem. Its features are the corners selected by the eigenvalue test of the second-moment matrix, so only points where the flow is well determined are tracked. From frame to frame, each feature is followed by a translation-only Lucas-Kanade estimate in a small patch. Tracking a patch by translation alone is reliable over short intervals, because the patch is small. To catch the errors that accumulate, the tracker fits an affine warp between the patch in the first frame and the patch in the current frame, and it measures how different the two patches remain after the warp. Features whose dissimilarity exceeds a threshold are dropped. The surviving features are the ones whose appearance is consistent with an affine motion, so they tend to belong to one planar surface.

In a sequence where a camera approaches a speed-limit sign, the sign moves across the image and grows. Its points lie on a plane at moderate distance, so they follow one affine transformation, and the tracker follows the sign through the sequence.

### Tracking with Dynamics

For large displacements, the local estimate is not enough, and matching descriptors across the whole image is too expensive to repeat in every frame. Tracking uses a model of the object's motion, which the detection-only approach does not.

The tracking loop has four steps. First, predict where the object will be in the next frame, using a model of velocity and, if needed, acceleration. Second, search only near the predicted location, which makes the search cheap and reduces the chance of confusing the object with a similar one. Third, combine the prediction with the measurement, so that a noisy detection is moderated by what the motion model expects. Fourth, update the motion model with the combined estimate, and repeat.

Detection and tracking differ in this use of dynamics. Consider a person walking across twenty frames. A detector that runs independently on each frame produces twenty separate decisions, each of which can fail on its own. A tracker predicts the person's position from the estimated velocity, detects near that position, improves the position estimate by combining the detection with the prediction, updates the velocity, and predicts again. A prior about typical motion, such as people on a sidewalk moving in one direction, helps the prediction when the velocity has not yet been estimated.

Tracking rests on two assumptions. Motion is continuous: objects do not disappear at one place and reappear instantly at another. The same expectation appears in infants' understanding of hidden objects, which is why a sudden change in the object behind a screen is surprising. The camera also moves gradually, so that the relation between the camera and the scene changes smoothly. When these hold, the motion model predicts well, and the measurements refine the prediction.

Tracking is a problem of state estimation as much as of vision. The state is the position and velocity of the object, the model predicts how the state evolves, and the measurements correct it. The formal treatment of this loop, with Kalman filters and particle filters, is the subject of [Tracking as Inference: Kalman and Particle Filters](11-tracking-kalman-and-particle-filters.md).

## Summary

- Video is a function \\(I(x, y, t)\\) that changes slowly in time, and motion estimation exploits that slow change. Human perception of motion, including apparent motion and common fate, shows that motion can be inferred from sparse evidence.
- The brightness constancy equation \\(I\_x u + I\_y v + I\_t = 0\\) is one equation per pixel in two unknowns. A single pixel determines only the normal flow, which is the aperture problem.
- The global Horn-Schunck method adds a smoothness term and solves for all pixels iteratively. It fills in textureless regions but blurs motion boundaries.
- The local Lucas-Kanade method assumes constant flow in a window. The normal equations \\((A^{\mathsf T} A)\mathbf{d} = A^{\mathsf T}\mathbf{b}\\) with \\(\mathbf{b} = -I\_t\\) are solvable where the eigenvalues of \\(A^{\mathsf T} A\\) are both large and comparable, which is where corners and texture lie.
- The linearization limits Lucas-Kanade to small motions. Warping and iterative refinement help moderate motions, and coarse-to-fine estimation on Gaussian and Laplacian pyramids extends the method to large ones. Pyramids must be built with blurring before sub-sampling.
- Expansion from a coarse level uses the weights \\((1/8, 3/4, 1/8)\\) under coarse samples and \\((1/2, 1/2)\\) between them.
- Parametric motion models (translation, similarity, affine and homography) describe the flow of a region with few parameters. Rigid camera motion gives an image flow whose depth dependence appears only in the translational term.
- Tracking chains flow or matches over time. It is made reliable by prediction from a motion model, which restricts the search and smooths the estimates.

## See Also

- [Templates, Edges and the Hough Transform](02-templates-edges-and-hough-transform.md): the derivative filters used to estimate \\(I\_x\\) and \\(I\_y\\), and the edge structure behind the aperture problem.
- [Frequency Domain and Aliasing](03-frequency-domain-and-aliasing.md): why pyramids must blur before sub-sampling.
- [Homographies and Two-View Geometry](06-homographies-and-two-view-geometry.md): the homography and the other planar transformations used as motion models.
- [Descriptors, Matching and Robust Fitting](08-descriptors-matching-and-robust-fitting.md): feature matching for displacements too large for the local estimate.
- [Tracking as Inference: Kalman and Particle Filters](11-tracking-kalman-and-particle-filters.md): the probabilistic formulation of the predict and update loop.
