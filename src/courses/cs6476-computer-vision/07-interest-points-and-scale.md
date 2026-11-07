# Interest Points and Scale

Matching two photographs of one scene depends on finding points that can be located again in the other photograph. A useful interest point must be detected at the same physical place in both images, must be fixed precisely enough for a geometric fit, and must have a neighbourhood that looks different from the neighbourhoods of other points. This chapter derives the Harris corner detector from a single error function, shows where its response comes from, explains why a window of fixed size fails when the image is rescaled, and then derives the scale selection used by the difference-of-Gaussians detector in SIFT.

## What a feature point has to do

Four properties decide whether a point is worth describing. They pull against one another, and the detector is the place where the trade-offs are made.

1. **Repeatability.** The same physical point should be detected in several or all of the images of a scene, although the viewpoint and the lighting differ between them. A detector that finds different points in the two images cannot produce correspondences at all.
2. **Precision.** The detected location should be fixed to a fraction of a pixel. A point that slides along an edge is of little use, because the matching step needs a definite place to compare.
3. **Distinctiveness.** The description of the neighbourhood should differ from the description of every other point. If a black wall is covered with identical white dots, every dot has the same description, and matching cannot tell them apart.
4. **Compactness.** The number of features should be small compared with the number of pixels. The geometric models used later need only a handful of correspondences: eight pairs fix a fundamental matrix, and a few dozen are enough for robust estimation. An image has hundreds of thousands of pixels, so a hundred well-chosen points are plenty.

A fifth requirement concerns the description rather than the detection. The descriptor should be local, computed from a small neighbourhood, because a large neighbourhood is partly hidden when the viewpoint changes. Locality is not the same as precision. A small neighbourhood can describe a point well, but where the point lies is a separate question, and the detector answers it.

Feature-based matching therefore has two stages. The detector chooses where to look, and the descriptor records what the neighbourhood looks like. This chapter is about the detector. It ends by producing a location and a scale for each point, and the next chapter builds descriptors and matches around exactly those locations and scales.

## Sliding a window: the error function

Take a window \\(W\\) centred on a candidate point, and ask how much the image inside the window changes when the window is moved by a small shift \\((u, v)\\). The natural measure is the squared difference between the shifted and the original content, summed over the window:

\\[
E(u,v) = \sum\_{(x,y)\in W} w(x,y)\\,\bigl[ I(x+u,\\; y+v) - I(x,y) \bigr]^2 .\\]

The weight \\(w(x,y)\\) is 1 inside a square window. A Gaussian weight is the better choice when quality matters more than speed: pixels near the centre count more, and the error then changes smoothly as the window moves.

Three properties follow directly from the definition. The error is never negative, because it is a sum of squares. The error at zero shift is zero, because the window is compared with itself. And if the image is constant, the error is zero for every shift. The error is therefore a bowl-shaped function of the shift only where the image contains some structure, and its shape tells us how well the window can be located.

Consider the three possibilities. In a flat region, sliding the window in any direction changes nothing, so the window cannot be located at all. On a straight edge, sliding the window across the edge changes its content, but sliding it along the edge does not, so the window can be located only in the direction perpendicular to the edge. At a corner, every shift changes the content, so the window can be located in both coordinates. The rest of the chapter makes this intuition exact.

![Left, a black square on a white background with three 9 by 9 windows. Right, the error surfaces E(u, v) for the flat, edge and corner windows](figures/cv07-corner-error.png)

*Figure: left, a black square on a white background with three 9 by 9 windows: a flat one (grey), one straddling the left edge (blue), and one on the top-left corner (red). Right, the error \\(E(u,v)\\) for shifts of up to six pixels, with the origin marked by a cross. The flat window has zero error for every shift. The edge window's error is zero for vertical shifts, which run along the edge, and grows across it. The corner window's error grows in every direction, so that window can be located in both coordinates.*

## A quadratic model of the error

For a small shift, the intensity inside the window is close to a plane. The first-order Taylor expansion gives

\\[
I(x+u,\\; y+v) - I(x,y) \approx u\\,I\_x + v\\,I\_y ,\\]

where \\(I\_x\\) and \\(I\_y\\) are the partial derivatives of the image at \\((x,y)\\). The approximation holds when the shift is small compared with the distance over which the intensity changes, which is the regime in which corners are located. Substituting into the error and expanding the square gives, for each pixel,

\\[
(u\\,I\_x + v\\,I\_y)^2 =
\begin{pmatrix} u & v \end{pmatrix}
\begin{pmatrix} I\_x^2 & I\_x I\_y \\\\ I\_x I\_y & I\_y^2 \end{pmatrix}
\begin{pmatrix} u \\\\ v \end{pmatrix} .\\]

Summing over the window with the weights \\(w\\) gives the quadratic form

\\[
E(u,v) \approx \begin{pmatrix} u & v \end{pmatrix} M \begin{pmatrix} u \\\\ v \end{pmatrix},
\qquad
M = \sum\_{(x,y)\in W} w(x,y) \begin{pmatrix} I\_x^2 & I\_x I\_y \\\\ I\_x I\_y & I\_y^2 \end{pmatrix}.\\]

The matrix \\(M\\) is called the second-moment matrix. Each pixel contributes the outer product \\(g g^T\\) of its gradient vector \\(g = (I\_x, I\_y)^T\\). Each such term has rank one, so \\(M\\) can have full rank only if the window contains gradients that point in at least two independent directions. That is the algebraic form of the statement that a corner is needed.

The same quadratic form follows from a second-order Taylor expansion of \\(E\\) about the origin, and the two routes agree. The first derivatives of \\(E\\) vanish at zero, because every term of \\(E\\) carries the residual \\(I(x+u,y+v) - I(x,y)\\), which is zero there. The second derivatives at zero are \\(E\_{uu} = 2\sum w\\,I\_x^2\\), \\(E\_{vv} = 2\sum w\\,I\_y^2\\) and \\(E\_{uv} = 2\sum w\\,I\_x I\_y\\). The Hessian is therefore \\(2M\\), and \\(E \approx \tfrac{1}{2}(u,v)\\,(2M)\\,(u,v)^T = (u,v)\\,M\\,(u,v)^T\\). The factor 2 from the square and the factor \\(\tfrac{1}{2}\\) from the Taylor term cancel, which is why \\(M\\) carries no factor 2.

**Example (two windows with four gradients each).** Take a window with unit weights containing four pixels whose gradients are \\((1,0)\\), \\((0,1)\\), \\((1,1)\\) and \\((1,-1)\\). Then

\\[
\sum I\_x^2 = 1 + 0 + 1 + 1 = 3, \qquad
\sum I\_y^2 = 0 + 1 + 1 + 1 = 3, \qquad
\sum I\_x I\_y = 0 + 0 + 1 - 1 = 0,\\]

so \\(M = \operatorname{diag}(3, 3)\\) and \\(E(u,v) \approx 3u^2 + 3v^2\\). The error grows equally in every direction. A second window with four gradients all equal to \\((1,0)\\) gives \\(M = \operatorname{diag}(4, 0)\\) and \\(E \approx 4u^2\\). The image varies only along \\(x\\), so the error does not change when the window moves vertically.

## The shape of the error: ellipses and eigenvalues

For a positive constant \\(k\\), the set of shifts with \\(E = k\\) is the set of \\((u,v)\\) satisfying \\((u,v)\\,M\\,(u,v)^T = k\\). Because \\(M\\) is symmetric, it has an orthonormal eigenbasis, \\(M = Q \Lambda Q^T\\) with \\(\Lambda = \operatorname{diag}(\lambda\_1, \lambda\_2)\\). In the rotated coordinates \\((p,q)^T = Q^T (u,v)^T\\) the equation becomes \\(\lambda\_1 p^2 + \lambda\_2 q^2 = k\\), which can be written as

\\[
\frac{p^2}{k/\lambda\_1} + \frac{q^2}{k/\lambda\_2} = 1 .\\]

This is an ellipse with semi-axes \\(\sqrt{k/\lambda\_1}\\) and \\(\sqrt{k/\lambda\_2}\\), lying along the two eigenvectors. A large eigenvalue gives a short semi-axis, so the error rises steeply in that direction. A small eigenvalue gives a long semi-axis, so the error hardly changes.

The eigenvalues have a direct meaning. For a unit vector \\(e\\), the quadratic form gives \\(e^T M e = \sum w\\,(g \cdot e)^2\\), the weighted gradient energy along \\(e\\). An eigenvalue is therefore the gradient energy in one of the two principal directions. If \\(\lambda\_2 = 0\\), every gradient in the window is perpendicular to the second eigenvector, and the image does not change along that direction.

This gives the classification that the earlier intuition promised.

- **Flat region.** Both eigenvalues are small. Moving the window in any direction changes almost nothing.
- **Edge.** One eigenvalue is large and the other is near zero. The eigenvector of the small eigenvalue points along the edge, and the window cannot be located along it.
- **Corner.** Both eigenvalues are large and of comparable size. The error rises steeply in every direction, and the window is located in both coordinates.

When both eigenvalues are large but differ by a large factor, the window is still effectively an edge, because one direction carries almost all of the gradient energy. The detector must not call such a window a corner. The response below makes the boundary exact, and the detector does not need the eigenvalues themselves to find it.

## The Harris response

The determinant and trace of a \\(2 \times 2\\) symmetric matrix are the product and the sum of its eigenvalues: \\(\det M = \lambda\_1\lambda\_2\\) and \\(\mathrm{trace}\\,M = \lambda\_1 + \lambda\_2\\). The Harris detector uses these two quantities, which are cheap to compute, in the response

\\[
R = \det M - \alpha\\,(\mathrm{trace}\\,M)^2 = \lambda\_1\lambda\_2 - \alpha\\,(\lambda\_1 + \lambda\_2)^2 .\\]

The constant \\(\alpha\\) is found by experiment and usually lies between 0.04 and 0.06. Its best value depends on the gradient operator and the intensity scale. The detector was published in 1988 at the Alvey Vision Conference, the meeting that later became the British Machine Vision Conference.

The sign of \\(R\\) separates the three cases without any eigen-decomposition.

- **Corner.** With \\(\lambda\_1 = \lambda\_2 = \lambda\\), the response is \\(R = (1 - 4\alpha)\lambda^2\\). For \\(\alpha = 0.05\\) this is \\(0.8\\,\lambda^2\\), which is positive.
- **Edge.** With \\(\lambda\_2 = 0\\), the response is \\(R = -\alpha\lambda\_1^2\\), which is negative.
- **Flat region.** Both eigenvalues are small, so \\(\lvert R \rvert\\) is of order \\(\lambda^2\\) and is negligible.

The exact range of positive values follows from the ratio \\(r = \lambda\_1 / \lambda\_2\\), with \\(\lambda\_2 > 0\\). Writing \\(R = \lambda\_2^2\\,[\\,r - \alpha(r+1)^2\\,]\\) gives

\\[
R = -\lambda\_2^2\left( \alpha r^2 + (2\alpha - 1)\\,r + \alpha \right).\\]

The quadratic in \\(r\\) has roots

\\[
r\_\pm = \frac{(1 - 2\alpha) \pm \sqrt{1 - 4\alpha}}{2\alpha}.\\]

Their product is \\(\alpha/\alpha = 1\\), so \\(r\_- = 1/r\_+\\). The bracket is a parabola that opens upward, so it is negative exactly between its roots, and because \\(R\\) is \\(-\lambda\_2^2\\) times the bracket, \\(R\\) is positive exactly there: \\(R > 0\\) if and only if \\(r\_- < r < r\_+\\). For \\(\alpha = 0.05\\), \\(\sqrt{1 - 4\alpha} = \sqrt{0.8} \approx 0.8944\\), so \\(r\_+ = (0.9 + 0.8944)/0.1 \approx 17.94\\) and \\(r\_- \approx 0.0557\\). The response is positive only when the two eigenvalues are within a factor of about eighteen of each other. This is the exact form of the warning about extreme ratios: a window whose gradient energy is concentrated in one direction is an edge, however large that energy is.

![Left, the Harris response over the plane of the two eigenvalues, red for positive and blue for negative, with the zero set as two rays through the origin. Right, the sign of R along one ray with the larger eigenvalue fixed at one](figures/cv07-eigen-response.png)

*Figure: left, the Harris response R as a function of the two eigenvalues, with alpha equal to 0.05. Red marks corners, where both eigenvalues are large and comparable, and blue marks edges. The black zero set is two straight rays, and the response is negative in the thin wedges along each axis. Right, the normalized sign quantity along one ray, with the larger eigenvalue fixed at 1 and the ratio of the smaller to the larger on a logarithmic axis. The response is positive only between the dashed lines, at ratios of 0.056 and 17.94.*

**Example (the response on the two windows).** For the first window above, \\(M = \operatorname{diag}(3,3)\\), so \\(\det M = 9\\), \\(\mathrm{trace}\\,M = 6\\) and \\(R = 9 - 0.05 \times 36 = 7.2\\). The window is a corner. For the second window, \\(M = \operatorname{diag}(4,0)\\), so \\(\det M = 0\\), \\(\mathrm{trace}\\,M = 4\\) and \\(R = 0 - 0.05 \times 16 = -0.8\\). The window is an edge, and the sign is negative, as the classification requires.

## The detector in five steps

The Harris detector turns these ideas into a procedure that runs at every pixel.

1. **Gradients.** Compute \\(I\_x\\) and \\(I\_y\\) with derivative-of-Gaussian filters. Smoothing with a Gaussian before differentiating limits the amplification of noise, because the derivative of the smoothed image is the convolution of the image with the derivative of the Gaussian kernel. The filters themselves are discussed in the chapter on [templates, edges and the Hough transform](02-templates-edges-and-hough-transform.md).
2. **Second-moment matrix.** At every pixel, form the three products \\(I\_x^2\\), \\(I\_x I\_y\\) and \\(I\_y^2\\), and smooth each product image with the window weight \\(w\\). The three smoothed images are the entries of \\(M\\) at each pixel. A Gaussian window is the usual choice, because the response then varies gradually from one pixel to the next.
3. **Response.** Compute \\(R = \det M - \alpha(\mathrm{trace}\\,M)^2\\) at every pixel from the three entries.
4. **Threshold.** Keep the pixels where \\(R\\) exceeds a threshold, so that flat regions and edges are rejected.
5. **Non-maximum suppression.** Within each small neighbourhood, for example a \\(3 \times 3\\) block, keep only the pixel with the largest \\(R\\).

The last step matters. \\(R\\) is high over the whole region around a corner, so without suppression one corner produces a cluster of detections, and none of them is located precisely.

## Invariance: what changes and what does not

The properties of the detector are easiest to state as invariances, and each one follows from the form of \\(M\\).

**Rotation.** Rotate the image by an angle \\(\theta\\) with the rotation matrix \\(\Phi\\). The gradient at a rotated point is \\(\Phi g\\). If the weight is a circular Gaussian, which the rotation leaves unchanged, the second-moment matrix of the rotated image is \\(M' = \Phi M \Phi^T\\). Because \\(\Phi\\) is orthogonal, \\(M'\\) has the same eigenvalues as \\(M\\), and so \\(R\\) is unchanged. The error ellipse rotates with the image, but its axes keep their lengths. The detector is rotation invariant, and the detected positions rotate with the image.

**Additive intensity change.** If \\(I\\) becomes \\(I + c\\), the gradients do not change, so \\(M\\) and \\(R\\) are unchanged. The response is completely invariant to a brightness offset.

**Multiplicative intensity change.** If \\(I\\) becomes \\(sI\\), every gradient is multiplied by \\(s\\), so \\(M\\) is multiplied by \\(s^2\\) and \\(R\\) by \\(s^4\\). The positions of the local maxima are unchanged, but a fixed threshold now selects a different set of points. To recover the same detections, the threshold must be scaled by \\(s^4\\). In practice only the points whose responses lie close to the threshold change status.

**Scale.** The Harris detector is not invariant to scale, because the window has a fixed size in pixels. Consider a smooth curve. Seen at high magnification, a window placed on the curve receives gradients in almost one direction, and the curve looks like an edge. Shrink the image, and the same curve appears more sharply bent relative to the window. The window now receives gradients in two directions and returns a corner. The same physical point is therefore detected in one image and missed in the other. In one published comparison of detectors, repeatability fell by almost 80 percent when the image was scaled by two. The remedy is to let the window size depend on the image, and that requires a way of choosing a scale at each point.

## Scale selection

Suppose that at each point we can compute a function \\(F(x,\sigma)\\) that measures the response of the image at position \\(x\\) and region scale \\(\sigma\\). The natural scale at \\(x\\) is the value of \\(\sigma\\) that maximizes \\(F\\). For this to work across two images, the natural scales must move together when the image is rescaled. The required property is covariance: if the image is magnified by a factor \\(s\\), the maximum must move to \\(s\\) times its old value.

Let \\(I'\\) be the image magnified by \\(s\\), so that \\(I'(sx) = I(x)\\), and let \\(G\_\sigma\\) be the Gaussian of standard deviation \\(\sigma\\). The Gaussian satisfies \\(G\_{s\sigma}(s z) = G\_\sigma(z)/s^2\\) in two dimensions. Substituting \\(y' = sy\\), which has area element \\(s^2\\,dy\\), into the convolution gives

\\[
(G\_{s\sigma} \ast I')(sx) = \int G\_{s\sigma}\bigl(s(x-y)\bigr)\\, I(y)\\, s^2\\, dy = \int G\_\sigma(x-y)\\, I(y)\\, dy = (G\_\sigma \ast I)(x).\\]

Let \\(L = G\_\sigma \ast I\\). The Laplacian in the magnified coordinates is \\(\nabla'^2 = s^{-2}\nabla^2\\), so the normalized quantity \\(\sigma^2 \nabla^2 L\\) computed at scale \\(s\sigma\\) in the magnified image equals the same quantity computed at scale \\(\sigma\\) in the original. If \\(F(x,\sigma) = \lvert \sigma^2 \nabla^2 (G\_\sigma \ast I)(x) \rvert\\), then

\\[
F'(sx,\\; s\sigma) = F(x,\sigma).\\]

The maximum over scale therefore moves from \\(\sigma^\ast\\) to \\(s\sigma^\ast\\). The two selected regions have a ratio of sizes equal to the ratio of magnifications, and they cover the same content in the two images. The factor \\(\sigma^2\\) is essential. Without it, the response of a blob falls as its radius grows, so responses taken at different scales could not be compared, and the detector would prefer small scales.

**Example (a bright disc).** Let \\(I\\) be 1 inside a disc of radius \\(r\\) and 0 outside. The Laplacian of the smoothed disc at its centre can be found without a convolution. By the divergence theorem, the integral of \\(\nabla^2 G\_\sigma\\) over the disc equals the outward flux of \\(\nabla G\_\sigma\\) through the boundary circle, which is \\(2\pi r\\) times the radial derivative at \\(\rho = r\\). The Gaussian is \\(G\_\sigma(\rho) = e^{-\rho^2/(2\sigma^2)}/(2\pi\sigma^2)\\), with \\(\partial G\_\sigma / \partial\rho = -(\rho/\sigma^2)\\,G\_\sigma\\). Therefore

\\[
\int\_{\text{disc}} \nabla^2 G\_\sigma \\, dA = 2\pi r \cdot \left( -\frac{r}{\sigma^2} \right) \frac{e^{-r^2/(2\sigma^2)}}{2\pi\sigma^2} = -\frac{r^2}{\sigma^4}\\, e^{-r^2/(2\sigma^2)} ,\\]

and multiplying by \\(\sigma^2\\) gives the normalized response at the centre,

\\[
F(0,\sigma) = \frac{r^2}{\sigma^2}\\, e^{-r^2/(2\sigma^2)} .\\]

To find the maximum over \\(\sigma\\), put \\(u = \sigma^2\\) and set the derivative of \\(\ln F\\) to zero: \\(-1/u + r^2/(2u^2) = 0\\), so \\(u = r^2/2\\). The natural scale of a disc of radius \\(r\\) is therefore \\(\sigma^\ast = r/\sqrt{2}\\). At that scale the response has height \\((r^2/(r^2/2))\\,e^{-1} = 2/e \approx 0.736\\), which does not depend on \\(r\\). For a disc of radius 10 pixels the natural scale is 7.07 pixels, and for a disc of radius 20 pixels it is 14.14 pixels. A numerical convolution of a pixelated disc agrees with the formula to about one percent at the scales tested, as the figure shows.

The operator used here is the Laplacian of Gaussian. Writing out the second derivatives gives

\\[
\nabla^2 G\_\sigma = \frac{\partial^2 G\_\sigma}{\partial x^2} + \frac{\partial^2 G\_\sigma}{\partial y^2} = \frac{x^2 + y^2 - 2\sigma^2}{2\pi\sigma^6}\\, e^{-(x^2+y^2)/(2\sigma^2)} .\\]

It is circularly symmetric, so the response to a blob does not depend on the orientation of the blob. Its profile is a central trough surrounded by a shallow positive ring, and the opposite sign convention gives the "Mexican hat" shape.

**The difference of Gaussians.** The Laplacian is expensive to compute at many scales, and the difference of two neighbouring Gaussian blurs is much cheaper, because those blurs are needed anyway. The two are linked by the identity \\(\partial G\_\sigma / \partial\sigma = \sigma \nabla^2 G\_\sigma\\), which can be checked by differentiating the formula for \\(G\_\sigma\\). For \\(k\\) close to 1, a first-order Taylor expansion in \\(\sigma\\) gives

\\[
G\_{k\sigma} - G\_\sigma \approx (k-1)\\,\sigma\\,\frac{\partial G\_\sigma}{\partial\sigma} = (k-1)\\,\sigma^2\\,\nabla^2 G\_\sigma .\\]

The difference of Gaussians is therefore the scale-normalized Laplacian of Gaussian multiplied by the constant \\(k - 1\\). A common choice, \\(k = 2^{1/3} \approx 1.26\\), gives three steps per octave. The second panel of the figure compares the two at \\(\sigma = 1\\). With the constant \\(k - 1\\) removed, the difference of Gaussians is about 30 percent smaller than the Laplacian at the centre, but the two curves agree to within about 0.02 beyond one scale unit, against a peak amplitude of about 0.32. A constant factor does not move extrema, and it is the location of extrema that the detector uses.

![Left, the magnitude of the scale-normalized Laplacian at the centre of a bright disc, as a function of scale, for disc radii 10 and 20 pixels. Right, the Laplacian of Gaussian and the difference of Gaussians as functions of distance from the centre](figures/cv07-scale-selection.png)

*Figure: left, the magnitude of the scale-normalized Laplacian of Gaussian at the centre of a bright disc, plotted against the Gaussian scale sigma, for disc radii of 10 and 20 pixels. Each curve peaks at sigma equal to the radius divided by the square root of two, marked by a dashed line, and both peaks have height 2/e. The dots are values from a numerical convolution of a pixelated disc, and they lie on the curves. Right, the scale-normalized Laplacian of Gaussian and the difference of Gaussians, divided by k minus 1 with k equal to 1.26, as functions of distance from the centre in units of sigma. The two curves differ near the centre and agree closely beyond one unit.*

## Scale-space extrema

To find interest points across scales, the image is blurred repeatedly. Within an octave, a doubling of scale, the image is blurred with Gaussians of scale \\(\sigma, k\sigma, k^2\sigma, \dots\\), and neighbouring blurred images are subtracted to form the difference-of-Gaussian images. At the end of an octave the blurred image is downsampled by two, and the process repeats. Downsampling keeps the filters small: a Gaussian of a given size in pixels covers twice the scale in the half-size image. The image must be low-pass filtered before it is downsampled, or aliasing corrupts the coarse levels, as discussed in the chapter on [frequency-domain analysis and aliasing](03-frequency-domain-and-aliasing.md).

A point is a candidate interest point if its difference-of-Gaussian value is a maximum or a minimum among its neighbours in space and scale. Each sample is compared with its eight neighbours in its own image and with the nine samples in the image of the scale above and the nine in the scale below, which makes 26 comparisons in all. Since the difference-of-Gaussian response is a scale-normalized Laplacian, its extremum in scale marks the natural scale of a blob, and its extremum in space marks the blob's centre. Two tests then remove unreliable candidates.

**Contrast.** Extrema of small magnitude are unstable under noise, so candidates with \\(\lvert D \rvert\\) below a threshold are discarded.

**Edges.** The difference of Gaussians responds strongly along an edge, and a point on an edge is a poor location, because it can slide along the edge. Such a point has one large principal curvature and one small one. Let \\(H\\) be the \\(2 \times 2\\) Hessian of \\(D\\) at the point, with eigenvalues \\(\mu\_1\\) and \\(\mu\_2\\) and ratio \\(r = \mu\_1 / \mu\_2\\). Then

\\[
\frac{\mathrm{trace}(H)^2}{\det(H)} = \frac{(\mu\_1 + \mu\_2)^2}{\mu\_1 \mu\_2} = \frac{(r+1)^2}{r} .\\]

The ratio is small when the two curvatures are similar, and large when one dominates. A candidate is kept only if this ratio is below \\((r\_{\text{th}}+1)^2/r\_{\text{th}}\\) for a chosen limit \\(r\_{\text{th}}\\). With \\(r\_{\text{th}} = 10\\) the bound is \\(121/10 = 12.1\\). A point with curvatures 3 and 2 has ratio \\(25/6 \approx 4.2\\), and it is kept. A point with curvatures 20 and 1 has ratio \\(441/20 = 22.05\\), and it is rejected as an edge response. The eigenvalue ratio test is the same idea as the Harris response, applied to the Hessian of the blurred image instead of to the second-moment matrix.

The Harris-Laplace detector follows the same logic in a different order. The Harris measure, computed with derivatives and windows matched to each scale, is maximized over space with non-maximum suppression. The Laplacian response is maximized over scale. A point survives only if it is a maximum in both. In the comparison reported by its authors, the original Harris detector repeated poorly under scale change, the SIFT detector did much better, and Harris-Laplace did better still.

SIFT, introduced by David Lowe, takes the difference-of-Gaussian extrema after the contrast and edge tests as its keypoints, and it records the scale of each keypoint as the natural scale selected above. The next chapter uses that scale, together with the orientation of the local gradients, to normalize the neighbourhood before a descriptor is built.

## Summary

- A feature point must be repeatable, precisely located, distinctive, compact and local. The detector decides where the points are; the descriptor decides what they look like.
- The error of a window under a shift \\((u,v)\\) is approximately \\((u,v)\\,M\\,(u,v)^T\\), where \\(M\\) is the sum of the outer products of the gradients over the window.
- The eigenvalues of \\(M\\) are the gradient energies in the two principal directions. Both large and comparable means a corner; one large means an edge; both small means a flat region.
- The Harris response \\(R = \det M - \alpha(\mathrm{trace}\\,M)^2\\) classifies these cases without an eigen-decomposition. It is positive only when the eigenvalues are within a factor of about eighteen of each other, for \\(\alpha = 0.05\\).
- The Harris detector is invariant to rotation and to intensity changes, but not to scale, because its window has a fixed size.
- If the response is normalized by \\(\sigma^2\\), a scale-covariant selection rule holds: magnifying the image by \\(s\\) moves the natural scale by \\(s\\). For a disc of radius \\(r\\), the natural scale is \\(r/\sqrt{2}\\).
- The difference of Gaussians approximates the scale-normalized Laplacian of Gaussian, up to a constant factor, and is cheap to compute from the blurred images.
- Scale-space extrema are found by comparing each sample with 26 neighbours. Low-contrast points are discarded, and edge responses are rejected with a curvature-ratio test.

## See Also

- [Templates, Edges and the Hough Transform](02-templates-edges-and-hough-transform.md)
- [Frequency Domain and Aliasing](03-frequency-domain-and-aliasing.md)
- [Descriptors, Matching and Robust Fitting](08-descriptors-matching-and-robust-fitting.md)
