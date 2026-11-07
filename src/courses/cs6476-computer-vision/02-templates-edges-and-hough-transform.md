# Templates, Edges and the Hough Transform

Filters can do more than smooth. A filter shaped like the pattern being sought becomes a detector for that pattern, a derivative filter marks where brightness changes, and collections of such responses vote for the lines, circles and shapes in an image. This chapter follows that path, from normalized template matching through gradients and the Sobel, Canny and Laplacian-of-Gaussian detectors to the Hough transform, and it relies on the correlation, separability and Gaussian tools of the [previous chapter](01-images-as-functions-and-filtering.md).

## Template Matching

A filter does not have to smooth. If the kernel looks like the object being sought, its response is largest where the image contains that object. Correlating the image with the template and locating the maximum gives a detection. This is **template matching**, and it works best when the target's shape, size and orientation are predictable. Upright icons on a screen, which come in a few fixed sizes, are good candidates. Lines of varying length and orientation, faces seen from different angles and irregular cracks are not, because no single template fits them.

Raw correlation has a flaw. Its response scales with local contrast, so a dim copy of the template scores lower than a bright one even though the shape matches equally well. The remedy is to compare patches after removing their mean and scaling them to unit standard deviation.

### Normalized Correlation

Let the template \\( T \\) have \\( N \\) pixels, mean \\( \mu\_T \\) and standard deviation \\( \sigma\_T \\). Let the image patch at position \\( (i,j) \\) have mean \\( \mu\_{ij} \\) and standard deviation \\( \sigma\_{ij} \\). The **normalized correlation** is

\\[
\mathrm{NCC}(i,j) = \frac{1}{N} \sum\_{u,v} \frac{T(u,v) - \mu\_T}{\sigma\_T} \cdot \frac{F(i+u,\\, j+v) - \mu\_{ij}}{\sigma\_{ij}}.\\]

Its value lies between \\( -1 \\) and \\( 1 \\). To see why, write \\( a \\) and \\( b \\) for the two normalized vectors. Each has \\( \sum a^2 = \sum b^2 = N \\), because each has unit variance. The Cauchy-Schwarz inequality then gives \\( \sum ab \le \sqrt{\sum a^2}\sqrt{\sum b^2} = N \\), so the normalized value is at most 1. Equality holds exactly when the patch is a positive multiple of the template plus a constant. The score is therefore unchanged by changes of contrast and brightness, which is the property that raw correlation lacks.

**Worked example (uniform patches).** Suppose the template is \\( (1, 2, 3) \\) and the image patch is \\( (10, 20, 30) \\). The template has mean 2 and the patch has mean 20. The centered template is \\( (-1, 0, 1) \\) with standard deviation \\( \sqrt{2/3} \\), and the centered patch is \\( (-10, 0, 10) \\) with standard deviation \\( \sqrt{200/3} \\). The correlation sum is \\( (-1)(-10) + 0 + (1)(10) = 20 \\), so \\( \mathrm{NCC} = \frac{1}{3} \cdot \frac{20}{\sqrt{2/3}\sqrt{200/3}} = \frac{1}{3} \cdot \frac{20}{\sqrt{400/9}} = \frac{1}{3} \cdot \frac{20}{20/3} = 1 \\). The brighter, scaled copy matches perfectly.

### Locating the Match in One Dimension

Correlating an \\( N \\)-sample signal with an \\( M \\)-sample template in full mode gives \\( N + M - 1 \\) outputs, because the template is allowed to hang off either end. Let the template start at signal position \\( s \\), so that its last sample sits at \\( s + M - 1 \\). The first output corresponds to the template's last sample at position 1, so \\( s = -M + 2 \\), and the last output corresponds to the template's first sample at position \\( N \\). If the output index is \\( r \\), counting from 1, then the template start is

\\[
s = r - M + 1.\\]

For a 14-sample signal and a 3-sample template there are \\( 14 + 3 - 1 = 16 \\) outputs. If the maximum occurs at \\( r = 7 \\), the template starts at \\( s = 7 - 3 + 1 = 5 \\). The first two outputs are positions where the template is partly outside the signal, and they are kept only because full mode includes them.

### Locating the Match in Two Dimensions

In two dimensions the same argument applies along each axis. The correlation map is computed for every position, the global maximum is found, and the top-left corner of the match is the maximum's raw position minus the template size plus one along each axis. In code this means finding the largest value of the whole map, not the largest in each column, and reporting the coordinates in the order row then column, that is, \\( (y, x) \\).

A matched template is not necessarily identical to the target. A car template matches a different car at roughly the same place, because the bright and dark regions line up. A blurred template of a figure in a crowded picture puzzle still produces a bright spot at the correct location, because blurring keeps the broad pattern while discarding fine details that differ between instances. Scale and orientation changes break the match, and handling them is the job of the features discussed in the [interest-point chapter](07-interest-points-and-scale.md).

## Edges as Changes in Brightness

Line drawings with only a few gray levels still show what they depict, so edges carry much of the information in an image. Edges arise from four sources. A **depth discontinuity** occurs where one object occludes another. A **shadow edge** comes from a change in illumination. A **surface-normal discontinuity** is a crease or ridge where the shape turns. A **reflectance edge** comes from a change of paint or texture on a flat surface under the same light. The first three are geometric or photometric, while the last depends only on the surface. A stripe on a sign is a reflectance edge, and a crease in paper is a normal discontinuity.

An edge is a place where brightness changes steeply. Along a scan line, the first derivative has its largest magnitude at the edge, and the second derivative crosses zero there. Finding edges therefore means finding the extrema of a derivative, and derivatives are themselves linear filters.

### Gradient and Its Estimates

For a two-dimensional function \\( f(x,y) \\), the **gradient** is the vector of partial derivatives,

\\[
\nabla f = \begin{bmatrix} f\_x \\\\ f\_y \end{bmatrix}, \qquad \lVert \nabla f \rVert = \sqrt{f\_x^2 + f\_y^2}, \qquad \theta = \operatorname{atan2}(f\_y, f\_x).\\]

The gradient points in the direction of fastest increase in brightness, and its magnitude is the steepness of that increase. The direction is computed with `atan2` rather than an arctangent of the ratio, so that a zero horizontal derivative does not cause a division error. The gradient vanishes at a peak, a valley or a flat region, so an edge is marked by a large gradient magnitude, not merely a nonzero one.

On a discrete grid the derivative is approximated by a difference. The **right difference** \\( f(x+1) - f(x) \\) is the simplest estimate, but it sits half a pixel away from the point where it is applied, so it is biased. Averaging the right difference at \\( x \\) with the left difference \\( f(x) - f(x-1) \\) gives the **central difference**

\\[
f\_x(x) \approx \tfrac{1}{2}\bigl(f(x+1) - f(x-1)\bigr),\\]

with kernel \\( [-\tfrac{1}{2}, 0, \tfrac{1}{2}] \\). It is centered on the pixel and is the standard one-dimensional estimate.

### The Sobel Operator

Images are locally smooth, so a derivative estimate should also average across the edge. The **Sobel operator** does this by weighting the three rows of the central difference with \\( (1,2,1) \\):

\\[
s\_x = \frac{1}{8}\begin{bmatrix} -1 & 0 & 1 \\\\ -2 & 0 & 2 \\\\ -1 & 0 & 1 \end{bmatrix}.\\]

The vertical kernel \\( s\_y \\) is the transpose, with the row weights running across the columns. Its sign depends on whether the row index increases upward or downward. With rows increasing downward and correlation, the top row is \\( -\tfrac{1}{8}(1,2,1) \\) and the bottom row is \\( +\tfrac{1}{8}(1,2,1) \\).

The divisor of 8 sets the scale so that the operator matches the central difference. Check it on a step from 0 to 1 that increases from left to right. Applying \\( s\_x \\) at the step, the right column contributes \\( \tfrac{1}{8}(1 + 2 + 1) = \tfrac{1}{2} \\), which is exactly the central-difference value \\( \tfrac{1}{2}(1 - 0) \\). Without the divisor, the response would be 4, eight times too large. This is a common pitfall: a library routine that applies the unnormalized Sobel kernel returns gradients eight times larger than expected unless the result is divided by 8. Built-in gradient functions such as `imgradient` should be checked for this scaling before their output is thresholded.

**Worked example (gradient at a step).** For the unnormalized kernel, a black-to-white step gives response \\( +4 \\) and a white-to-black step gives \\( -4 \\), so responses lie in \\( [-4, 4] \\). Adding 4 and dividing by 8 maps this range to \\( [0, 1] \\) for display, which is the mapping used in the figure below. The Euclidean magnitude of a pure horizontal step is \\( 4 \\), and the largest possible magnitude when both components reach 4 is \\( 4\sqrt{2} \\).

![Gradient magnitude of a noisy synthetic image with Sobel and a threshold](figures/02-sobel-gradient.png)

*Figure 2.1. Left: a synthetic image with a bright disk, a darker square and noise. Middle: the Sobel gradient magnitude, which is bright on the boundaries of the disk and square and dark in the flat regions. Right: the magnitude after thresholding at 22. To read the figure, bright pixels are steep changes and the threshold removes the weak responses that come from noise.*

Thresholding the magnitude selects edge pixels. Direction carries further information. The **direction selection** test keeps pixels whose magnitude exceeds a minimum and whose angle lies between two limits. A minimum-magnitude condition removes noisy pixels, whose directions are random. Writing \\( g\_{\text{mag}} \\) for the magnitude, \\( \theta \\) for the direction and \\( \theta\_{\text{lo}} \le \theta\_{\text{hi}} \\) for the limits, the mask is

\\[
M(i,j) = \bigl[g\_{\text{mag}}(i,j) \ge t\bigr] \land \bigl[\theta\_{\text{lo}} \le \theta(i,j) \le \theta\_{\text{hi}}\bigr].\\]

Directions near \\( \pm 180 \\) degrees wrap around, so a range that crosses the boundary needs two intervals.

### Noise and the Derivative of a Gaussian

Differences amplify noise. A noisy step produces a raw difference with many spikes, and the edge is hard to find among them (Figure 2.2). The remedy is to smooth first. Convolution is associative and commutes with differentiation, so

\\[
\frac{\partial}{\partial x}(h \* f) = \left(\frac{\partial h}{\partial x}\right) \* f.\\]

Smoothing and differentiating can therefore be combined into a single kernel, the derivative of the smoothing kernel. For the Gaussian, differentiating \\( G(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-x^2/(2\sigma^2)} \\) gives

\\[
\frac{dG}{dx} = -\frac{x}{\sigma^2}\\, G(x).\\]

The derivative of a Gaussian is an antisymmetric kernel that is negative on one side and positive on the other. Applied to the image, it gives the derivative of the smoothed image in one pass. For a \\( 1000 \times 1000 \\) image and a \\( 31 \times 31 \\) smoother, it is cheaper to differentiate the small kernel once than to differentiate the full image after smoothing it.

![A noisy one-dimensional step, its raw difference and its derivative of a Gaussian](figures/02-gradient-noise.png)

*Figure 2.2. Top: a noisy step from 20 to 80 with ideal step shown in blue. Middle: the raw difference between neighboring samples, which is dominated by noise except for one large spike at the edge. Bottom: the derivative of a Gaussian with sigma 3, which has a single peak at the edge. To read it, look for the peak in the bottom panel; its position marks the edge, and its height reflects how steep the step is after smoothing.*

The scale \\( \sigma \\) chooses which edges appear. A small \\( \sigma \\) responds to fine texture, while a large \\( \sigma \\) averages it away and keeps only edges of large scale. The choice depends on the size of the structure one wants to find.

## The Canny Edge Detector

The Canny detector turns the derivative of a Gaussian into a clean, thin set of edge curves in five steps.

1. Convolve the image with the derivative of a Gaussian in \\( x \\) and in \\( y \\), with \\( \sigma \\) chosen for the scale of edges wanted.
2. Compute the gradient magnitude and direction at each pixel.
3. Apply **non-maximum suppression**. At each pixel, look across the edge, in the direction of the gradient, and keep the pixel only if its magnitude is a local peak along that line. Interpolating between neighbors locates the true peak to sub-pixel accuracy. This thins the thick band of responses into a one-pixel contour.
4. Apply **hysteresis thresholding**. Pixels above a high threshold are strong edges, and pixels between a low and a high threshold are weak candidates.
5. Keep the weak pixels that connect to strong ones, and discard the rest.

Hysteresis is the key idea. A weak pixel survives only if it is linked through a chain of weak pixels to a strong one. An edge that has only weak pixels is lost, so the method assumes that every edge of interest contains some strong pixels. This is what lets the method recover faint continuations of a strong edge while rejecting isolated noise.

Canny is robust to noise because the derivative of a Gaussian does the smoothing, but the result still depends on \\( \sigma \\) and on the two thresholds. Larger \\( \sigma \\) yields fewer, larger-scale edges. In MATLAB, `edge(I, 'canny')` runs the whole chain, and the default method of `edge` is Sobel, which usually gives less clean results. Whether an edge image is good depends on what it will be used for, and Canny's output is convenient because it is already thin and connected.

## The Laplacian of Gaussian

The second derivative of an edge crosses zero at its location, and the zero crossing has steep slope on either side. In two dimensions there are several second derivatives, and the natural isotropic choice is the **Laplacian**, \\( \nabla^2 = \partial^2/\partial x^2 + \partial^2/\partial y^2 \\). Applied to a Gaussian-smoothed image, it gives the **Laplacian of Gaussian** (LoG).

Its form follows from the derivative of the Gaussian. From \\( \partial G/\partial x = -(x/\sigma^2) G \\), the second derivative is \\( \partial^2 G / \partial x^2 = (x^2/\sigma^4 - 1/\sigma^2) G \\). Adding the \\( y \\) term gives

\\[
\nabla^2 G = \frac{x^2 + y^2 - 2\sigma^2}{\sigma^4}\\, G(x,y).\\]

The kernel is negative near the center and positive in a ring around it, the inverted Mexican hat. Its zero crossing lies on the circle of radius \\( \sqrt{2}\\,\sigma \\), which fixes the scale that the operator responds to. Edges are located as zero crossings whose neighborhoods have strong slope, and the zero crossings of the LoG response tend to form closed contours. Canny finds contours only where the gradient supports them, which is why most practitioners prefer it for ordinary edge detection. The difference of two Gaussians is a close and cheaper approximation to the LoG.

## The Hough Transform for Lines

Edge pixels are not lines. Along a long edge there are gaps, scattered edge points belong to other structures, and each edge pixel jitters around the true line. Three questions follow: given points that belong to a line, what is the line; how many lines are there; and which points belong to which line. The Hough transform answers the first question directly, and a peak threshold and the list of voters for each peak answer the other two.

The method uses **voting**. Each feature casts a vote for every model it is consistent with, and the models that collect many votes are the ones present in the image. Clutter and noise vote too, but their votes scatter across many models and rarely agree, so true structures still stand out. A partly occluded line keeps its votes from the visible part and is still found.

### Parameterization

The slope-intercept form \\( y = mx + b \\) fails for vertical lines, whose slope is infinite. The **polar form** avoids this. A line is described by \\( d \\), its distance from the origin, and \\( \theta \\), the angle of its normal:

\\[
x \cos\theta + y \sin\theta = d.\\]

With \\( \theta \\) restricted to a half-turn and \\( d \\) allowed to be negative, each line has exactly one representation, and no line is ill-defined. For a fixed image point \\( (x\_0, y\_0) \\), the lines through it satisfy \\( d(\theta) = x\_0 \cos\theta + y\_0 \sin\theta \\). With \\( R = \sqrt{x\_0^2 + y\_0^2} \\) and \\( \varphi = \operatorname{atan2}(y\_0, x\_0) \\), this is \\( d(\theta) = R \cos(\theta - \varphi) \\). A point in the image is therefore a **sinusoid** in the \\( (\theta, d) \\) plane.

Points on one line in the image give sinusoids that all pass through the single point \\( (\theta, d) \\) that describes that line. This is the duality that makes voting work. Figure 2.3 shows it for six collinear points and two clutter points.

![Collinear points in image space and their sinusoids in Hough space](figures/02-hough-lines.png)

*Figure 2.3. Left: six points on a line (blue) with two clutter points (gray crosses) in the plane. Right: the Hough space, with angle theta on the horizontal axis and distance d on the vertical. Each point becomes one sinusoid. The six blue sinusoids meet at the star, which is the parameter pair of the line. The two dotted gray sinusoids cross the others at unrelated places. To read it, look for a point where many curves meet; that point is a line in the image.*

### The Algorithm

1. Create an accumulator \\( H(d,\theta) \\), a grid of bins over the ranges of \\( d \\) and \\( \theta \\), initialized to zero.
2. For each edge point \\( (x,y) \\) and each sampled \\( \theta \\), compute \\( d = x\cos\theta + y\sin\theta \\), find the bin that contains \\( d \\), and add one to it.
3. Find the local maxima of \\( H \\) that exceed a threshold.
4. For each maximum \\( (d,\theta) \\), report the line \\( x\cos\theta + y\sin\theta = d \\).

The bin layout is a design choice. A range of \\( d \\) from \\( -100 \\) to \\( 100 \\) in unit steps has 201 bins. A value \\( d = -20 \\) falls in bin \\( -20 + 100 = 80 \\) if bins are counted from zero, or bin 81 in MATLAB's one-based indexing. The sign of \\( d \\) must match the line equation, so the algorithm uses \\( d = x\cos\theta + y\sin\theta \\) throughout.

The accumulator can be noisy. Small noise moves votes into neighboring bins, so the peaks are wider and less precise, and very fine bins can miss the peak altogether. A common remedy is coarse-to-fine: find peaks in a coarse accumulator, which smooths the votes, then rerun the transform with fine bins only near those peaks. Pure noise also produces accidental peaks. If the number of lines is known, the strongest peaks are taken; otherwise a threshold decides, and that decision is hard.

**Worked example (complexity).** With \\( k \\) bins per parameter and \\( n \\) parameters, the accumulator has \\( k^n \\) cells. For lines, \\( n = 2 \\), and with 100 bins each there are 10,000 cells. Voting costs a fixed number of operations per edge point, so the total time is linear in the number of edge points. Fitting a circle through three points, by contrast, requires testing all triples of \\( Q \\) edge points, which is \\( \binom{Q}{3} \\) combinations and grows much faster.

### Using the Gradient

The gradient gives the normal direction of an edge, and a line's normal is the direction \\( \theta \\) in the parameterization. An edge point on a line therefore has its gradient direction equal to \\( \theta \\), up to the sign convention. Voting over only \\( \theta \\) near the measured gradient direction, for example within \\( \pm 10 \\) degrees, reduces each point to a few votes instead of one per sampled angle. This is the most-used extension. Weighting each vote by the gradient magnitude lets strong edges count more than weak ones.

### Practical Use

In MATLAB or Octave, a typical pipeline converts the image to grayscale, finds edges with `edge(..., 'canny')`, calls `hough` to build the accumulator, finds peaks with `houghpeaks`, and converts them to segments with `houghlines`. Peak selection controls the output. Raising the threshold from the default of half the accumulator maximum to 0.6 times the maximum keeps the strongest peaks only. A neighborhood of 5 degrees in \\( \theta \\) suppresses lines that differ only slightly in orientation. In `houghlines`, a fill gap of 50 pixels merges collinear pieces separated by small gaps, and a minimum length of 100 pixels discards short false segments.

The transform gives infinite lines, not segments. Segments require an extra step, such as walking along the line and collecting edge points near it. On a real image, many lines are found and some are missed. Which lines are missed depends on how their edge pixels fall into bins during voting.

## The Hough Transform for Circles

### Known Radius

Suppose the radius \\( r \\) is known. A circle with center \\( (a,b) \\) is the set of points satisfying \\( (x-a)^2 + (y-b)^2 = r^2 \\). An edge point \\( (x\_0, y\_0) \\) could lie on a circle of radius \\( r \\) whose center is any point at distance \\( r \\) from it, so it votes for the circle of radius \\( r \\) centered at \\( (x\_0, y\_0) \\) in the \\( (a,b) \\) plane. The true center lies on all of these vote circles, so it collects the most votes. The procedure is the same as for lines, with circles in place of sinusoids. Figure 2.4 shows three points on a circle of radius 20, whose vote circles meet at the center.

![Three edge points on a circle and their vote circles in center space](figures/02-hough-circles.png)

*Figure 2.4. Left: three edge points on a circle of known radius 20, whose center is the cross. Right: the center plane, where each point has drawn a circle of radius 20 around itself. All three circles pass through the same point, the true center, marked by the star. To read it, find the point where the vote circles meet; a point that lies on many of them is a plausible center.*

In a real image, an arc of a coin's edge votes for a small ring of centers around the true center. Only at the true center do the votes from all the arcs coincide, so that spot is the brightest in the accumulator. Repeating the process with a different radius finds coins of different sizes.

### Using the Gradient

If the gradient direction is known, the vote is nearly determined. With radius \\( r \\) and unit gradient \\( \hat{g} = (\cos\theta, \sin\theta) \\), the center lies at distance \\( r \\) from the point along the gradient, either toward or away from the object. Each point therefore votes for just two centers, \\( (x\_0, y\_0) \pm r(\cos\theta, \sin\theta) \\), instead of a whole circle.

### Unknown Radius

When \\( r \\) is unknown, the center space becomes three-dimensional, \\( (a, b, r) \\). Without gradient information, an edge point votes for all centers at all radii, which fills a cone surface in this space. With gradient information the vote is much simpler. A point \\( (x\_0, y\_0) \\) with gradient angle \\( \theta \\) votes for

\\[
(a, b, r) = \bigl(x\_0 - r\cos\theta,\\; y\_0 - r\sin\theta,\\; r\bigr),\\]

This is a line in \\( (a,b,r) \\) space, because the center moves linearly with \\( r \\). The votes are therefore lines, not surfaces, but the space is still three-dimensional and expensive. With 100 bins per dimension there are \\( 100^3 = 10^6 \\) cells, against 10,000 in two dimensions. The number of cells grows exponentially with the number of parameters, which is why the method is rarely used with more than three.

### Practical Advice

Several habits make circle voting work. Use only edge points that are robust, since most of the circle is not needed to find it. Choose the bin size with care: bins that are too large merge distinct circles, and bins that are too fine let a little noise move a vote into the wrong bin. Let each point vote for its own bin and its neighbors, which smooths the accumulator. And record which edge points voted for each winning bin, so that the supporting pixels are known as well as the center.

The method is robust to partial occlusion, because each point votes independently, and it can find several instances in one image. It is sensitive to shapes that are not circles. A slightly squashed ellipse can spread its votes enough to break a peak. Quantization is also difficult, because the grid size has no universal answer and must be found by experiment.

## The Generalized Hough Transform

Lines and circles have analytic equations. An arbitrary shape does not, so the vote must come from a table built from an example. The **generalized Hough transform** uses such a table, called an R-table, and was introduced in the early 1980s.

### Building and Using the Table

Take a model image of the object with a chosen reference point, such as its center. For each boundary point \\( P\_i \\), compute two things: the displacement vector \\( \mathbf{r}\_i \\) from \\( P\_i \\) to the reference point, and the gradient orientation \\( \theta\_i \\) at \\( P\_i \\). Store \\( \mathbf{r}\_i \\) in the table entry indexed by \\( \theta\_i \\). Several boundary points with the same orientation add their displacements to the same entry.

At recognition time, the process runs in reverse. For each boundary point of the test image, compute its gradient orientation \\( \theta \\), look up the stored displacements for \\( \theta \\), and vote at the point plus each displacement. The true reference point receives a vote from every boundary point consistent with it, and so it has the most votes. In its basic form the method assumes that the object keeps its orientation and scale.

**Worked example (table for a shape with straight bottom edges).** Suppose the bottom edges of the object all point inward, so they share one orientation \\( \theta \\). Each bottom point has its own displacement to the center, and together these form one table entry. At run time a bottom edge point votes for all of those displacements, which places its votes along a line of candidate centers. Several bottom points vote along the same line, so the middle of that line collects more votes than its ends. A second family of edges, pointing in a different direction, contributes another line, and the lines cross at the true center.

### Unknown Orientation and Scale

To handle an unknown rotation, try every master orientation \\( \theta^\* \\). For each edge point, subtract the master orientation from the gradient angle, \\( \theta' = \theta - \theta^\* \\), look up \\( \theta' \\) in the table, and vote in \\( (x, y, \theta^\*) \\) space. Scale works the same way: for each master scale \\( S \\), vote with the scaled displacements \\( S\\,\mathbf{r} \\) in \\( (x, y, S) \\) space. Combining both gives a four-dimensional space \\( (x, y, \theta^\*, S) \\), with \\( k^4 \\) cells, and the cost grows quickly.

### Visual Codewords

The modern version replaces edges with **feature patches**, small image pieces chosen by an interest-point operator. Each patch is assigned to a cluster of similar patches, and the cluster center is a **visual codeword**. Training proceeds in three steps. First, find interest points in the training images, extract the patches around them, and cluster the patches to obtain a codebook of codewords. Second, label each interest point with the codeword closest to its patch. Third, for each labelled patch, store its displacement to the object center in the table entry for that codeword. The codebook is found automatically, so some codewords look like fragments that fell out of the data, such as a piece of a tire or a whole tire.

At recognition time, find every occurrence of each codeword in the test image. Each occurrence votes with the displacements stored for its codeword, and the spots that collect the most votes are the object centers. A car image, for example, may contain the tire codeword at four places, each casting two votes toward the center of the car. The approach descends from the generalized Hough transform, and it was popularized around 2004. Its later variants combine the offset votes with trained classifiers, as discussed in the [discriminative classifiers chapter](13-discriminative-classifiers-and-visual-words.md).

## Summary

- Normalized correlation compares patches after removing their mean and scaling them to unit variance. Its value lies in \\( [-1, 1] \\) and is unchanged by brightness offsets and positive contrast changes. For a full correlation of an \\( N \\)-sample signal with an \\( M \\)-sample template, output index \\( r \\) corresponds to a template start at \\( r - M + 1 \\).
- Edges are steep changes, found as extrema of the first derivative or zero crossings of the second. The central difference is unbiased, and the Sobel operator adds smoothing across the edge. Its divisor of 8 sets the derivative scale.
- Derivatives amplify noise. Smoothing and differentiating combine into the derivative of a Gaussian, whose scale \\( \sigma \\) sets which edges are found.
- Canny applies the derivative of a Gaussian, then non-maximum suppression and hysteresis thresholding. The LoG finds zero crossings at radius \\( \sqrt{2}\\,\sigma \\).
- The Hough transform is voting in a parameter space. Lines use the polar form \\( x\cos\theta + y\sin\theta = d \\), and each point becomes a sinusoid. Circles with known radius vote along circles; the gradient reduces the vote to one or two centers.
- The generalized Hough transform votes through a table indexed by gradient orientation, or by a codeword. Its cost grows exponentially with the number of parameters.

## See Also

- [Images as Functions and Linear Filtering](01-images-as-functions-and-filtering.md) introduces correlation, convolution, separable filters and the Gaussian used here.
- [Frequency Domain and Aliasing](03-frequency-domain-and-aliasing.md) explains derivative and smoothing filters in the Fourier domain.
- [Interest Points and Scale](07-interest-points-and-scale.md) develops the corner detector and scale selection that the codeword method depends on.
- [Discriminative Classifiers and Visual Words](13-discriminative-classifiers-and-visual-words.md) builds bags of visual words and trained detectors on top of the voting idea.
