# Descriptors, Matching and Robust Fitting

A detected point carries a location and a scale, but no identity. A descriptor gives the point an identity by summarizing its neighbourhood, and matching pairs the descriptors of two images. Some of the pairs produced this way are wrong, so the last step is a robust fit that separates the consistent matches from the rest. This chapter builds the SIFT descriptor and explains why its design is invariant to the changes that imaging introduces, describes the search structures that make matching practical, and then derives the robust error functions and the RANSAC procedure that fit a model to matches containing outliers.

## Why correlation is not enough

The simplest descriptor is the patch itself. Take the pixels in a window around each point, compare each patch with every patch in the other image using normalized cross-correlation, and keep the best score. Normalized correlation is invariant to gain and offset. If one patch \\(q\\) is replaced by \\(aq + b\\) with \\(a > 0\\), the mean subtraction removes \\(b\\) and the division by the norms removes \\(a\\), so the score does not change. That is an advantage over the plain sum of squared differences, which changes whenever the brightness changes. It is not enough, for four reasons.

1. **Rotation.** Correlation compares pixels at fixed positions. If the neighbourhood rotates, its pixels land in different positions, and the score falls even though the content is the same.
2. **Nonlinear intensity change.** Normalized correlation removes a linear change of brightness and contrast, but not a nonlinear one, such as a gamma correction or saturation at bright edges.
3. **Geometric distortion.** Small rotations, stretches and perspective changes move pixels within the window. The pixel-by-pixel comparison penalizes these even when the content matches.
4. **Cost.** Every point is compared with every point in the other image, so the work grows with the product of the two counts.

The design problem for a descriptor is therefore to be insensitive to the changes that imaging introduces, and sensitive to everything else. A descriptor that is the same for every point is perfectly invariant and useless. A descriptor that is unique to each pixel is perfectly distinctive but matches only under identical conditions. SIFT resolves the trade-off by normalizing the neighbourhood before describing it, so that the descriptor is computed in a frame that the image change cannot disturb.

## The SIFT pipeline

SIFT, the scale-invariant feature transform introduced by David Lowe and first presented in 1999, has four stages. The first finds the extrema of the difference-of-Gaussians in space and scale, as described in the chapter on [interest points and scale](07-interest-points-and-scale.md). The second fixes the scale of each keypoint, which is the scale at which its extremum occurs. The third assigns an orientation to the keypoint, and the fourth builds the descriptor relative to that scale and orientation. Harris-Laplace is a common alternative for the scale stage.

The result is a constellation of keypoints, each with a location, a scale, an orientation and a 128-number descriptor. An image is represented by its set of descriptors, and an object is recognized when enough of its descriptors find matches in the scene. The rest of this section explains the orientation and descriptor stages, because they carry most of the invariance.

## Orientation assignment

At each sample near a keypoint, the gradient magnitude and orientation are

\\[
m(x,y) = \sqrt{I\_x^2 + I\_y^2}, \qquad \theta(x,y) = \operatorname{atan2}(I\_y,\\, I\_x).\\]

The orientations are gathered into a histogram over 36 bins of 10 degrees each. Each sample votes with weight \\(m\\) multiplied by a Gaussian window whose standard deviation is 1.5 times the keypoint scale, so that samples near the keypoint count more. The peak of the histogram is the dominant orientation. In Lowe's formulation, any other peak with at least 80 percent of the peak height produces an additional keypoint at the same location and scale, with that orientation.

The reason this gives rotation invariance is simple. Suppose the patch is rotated by an angle \\(\varphi\\). Every gradient keeps its magnitude, and its orientation increases by \\(\varphi\\). The histogram therefore shifts by \\(\varphi\\), and its peak shifts with it. Measure every angle relative to the peak,

\\[
\theta\_{\text{rel}} = \theta - \theta\_{\text{peak}},\\]

and the rotation disappears: both patches produce the same relative histogram, and so the same descriptor.

**Example (dominant orientation of a small patch).** The following example uses an illustrative patch, not a real image. Eight gradient samples fall in the eight directions of the histogram, numbered from east counterclockwise, so that bin 0 is E, bin 1 is NE, bin 2 is N, bin 3 is NW, bin 4 is W, bin 5 is SW, bin 6 is S and bin 7 is SE. The raw counts are

\\[
h = (0,\\; 0,\\; 1,\\; 2,\\; 4,\\; 1,\\; 0,\\; 0),\\]

which total eight. The raw histogram is noisy: a single sample moves a bin by a whole unit, and the bin with the largest count is not reliably the dominant direction. Circular smoothing with the kernel \\((1, 2, 1)/4\\) spreads each count to its neighbours,

\\[
s\_k = \tfrac{1}{4}\bigl( h\_{k-1} + 2h\_k + h\_{k+1} \bigr), \qquad \text{indices taken mod } 8.\\]

For the counts above this gives

\\[
s = (0,\\; 0.25,\\; 1.00,\\; 2.25,\\; 2.75,\\; 1.50,\\; 0.25,\\; 0).\\]

Check the bin W, \\(k = 4\\): \\(s\_4 = (h\_3 + 2h\_4 + h\_5)/4 = (2 + 8 + 1)/4 = 2.75\\). The largest smoothed value is at bin 4, which is W, so the dominant orientation is west. Re-indexing the histogram so that W becomes bin 0, and counting counterclockwise from it, gives the relative counts

\\[
h\_{\text{rel}} = (4,\\; 1,\\; 0,\\; 0,\\; 0,\\; 0,\\; 1,\\; 2),\\]

in the order W, SW, S, SE, E, NE, N, NW. A rotation of the patch would shift the raw histogram, but \\(h\_{\text{rel}}\\) would be unchanged. The figure shows the three stages.

![Three histograms for the worked orientation example: raw counts, smoothed values with the peak at W shaded, and the re-indexed counts with the peak as bin zero](figures/cv08-orientation-histogram.png)

*Figure: left, the raw counts of eight gradient directions in the illustrative patch, which total eight. Centre, the same histogram after circular smoothing with the kernel (1, 2, 1) divided by 4. The peak is the W bin, shaded orange, with smoothed value 2.75. Right, the histogram re-indexed so that the peak is bin zero, with the remaining bins counted counterclockwise from it. The descriptor is built in these re-indexed coordinates.*

## Building the descriptor

With the keypoint's scale and orientation known, the descriptor is built in a normalized frame. The sampling grid is rotated so that the dominant orientation points in a fixed direction, and it is scaled so that the keypoint's detected scale corresponds to a fixed size. The result is a window of 16 by 16 gradient samples, centred on the keypoint, in the same canonical frame whatever the original image looked like. Those two normalizations are what make the descriptor invariant to rotation and scale.

Each sample in the window contributes its gradient to a histogram. The contribution is weighted by its magnitude and by a Gaussian centred on the keypoint with standard deviation equal to half the window width, that is 8 samples,

\\[
g(x,y) = \exp\\!\left( -\frac{x^2 + y^2}{2 \cdot 8^2} \right).\\]

The weighting gives samples near the centre more influence, so a small misplacement of the window changes the descriptor less. The window is divided into a grid of 4 by 4 cells, each 4 by 4 samples. Each cell accumulates an orientation histogram with 8 bins, which covers the full circle at 45 degrees per bin, using the relative angles from the orientation stage. Sixteen cells with eight bins each give \\(16 \times 8 = 128\\) numbers.

Two further devices make the descriptor smooth. The first is trilinear interpolation. A sample does not vote only into the cell and bin that contain it. It shares its weight between the two nearest cells in each spatial direction and the two nearest bins in orientation. If the offsets of the sample from the centres of a cell and a bin are \\(d\_x\\), \\(d\_y\\) and \\(d\_\theta\\), measured in units of cells and bins, the sample contributes

\\[
w = (1 - \lvert d\_x \rvert)\\,(1 - \lvert d\_y \rvert)\\,(1 - \lvert d\_\theta \rvert)\\]

to each of the eight combinations of neighbouring cell and bin, with terms of zero for any neighbour more than one unit away. The weights sum to one. A small shift of the sample moves weight smoothly from one bin to the next, so the descriptor changes gradually instead of jumping when the sample crosses a bin edge. This matters because a re-detected point is rarely placed in exactly the same spot.

The second device is the normalization. The 128 numbers form a vector \\(v\\). Lowe's formulation clips the values, so that no single large gradient dominates, and then renormalizes:

\\[
v\_i \leftarrow \min(v\_i,\\; 0.2), \qquad v \leftarrow \frac{v}{\lVert v \rVert}.\\]

The clipping threshold of 0.2 is the value of the original formulation. Clipping limits the influence of the largest gradients, which are the ones most affected by saturation and other nonlinear changes in brightness. The first normalization by \\(\lVert v \rVert\\) is what makes the descriptor independent of contrast. If the image is multiplied by \\(a > 0\\), every gradient is multiplied by \\(a\\), so \\(v\\) becomes \\(av\\), and \\(v / \lVert v \rVert\\) is unchanged. If a constant is added to the image, the gradients do not change at all. Before clipping, the descriptor is therefore invariant to gain and offset, and the clipping keeps it stable under the nonlinear changes that the vector normalization alone does not remove.

![Sampling window divided into a four by four grid of cells with eight-direction histograms, and the stacked 128-number vector as a sixteen by eight array](figures/cv08-sift-descriptor.png)

*Figure: left, the 16 by 16 window divided into a 4 by 4 grid of cells, with an eight-direction histogram in each cell drawn as spokes whose lengths are the bin values. The values are illustrative and were not computed from an image. Right, the same sixteen histograms stacked into a 16 by 8 array, cell by cell, which is the 128-number vector after clipping and normalization. Each row is one cell and each column is one orientation bin.*

### Why these parameters

Lowe chose the grid and the number of bins by experiment, measuring the fraction of correct nearest-descriptor matches on many images that had been rotated, scaled, stretched, brightened and corrupted by noise. A 4 by 4 grid beat 2 by 2 and 3 by 3, and the score levelled off there. For orientation, 8 bins were much better than 4, and 16 were barely better than 8.

The overall correct-match rate under combined perturbations was above 70 percent in the reported tests. An example that combined a rotation of 15 degrees, a scale of 90 percent, a stretch of 10 percent, a brightness reduction of 10 percent, a contrast change and added noise still gave a match rate of 78 percent. A rate near 50 percent in some tests is enough for matching, because the subsequent geometric fit needs only a subset of correct matches, and the incorrect matches are arbitrary: they do not agree with any single transformation, so the fit can ignore them.

The US patent on SIFT, held by the University of British Columbia, expired in 2020, so the method can now be used commercially without a licence.

## Matching: nearest neighbours and hashing

Each keypoint in one image is matched to the keypoint in the other image whose descriptor is nearest in Euclidean distance. Exhaustive search computes every distance. For \\(n\_1\\) and \\(n\_2\\) descriptors, that is \\(n\_1 n\_2\\) distances in 128 dimensions. With 1000 descriptors in each image the count is \\(10^6\\), and with 10,000 it is \\(10^8\\), which is too slow for real-time work.

A k-d tree partitions the data by splitting along the coordinate axes, with a binary decision at each node. In low dimensions a query descends the tree in about \\(\log n\\) steps. In 128 dimensions the query lies close to many of the splitting planes, and an exact search must backtrack into most of the tree. Best-Bin-First changes the search order. Each unexplored branch, called a bin, is kept in a priority queue ordered by how close the query lies to its splitting plane, and the most promising bin is examined first. The search stops after a fixed number of bins, and that limit is what makes the method approximate. The reported speed-up is two to three orders of magnitude, and the true nearest neighbour is found about 95 percent of the time. A missed neighbour usually costs one match, and the matching pipeline can afford that loss.

Wavelet-based hashing reduces the candidates in a different way. Three Haar-type filters are applied to the neighbourhood of the descriptor. The first has a positive block on one side and a negative block on the other. The second is the same split in the other orientation. The third has two positive blocks and two negative blocks. The arrangement of the third filter is not specified precisely in the description used here, so the standard two-dimensional Haar form is assumed, in which the positive blocks lie on one diagonal and the negative blocks on the other. Each filter gives one number. Each number is quantized into ten bins, and the bin edges overlap. The three bin indices form a code, and only descriptors with the same code are compared. There are \\(10 \times 10 \times 10 = 1000\\) possible codes, but the overlap means that a value close to a bin edge belongs to two bins, so two nearby descriptors share a code with high probability. The number of candidates falls by two to three orders of magnitude.

Locality-sensitive hashing is the principle behind this. An ordinary hash function is designed so that different items fall into different bins. A locality-sensitive hash function \\(g\\) has the opposite aim. For a distance threshold \\(r\_1\\) and a larger threshold \\(r\_2\\), it satisfies

\\[
\Pr\bigl[g(x) = g(y)\bigr] \ge p\_1 \text{ when } d(x,y) \le r\_1, \qquad \Pr\bigl[g(x) = g(y)\bigr] \le p\_2 \text{ when } d(x,y) \ge r\_2,\\]

with \\(p\_1 > p\_2\\). A simple example shows why such functions exist. Take random hyperplanes through the origin and assign each vector a bit according to the side of the hyperplane on which it falls. Two unit vectors at angle \\(\theta\\) are separated by a random hyperplane with probability \\(\theta/\pi\\), so they agree in one bit with probability \\(1 - \theta/\pi\\). For \\(\theta = 10^\circ\\) this is \\(0.944\\), for \\(60^\circ\\) it is \\(0.667\\), and for \\(90^\circ\\) it is \\(0.5\\). Concatenating \\(k\\) such bits makes the collision probability \\((1 - \theta/\pi)^k\\), which falls quickly for distant vectors, and several independent tables raise the chance that a true neighbour collides in at least one of them. A kernelized variant of this idea applies a kernel mapping to the SIFT descriptors before hashing. The kernel acts on descriptors, not on image pixels.

## Accepting matches: thresholds and the ratio test

Nearest-neighbour search returns a best match for every descriptor, whether or not that match is correct, so a rule for accepting matches is needed. The first candidate rule thresholds the distance: accept a match if the sum of squared differences between the two descriptors is below a threshold. The difficulty is that the distances of correct matches and of incorrect matches overlap. An incorrect match is a point whose true counterpart is absent or occluded, and its best score can still be low when the descriptor space is crowded. A fixed threshold on the absolute distance therefore cannot separate the two groups well. When each putative match is labelled correct or incorrect, the distributions of the best distances overlap, and no single threshold is clean.

Lowe's ratio test compares the best match with the second best. For a feature, find its nearest neighbour at distance \\(d\_1\\) and its second nearest at distance \\(d\_2\\), and accept the match only if \\(d\_1 / d\_2\\) is below a threshold. The reason lies in what each case looks like. For a correct match, the true counterpart is distinctive, so the best candidate is much closer than any other, and the ratio is small. For an incorrect match, the true counterpart is missing, so the best and second-best candidates are both arbitrary points that happen to resemble the feature, and their distances are similar, so the ratio is near one. The ratio measures how distinctive the best match is relative to the local crowd of candidates, and that is what the absolute threshold could not measure.

In the comparison used here, correct matches have ratios near 0.1, and incorrect matches begin at ratios of roughly 0.2 to 0.3. Those values are approximate, because they could not be checked against the underlying plot. Lowe's threshold of about 0.8 applies to ratios of Euclidean distances, which is 0.64 for squared distances. Thresholding the ratio discards some correct matches, which is acceptable when many correct matches are available.

## Recognition with SIFT

Recognition of a known object has two phases. In training, the object is isolated, for example against a plain background, and its keypoints and descriptors are computed and stored. In testing, the keypoints of the scene are computed and each is matched to its best candidate among the object's descriptors.

Many of the matches are wrong, so the geometric consistency of the matches is tested. The transformation between the object and the scene is assumed to be affine, and an affine transformation needs three point pairs. The number of pairs needed for each transformation follows from counting degrees of freedom. Each correspondence gives two equations, one for each image coordinate. A translation has two degrees of freedom and needs one pair. A similarity transformation, with translation, rotation and scale, has four and needs two. An affine transformation has six, covering translation, rotation, scale and shear, and needs three. A homography has eight independent parameters once the overall scale is removed, and needs four.

The test procedure is therefore: choose three matches at random, compute the affine transformation they imply, map every object keypoint through it, and count how many land on matching keypoints in the scene. A correct triple of matches gives many agreeing points, and a wrong triple gives almost none. The search over triples is the subject of the next section.

The method tolerates occlusion, because only a few correct matches are needed. A telephone in a cluttered scene was recognized from about fifteen matches, and a shoe partly covered by a box of groceries from the matches on its front and back. A consumer robot dog used the same principle to find its charging station as it walked around, since the station is found despite rotation, translation and change of scale.

## Least squares and its limits

Consider a line \\(y = mx + b\\) and data points \\((x\_1, y\_1), \dots, (x\_n, y\_n)\\). The least-squares fit minimizes the sum of squared vertical residuals,

\\[
E(m,b) = \sum\_{i=1}^{n} \bigl( y\_i - m x\_i - b \bigr)^2 .\\]

Write \\(\mathbf{h} = (m, b)^T\\) and let \\(X\\) be the matrix whose rows are \\((x\_i, 1)\\). Then \\(E = \lVert \mathbf{y} - X\mathbf{h} \rVert^2\\). Setting the derivative with respect to \\(\mathbf{h}\\) to zero gives the normal equations \\(X^T X \mathbf{h} = X^T \mathbf{y}\\), and therefore

\\[
\mathbf{h} = (X^T X)^{-1} X^T \mathbf{y}.\\]

This is the pseudoinverse solution. Vertical least squares has two defects. It measures error in the \\(y\\) direction only, so the answer changes if the coordinates are rotated. And a vertical line cannot be written in the form \\(y = mx + b\\) at all.

A better model is the line \\(a x + b y = d\\), with \\((a, b)\\) a unit normal, so that \\(a^2 + b^2 = 1\\). The residual of a point is its perpendicular distance, \\(a x\_i + b y\_i - d\\). Minimizing the sum of squared residuals over \\(d\\) gives \\(d = a\bar{x} + b\bar{y}\\), where \\(\bar{x}\\) and \\(\bar{y}\\) are the means, so the line passes through the centroid of the points. Substituting back, let \\(U\\) be the matrix whose rows are \\((x\_i - \bar{x}, y\_i - \bar{y})\\) and let \\(\mathbf{h} = (a,b)^T\\). The error becomes \\(\lVert U\mathbf{h} \rVert^2\\). Minimizing this subject to \\(\lVert \mathbf{h} \rVert = 1\\) uses a Lagrange multiplier \\(\lambda\\),

\\[
\frac{\partial}{\partial \mathbf{h}} \bigl[ \mathbf{h}^T U^T U \mathbf{h} - \lambda(\mathbf{h}^T \mathbf{h} - 1) \bigr] = 0
\quad\Longrightarrow\quad
U^T U \mathbf{h} = \lambda \mathbf{h}.\\]

The vector \\(\mathbf{h}\\) is therefore an eigenvector of \\(U^T U\\), and the error at that eigenvector is \\(\mathbf{h}^T U^T U \mathbf{h} = \lambda\\). The minimum is the eigenvector with the smallest eigenvalue, which is the last right singular vector of \\(U\\). The multiplier is essential. Without it the stationarity condition reads \\(U^T U \mathbf{h} = 0\\), which has a non-trivial solution only when \\(U^T U\\) is singular, and the constraint \\(\lVert \mathbf{h} \rVert = 1\\) is what selects the eigenvector and excludes the trivial solution \\(\mathbf{h} = 0\\).

Why is perpendicular error the right criterion? The answer lies in the noise model. Suppose each measured point is a point of the true line displaced perpendicular to the line by Gaussian noise of variance \\(\sigma^2\\). Then the likelihood of the data is a product of Gaussians in the perpendicular distances, and maximizing it is the same as minimizing the sum of squared perpendicular distances. Vertical least squares is the maximum-likelihood estimate in the case where only the vertical coordinate is noisy.

The Gaussian model also shows where least squares fails. A single point far from the line contributes its squared residual to the sum, and that squared residual can dominate everything else. Take six points on the line \\(y = 2x + 1\\), at \\(x = 0, 1, \dots, 5\\), and move the last one from \\(y = 11\\) to \\(y = 31\\). The least-squares fit changes from slope 2 and intercept 1 to slope \\(34/7 \approx 4.86\\) and intercept \\(-2.81\\). The five good points are ignored in favour of the one outlier. The outlier does not come from the Gaussian model, so the fit has no way to recognize it as an error.

## Robust error functions

A robust estimator replaces the squared residual with a function \\(\rho(u;\sigma)\\) that grows more slowly for large residuals, and minimizes \\(\sum\_i \rho(r\_i;\sigma)\\), where \\(r\_i\\) is the residual of the \\(i\\)-th point and \\(\sigma\\) is a scale. The function used here is

\\[
\rho(u;\sigma) = \frac{u^2}{\sigma^2 + u^2}.\\]

For \\(\lvert u \rvert \ll \sigma\\), the denominator is close to \\(\sigma^2\\) and \\(\rho \approx u^2/\sigma^2\\), so the function is quadratic and behaves like ordinary least squares. For large \\(\lvert u \rvert\\), \\(\rho\\) approaches 1 and levels off. A large outlier therefore contributes a bounded amount to the sum, however far away it lies.

The bound can be seen directly in the derivative. Differentiating,

\\[
\psi(u) = \rho'(u) = \frac{2\sigma^2 u}{(\sigma^2 + u^2)^2},\\]

which is the influence of a residual on the fit. It tends to zero as \\(\lvert u \rvert \to \infty\\), so an outlier stops pulling the fit once it is far enough away. The influence is largest where its derivative vanishes. Setting \\(d\psi/du = 0\\) gives \\((\sigma^2 + u^2)^2 = 4u^2(\sigma^2 + u^2)\\), so \\(\sigma^2 + u^2 = 4u^2\\), and the maximum lies at \\(\lvert u \rvert = \sigma/\sqrt{3}\\). Minimizing \\(\sum \rho\\) can be carried out by iteratively reweighted least squares, in which each residual receives the weight \\(\rho'(u)/u = 2\sigma^2 / (\sigma^2 + u^2)^2\\) in a weighted least-squares fit that is repeated until it converges.

The scale \\(\sigma\\) matters a great deal. If it is too small, nearly every point has a residual much larger than \\(\sigma\\), and every point is saturated. The fit then has almost no gradient to follow and settles on a line that lies somewhere among the points. If \\(\sigma\\) is too large, the function is quadratic over the range of the outliers, and the fit is pulled toward them as in least squares. The figure shows how the shape changes with \\(\sigma\\). A useful value lies between the scale of the noise on the good points and the size of the outliers, and the choice is usually made by experiment.

![Left, the robust error function for three values of sigma, quadratic near zero and levelling off at one. Right, the influence function, which returns to zero for large residuals](figures/cv08-robust-rho.png)

*Figure: left, the robust error function rho of u equal to u squared divided by sigma squared plus u squared, for sigma equal to 0.5, 1 and 2. It is quadratic near zero and levels off at 1 for large residuals. Right, its derivative, the influence of a residual on the fit. The influence returns to zero for large residuals, and it peaks at a residual of sigma divided by the square root of three. A smaller sigma reaches the level-off sooner, so large residuals stop mattering at smaller distances.*


## RANSAC

Feature-based alignment combines the pieces above into four steps. Features are extracted with a detector and described with a descriptor. Putative matches are computed with a fast search and the ratio test. The procedure then loops: it hypothesizes a transformation from a subset of the matches and verifies it by counting how many other matches are consistent with it. Finally, the verified transformation is applied. The verification step is where the robust fit of this section lives.

Random sample consensus, usually called RANSAC, was introduced in 1981. Its premise is that the wrong matches do not agree with one another. Each incorrect match is essentially random, so a model that many matches support is probably correct, and a model supported by only a few matches is probably built from outliers. Voting over the parameter space of the model, as the Hough transform does, is impractical when the model has many parameters, because the number of cells grows rapidly with the dimension. RANSAC avoids the grid by sampling the parameter space at random.

The smallest number of point pairs from which a model can be computed is the size \\(s\\) of the minimal set. A line needs 2 points. A translation needs 1 pair, a similarity transformation 2, an affine transformation 3 and a homography 4. The fundamental matrix needs 7 pairs in the seven-point method, which yields up to three solutions, or 8 pairs in the eight-point method, which is linear.

The general algorithm has four steps.

1. Select \\(s\\) matches at random from the putative matches.
2. Instantiate the model from the sample, for example by computing the line, the homography or the fundamental matrix.
3. Form the consensus set: the matches whose residual under the model is below the threshold \\(t\\). These are the inliers.
4. Repeat for \\(N\\) samples, and keep the model with the largest consensus set. Refit the model by least squares to all of that set, because a model estimated from a minimal sample is noisy.

**The threshold.** To set \\(t\\) analytically, a noise model is needed. Suppose the residual of an inlier is Gaussian with standard deviation \\(\sigma\\). The probability that a residual lies within \\(t\\) of zero is \\(P(\lvert d \rvert < t)\\), and for 95 percent of the inliers to fall inside the threshold, \\(t = 1.96\\,\sigma\\), so \\(t^2 = 3.84\\,\sigma^2\\). A 99 percent threshold is \\(t = 2.576\\,\sigma\\), so \\(t^2 = 6.63\\,\sigma^2\\). These values apply to a one-dimensional residual, such as a distance from a line. When the residual is measured in both image coordinates, the squared distance follows a chi-squared law with two degrees of freedom, and the 95 percent point is \\(5.99\\,\sigma^2\\).

**The number of samples.** The aim is to choose \\(N\\) so that, with probability \\(p\\), at least one sample consists only of inliers. Let \\(e\\) be the fraction of outliers, so the fraction of inliers is \\(1 - e\\). A sample of \\(s\\) matches is all inliers with probability \\((1-e)^s\\). It contains at least one outlier with probability \\(1 - (1-e)^s\\). Over \\(N\\) independent samples, all of them contain an outlier with probability \\(\bigl(1 - (1-e)^s\bigr)^N\\). The requirement that this be no more than \\(1 - p\\) gives

\\[
N \ge \frac{\log(1-p)}{\log\bigl(1 - (1-e)^s\bigr)}.\\]

For \\(p = 0.99\\) and \\(e = 0.5\\), \\(\log(0.01) = -4.605\\). For \\(s = 2\\), \\(1 - (0.5)^2 = 0.75\\), so \\(N \ge 16.0\\), and \\(N = 17\\). For \\(s = 4\\), \\(1 - (0.5)^4 = 0.9375\\), so \\(N \ge 71.4\\), and \\(N = 72\\). For \\(s = 8\\), \\(1 - (0.5)^8 = 0.99609\\), so \\(N \ge 1176.6\\), and \\(N = 1177\\). The required number grows slowly with the outlier fraction at small \\(s\\), but steeply with \\(s\\). A homography at 80 percent outliers still needs only about 2900 samples, which is practical, and the figure shows the whole range.

![Number of RANSAC samples against outlier fraction for minimal sets of size 2, 4 and 8, with the 50 percent values marked](figures/cv08-ransac-samples.png)

*Figure: the number of samples N needed for a 99 percent chance of at least one all-inlier sample, plotted against the outlier fraction e in percent, for minimal sets of size 2, 4 and 8. The vertical axis is logarithmic. The dots mark the values at 50 percent outliers, 17, 72 and 1177, which are the values given in the text. The curves depend only on e, p and s. They do not depend on how many putative matches there are.*

The formula contains no term for the number of putative matches. The cost of RANSAC therefore depends on the outlier fraction and the size of the minimal set, not on the size of the problem. Adding more features increases the cost of the matching stage, but not the number of samples needed for the fit.

**Example (translation with RANSAC).** Suppose seven putative matches are proposed for a pure translation, and each match gives a displacement. The displacements are (10, 4), (10, 5), (9, 4), (11, 4) and (10, 3), together with (−6, 12) and (−5, 11). Take the first match as a hypothesis, a translation of (10, 4). Using a tolerance of 1.5 pixels, the matches with displacements (10, 4), (10, 5), (9, 4), (11, 4) and (10, 3) all agree with it, since each lies within one pixel of (10, 4). That is five of seven. Take the match with displacement (−6, 12) as another hypothesis. Only the match (−5, 11) lies within 1.5 pixels of it, since the two differ by \\(\sqrt{2} \approx 1.41\\). That is two of seven. The first hypothesis is preferred. The five consistent displacements average to \\(\bigl((10+10+9+11+10)/5,\\; (4+5+4+4+3)/5\bigr) = (10, 4)\\). A robust average is possible but unnecessary here, because RANSAC has already removed the outliers, and the remaining points differ only by Gaussian noise, for which the plain mean is the maximum-likelihood estimate.

**Homography.** For a homography, the loop is the same with \\(s = 4\\). Four pairs at random determine \\(H\\) exactly, since each pair gives two equations and the eight equations fix the eight free parameters. Each putative match is mapped through \\(H\\), and the squared distance to its putative partner is compared with the threshold. The count of inliers is recorded, and the best \\(H\\) is kept. The final estimate is not the sample \\(H\\). It is a least-squares fit of \\(H\\) to all the inliers of the best set, which averages out the noise of the four-point sample.

**Adaptive stopping.** The fraction \\(e\\) is not known in advance, and the formula for \\(N\\) needs it. The procedure therefore estimates \\(e\\) as it goes. It starts from \\(e = 1\\), for which \\(N\\) is infinite, and sets the sample count to zero. Each sample is drawn, the model is computed and its inliers are counted. The new estimate \\(e' = 1 - (\text{inliers}/\text{total matches})\\) replaces \\(e\\) whenever it is smaller, and \\(N\\) is recomputed. The loop stops when the sample count reaches \\(N\\). Since \\(e\\) can only decrease, \\(N\\) can only decrease, so the loop terminates. The threshold \\(t\\) must still be chosen, and in practice it is tuned by trying values until the result looks right, because a noise model for the matches is rarely known in advance.

**Applications.** RANSAC has been used to recognize objects from random triples of matches, to fit the fundamental matrix (in one example, 99 of 188 putative matches were inliers, although about half of all the matches were wrong), and to separate a table plane from the objects on it in depth data from a robot's sensors.

## Summary

- A descriptor summarizes a neighbourhood in a frame normalized by the keypoint's orientation and scale. Its design aims at invariance to the changes that imaging produces and sensitivity to everything else.
- The SIFT descriptor uses 16 cells of 8 bins, giving 128 numbers. Trilinear interpolation makes it smooth, and the clip-and-normalize step makes it stable under gain, offset and saturation.
- Exhaustive matching is quadratic in the number of descriptors. Best-Bin-First, wavelet-based hashing and locality-sensitive hashing trade a small loss of exactness for a large reduction in the number of comparisons.
- Vertical least squares is the maximum-likelihood fit only when the vertical coordinate alone is noisy. When the noise is Gaussian and perpendicular to the line, total least squares, solved by an eigenvector, is the maximum-likelihood fit. A single outlier can dominate either squared error.
- Lowe's ratio test accepts a match only when its best distance is clearly smaller than its second-best distance, which measures distinctiveness relative to the local crowd of candidates.
- A robust function such as \\(u^2/(\sigma^2 + u^2)\\) bounds the influence of each residual, with its influence peaking at \\(\sigma/\sqrt{3}\\). The scale must be chosen with care.
- RANSAC samples minimal sets, counts inliers, and refits on the best consensus set. The number of samples depends only on the success probability, the outlier fraction and the size of the minimal set, and not on the number of matches.

## See Also

- [Homographies and Two-View Geometry](06-homographies-and-two-view-geometry.md)
- [Interest Points and Scale](07-interest-points-and-scale.md)
- [Discriminative Classifiers and Visual Words](13-discriminative-classifiers-and-visual-words.md)
