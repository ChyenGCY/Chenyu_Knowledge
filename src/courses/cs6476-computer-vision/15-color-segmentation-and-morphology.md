# Color, Segmentation and Binary Morphology

Pixels carry more than brightness, and most of what a vision system does with them depends on how they are described. This chapter follows three steps: the first asks what color is and how it is stored, the second groups pixels into regions by clustering and graph cutting, and the third cleans up the binary masks that result using mathematical morphology.

## Color as a perceptual quantity

Light has a spectrum, a function of wavelength, but the eye does not record spectra. It records a few weighted averages of the spectrum, and everything about color follows from that fact.

### Cones and tristimulus theory

The retina holds two kinds of light receptor. Rods work at low light levels and do not discriminate color. Cones work in brighter light, provide color vision, and are concentrated in the fovea, the central region of sharpest vision. There are three cone types, with sensitivities peaking at long, medium and short wavelengths. They are often labeled red, green and blue, but the labels mislead: each cone responds to a broad band, and the long-wavelength cone responds strongly to orange and yellow. The names L, M and S describe them more accurately. Most cones are L or M, and S cones are a small minority.

Let a light have spectrum \\( S(\lambda) \\), and let cone type \\( k \\) have sensitivity \\( \sigma\_k(\lambda) \\). The response of that cone is

\\[
c\_k = \int S(\lambda) \\, \sigma\_k(\lambda) \\, d\lambda, \qquad k \in \\{ L, M, S \\}.\\]

**Tristimulus theory.** Color is determined by the three numbers \\( (c\_L, c\_M, c\_S) \\). Two lights with the same triple look identical even when their spectra differ. Such lights are called metamers. A spectrum cannot be recovered from three numbers, so the eye does not measure the spectrum; it measures three weighted averages of it.

### Color matching and linearity

The classic measurement is a color-matching experiment. An observer views a test light and adjusts the intensities of three fixed primaries until the two halves of a split field match. Repeating the match at each wavelength gives three color-matching functions, \\( \bar r(\lambda) \\), \\( \bar g(\lambda) \\) and \\( \bar b(\lambda) \\). For some wavelengths the match needs a negative amount of one primary, which means adding that primary to the test side. Those negative lobes are inconvenient, and they are why colorimetry introduced the CIE transform below, whose weights are all nonnegative.

The experiment also shows that color mixing is linear in the cone responses. The cone responses to a mixture are the sums of the responses to its parts. Red light plus green light stimulates the L and M cones about as a yellow light does, so the two look alike even though their spectra differ. Light does not average wavelengths; the visual system averages responses.

### Luminance and chroma

People notice changes in luminance much more readily than changes in hue or saturation. Text drawn in two colors of equal luminance, an isoluminant pair, is hard to read even though the colors are clearly different. This asymmetry is why color can be stored with less precision than brightness, a point that returns in the discussion of YUV.

## Color spaces

### Chromaticity and gamut

The CIE XYZ space is a linear recombination of the color-matching functions, chosen so that all weights are nonnegative and Y measures luminance. Brightness is removed by normalizing:

\\[
x = \frac{X}{X+Y+Z}, \qquad y = \frac{Y}{X+Y+Z}\\]

Plotting x against y gives the chromaticity diagram. Its curved outer edge, the spectral locus, holds the pure spectral colors, and white lies near the center. A device can reproduce only the colors inside its gamut, a sub-region of the diagram. The sRGB gamut, the standard for most monitors, is a small triangle, and printers have irregular gamuts of their own. A color outside a device's gamut must be mapped to the nearest reproducible color, which changes it.

### Lab and hue

CIE Lab uses a lightness coordinate L and two opponent axes a and b. It was designed so that Euclidean distance roughly tracks perceived difference, which makes it useful for judging whether two colors look different. Its polar form gives chroma and hue:

\\[
C = \sqrt{a^2 + b^2}, \qquad h = \operatorname{atan2}(b, a)\\]

**Hue distance.** Hue is an angle, and it wraps around. Subtracting two hue angles naively gives the wrong answer near the seam at 0 and 360 degrees. The distance between hues \\( h\_1 \\) and \\( h\_2 \\) is

\\[
d\_h(h\_1, h\_2) = \min\bigl(\lvert h\_1 - h\_2 \rvert, \\; 360 - \lvert h\_1 - h\_2 \rvert\bigr)\\]

For hues 225 and 75 the raw difference is 150, and the wrapped distance is also 150. For hues 45 and 315 the raw difference is 270, but the wrapped distance is \\( \min(270, 90) = 90 \\). The two hues sit on either side of the seam, as the hue wheel below shows.

![Hue wheel with hues 45 and 315 marked on either side of the 0/360 seam](figures/15-hue-wraparound.png)

*Read the wheel as the hue angle around the circle. The short arc across the seam is the true difference, 90 degrees. Subtracting the two numbers gives the long arc, 270 degrees, which is the wrong distance for a hue.*

HSV and HSL are cylindrical rearrangements of RGB. They are convenient to compute but perceptually crude, since they give a full circle of hue at every height, although near black and white a surface can barely show a hue. A double cone, which narrows toward both ends, is closer to perception.

## Digital color: RGB, luma and chroma

### RGB space and its limits

A color image stores at each pixel a three-vector \\( (R, G, B) \\). With 8-bit storage each channel runs from 0 to 255. Plotting the pixels of an image in the RGB cube, each at the point given by its own color, turns the image into a cloud of points. Pixels of similar color form clusters, and a pixel in the apple cluster is probably part of an apple. Segmentation by color is therefore a matter of finding these clusters.

The obvious tool, a box filter that accepts pixels whose channels fall in given ranges, works less well than it seems. Consider one hue at several brightnesses. Changing the intensity moves a pixel along a ray from black toward the hue, so the shades of one color form an elongated diagonal cluster. An axis-aligned box that covers the whole diagonal also takes in unwanted colors, and a tighter box loses the darkest and brightest shades. This is why a red filter in RGB keeps dark green pixels, which contain some red, and still misses parts of the apple edges.

### Luma and chroma

Separating intensity from color helps. Define the luma Y as a weighted sum of the channels. A widely used choice, from the ITU-R BT.601 video standard, is

\\[
Y = 0.299 R + 0.587 G + 0.114 B, \qquad U = 0.492 (B - Y), \qquad V = 0.877 (R - Y)\\]

Y is the gray-scale image a monochrome television would show, and U and V carry the chroma, blue and red measured relative to brightness. The transformation is linear, so a box in (Y, U, V) is a rotated box in RGB. A box in the UV plane, together with a limit on luma such as Y between 0 and 150, selects the red fruit in the example image well. Without the luma limit, bright white background pixels, which have a moderate V value, pass the UV box too. The numerical ranges depend on the encoding, so in practice the box is read off a scatter plot of the image.

YUV is not much better than RGB for clustering alone, since the same selection can be made with rotated RGB boxes. Its real advantage is that luma is separated from chroma, so chroma can be stored with fewer bits.

### Chroma subsampling

Because the eye resolves chroma less finely than luma, a codec can store U and V at lower resolution. In the 4:2:2 format, two horizontally adjacent pixels share one U sample and one V sample, while each keeps its own Y sample. Two pixels then need four samples (two Y, one U and one V), where full 4:4:4 color needs six. The data are cut to two-thirds, with little visible loss. The 4:2:0 format halves the chroma resolution in both directions, which is the usual arrangement in compressed video.

## Segmentation as clustering

### What a segmentation is

A segmentation partitions an image into regions, and the right partition depends on the purpose. Figure-ground segmentation separates a moving animal from its background, and superpixels over-segment the image into a few hundred small patches of similar pixels. No segmentation is uniquely correct, since people draw different boundaries on the same picture.

### The histogram view

Consider a gray image with three flat levels. Its histogram has three spikes, and assigning each pixel to the spike it belongs to segments the image. Noise broadens the spikes into overlapping distributions, and carving the histogram into groups becomes a clustering problem. The general point holds for any image: segmenting an image is clustering its pixels, where each pixel is a point in a feature space built from intensity, color, position, texture or other descriptors.

### K-means

The clustering objective is the sum of squared distances from each point to the mean of its cluster:

\\[
J = \sum\_{k=1}^{K} \sum\_{x \in C\_k} \lVert x - \mu\_k \rVert^2\\]

where \\( C\_k \\) is cluster k and \\( \mu\_k \\) is its mean. Minimizing J is hard because the two unknowns depend on each other. Given the centers, each point goes to the nearest one. Given the assignments, the best center is the mean of its points. Neither is known at the start.

The mean is the right center for a precise reason. For one cluster with points \\( x\_1, \ldots, x\_n \\), set the derivative of the sum of squares to zero:

\\[
\frac{\partial}{\partial \mu} \sum\_{i=1}^{n} \lVert x\_i - \mu \rVert^2 = -2 \sum\_{i=1}^{n} (x\_i - \mu) = 0\\]

which gives \\( \mu = \frac{1}{n} \sum\_{i=1}^{n} x\_i \\). Probability gives the same answer. An isotropic Gaussian with variance \\( \sigma^2 \\) has negative log-likelihood \\( \lVert x - \mu \rVert^2 / (2\sigma^2) \\) plus a constant, so minimizing squared error is maximum likelihood under a Gaussian model.

**The K-means algorithm.** K-means resolves the dilemma by alternating the two steps:

1. Choose K starting centers, for example at random.
2. Assign each point to its nearest center.
3. Move each center to the mean of the points assigned to it.
4. Repeat from step 2 until the assignments stop changing.

Each step cannot increase J. The assignment step moves every point to its nearest center, and the mean minimizes the within-cluster sum for fixed members. There are only finitely many partitions, so the procedure stops at a local minimum of J. The result depends on the starting centers, and a different start can give a different segmentation.

### Feature spaces

Clustering intensity alone uses one number per pixel. Clustering color separates objects that share brightness but differ in hue. In an image of cabbage and broccoli the two vegetables have similar intensity and very different colors, and only the color clustering separates them. Adding position to the feature vector brings in spatial coherence: two dark regions of similar intensity, such as an ear and an eye, fall into different clusters when they lie far apart. Because the distance combines all the features, their relative scaling decides how much each one matters.

Color alone has blind spots. Two peppers of the same color fall into one cluster, and only position, when the peppers are apart in the image, can separate them. K-means also needs K in advance, and nothing in the method selects it. It is sensitive to starting centers and to outliers, it assumes compact, roughly spherical clusters, and it stores the membership of every pixel, which costs memory on large images.

## Mean shift

### Modes and the mean shift vector

K-means assumes that each group is a compact blob around a center. Mean shift makes a different assumption: the feature points are drawn from a density with peaks, called modes, and each mode is a segment. It has no K to choose.

Estimate the density with a Gaussian kernel of bandwidth h. In d dimensions, with n sample points \\( x\_i \\),

\\[
\hat p(x) = \frac{1}{n (2\pi h^2)^{d/2}} \sum\_{i=1}^{n} \phi\_i(x), \qquad \phi\_i(x) = \exp\\!\Bigl(-\frac{\lVert x - x\_i \rVert^2}{2h^2}\Bigr)\\]

**The mean shift vector.** The window mean is the weighted center of mass of the points under a Gaussian window centered at x,

\\[
m(x) = \frac{\sum\_{i} x\_i \\, \phi\_i(x)}{\sum\_{i} \phi\_i(x)}\\]

and the mean shift vector is \\( m(x) - x \\). Its meaning follows from the gradient of the density estimate. Differentiating each term gives \\( \nabla \phi\_i(x) = \frac{x\_i - x}{h^2} \phi\_i(x) \\), so

\\[
\nabla \hat p(x) = \frac{1}{n (2\pi h^2)^{d/2}} \sum\_{i} \frac{x\_i - x}{h^2} \\, \phi\_i(x)\\]

Dividing by \\( \hat p(x) \\), the normalizing constants cancel and the weighted sum becomes the window mean:

\\[
\frac{\nabla \hat p(x)}{\hat p(x)} = \frac{1}{h^2} \cdot \frac{\sum\_{i} (x\_i - x) \\, \phi\_i(x)}{\sum\_{i} \phi\_i(x)} = \frac{m(x) - x}{h^2}\\]

So the mean shift vector is \\( m(x) - x = h^2 \nabla \log \hat p(x) \\). It points uphill along the gradient of the density, and its length is proportional to the gradient. Moving the window center to \\( m(x) \\) and repeating climbs the density until the gradient vanishes, which is a mode.

### Clustering by basins

Each point belongs to the mode that its mean shift trajectory reaches. The starting points whose trajectories end at one mode form that mode's basin of attraction, and the basins partition the feature space. In practice the procedure runs from a sample of starting windows, and the windows that end at the same mode are merged. Each basin then becomes a region of the image.

The figure below shows the idea in one dimension. The sample has two modes, near 1.95 and 4.95, with a valley near 3.25 between them. Starting windows to the left of the valley climb to the left mode, and those to the right climb to the right one.

![Density estimate with two modes and mean shift trajectories from ten starting points](figures/15-mean-shift-modes.png)

*Top: the density estimate of a sample with a Gaussian kernel of bandwidth 0.6, with the two modes marked in blue and the valley between them in red. Bottom: mean shift trajectories from ten starting windows, one row each. Hollow circles mark the starts, filled dots the successive iterates, and the color shows the mode each trajectory reaches.*

For color segmentation the feature vector is usually the chroma coordinates (u, v), or the lightness and chroma (L, u, v), optionally with position (x, y). Spatial and color parts are then given separate bandwidths.

Mean shift finds the modes without being told how many there are, and it makes no assumption about cluster shape. Its main parameter is the window width, which is hard to set and depends on the image. It also fails in high dimensions: with 50 features each cut into 10 buckets there are \\( 10^{50} \\) cells, almost all empty, so a practical window holds too few points. Segmentation feature vectors are kept short for this reason.

## Texture and textons

Two regions can share the same average color and brightness and still differ clearly in texture, as a zebra's stripes differ from a plain gray surface of similar mean brightness. Color alone cannot separate them, so the feature vector at each pixel has to be richer.

**Filter banks and textons.** The remedy is a bank of filters, typically about two dozen, covering several orientations and scales, plus center-surround filters. A derivative-of-Gaussian filter in x responds to vertical edges and one in y to horizontal edges. A window with vertical edges gives a strong x response and a weak y response, a window with both edge orientations gives both, and a flat window gives almost nothing. The vector of filter responses at a pixel is its texture signature.

Texture is then segmented in two stages. First, cluster the response vectors over the whole image. Each cluster center is a *texton*, and every pixel receives the label of its nearest texton. A single texton label does not describe a texture, because a texture contains many textons. So, second, compute the histogram of texton labels in a window around each pixel and cluster these histograms. Windows of one texture have similar histograms and fall into the same cluster.

On a zebra, color clustering breaks the animal into a mess of small regions, because black and white stripes differ strongly in color. Texture clustering gives broad regions that follow the outline, but the thin legs are not separated from the body, most likely because the filter scales are too coarse for them.

## Graph partitioning

### The affinity graph

**Affinity.** Treat each pixel as a node and connect pairs of pixels with links. Each link carries an affinity, a similarity computed from the feature distance:

\\[
w\_{pq} = \exp\\!\Bigl(-\frac{\lVert f\_p - f\_q \rVert^2}{\sigma^2}\Bigr)\\]

where \\( f\_p \\) is the feature vector of pixel p. The affinity is near 1 for similar pixels and falls toward 0 as they differ, and \\( \sigma \\) controls how quickly. Links are usually kept only between nearby pixels, which makes the affinity matrix sparse.

### Cuts and the bias of min-cut

Segmentation becomes cutting the graph. The cost of a cut between sets A and B is the total affinity of the links it breaks:

\\[
\operatorname{cut}(A,B) = \sum\_{p \in A} \sum\_{q \in B} w\_{pq}\\]

The best segmentation cuts weak links and keeps strong ones. The minimum cut can be computed exactly, and by the max-flow min-cut theorem it equals the maximum flow. It has a flaw, however. Isolating one pixel, or a small blob, breaks only a few links, so the minimum cut tends to return tiny pieces. The criterion ignores how large the pieces are.

### Normalized cut

**Normalized cut.** The normalized cut corrects this bias by dividing each cut by the total connection of its piece to the whole graph:

\\[
\operatorname{Ncut}(A,B) = \frac{\operatorname{cut}(A,B)}{\operatorname{assoc}(A,V)} + \frac{\operatorname{cut}(A,B)}{\operatorname{assoc}(B,V)}, \qquad \operatorname{assoc}(A,V) = \sum\_{p \in A} \sum\_{v \in V} w\_{pv}\\]

A small piece has a small association, so its term is large, and cutting off small pieces is penalized. Exact minimization is intractable, so the problem is relaxed to an eigenvalue problem. Let W be the affinity matrix and D the diagonal degree matrix, \\( D\_{ii} = \sum\_j w\_{ij} \\). Define an indicator vector y with \\( y\_i = 1 \\) on A and \\( y\_i = -b \\) on B, where b is chosen so that \\( y^\top D \mathbf{1} = 0 \\). The normalized cut then becomes a ratio of quadratic forms,

\\[
\operatorname{Ncut} = \frac{y^\top (D - W) y}{y^\top D y}\\]

Allowing y to take real values instead of the two discrete values turns the minimization into the generalized eigenproblem

\\[
(D - W) y = \lambda D y\\]

The eigenvector with eigenvalue zero is the constant vector, which gives no split. The eigenvector with the second smallest eigenvalue is the relaxed solution, and thresholding its entries, at zero or at the median for a balanced cut, gives a partition. More segments come from recursive bipartition with a stopping rule based on the strength of the links being cut.

The graph formulation separates the affinity computation, where features and distances are chosen, from a generic partitioning step, and it needs no model of the data distribution. Its cost is the size of the matrices, which is why practical systems use sparse affinities or superpixels.

## Thresholding

A binary image has pixels that are 0 for background and 1 for foreground. Turning a gray image into a binary one needs a cut-off, and a fixed value often fails when illumination changes. Otsu's method chooses the cut from the histogram itself.

**Otsu's criterion.** Assume the histogram is bimodal and split it at a level t into a dark class and a bright class. Write \\( p\_i \\) for the normalized histogram, \\( \omega\_0 = \sum\_{i \le t} p\_i \\) and \\( \omega\_1 = 1 - \omega\_0 \\) for the class probabilities, \\( \mu\_0(t) \\) and \\( \mu\_1(t) \\) for the class means, and \\( \sigma\_0^2(t) \\) and \\( \sigma\_1^2(t) \\) for the class variances. The within-class and between-class variances are

\\[
\sigma\_W^2(t) = \omega\_0 \sigma\_0^2 + \omega\_1 \sigma\_1^2, \qquad \sigma\_B^2(t) = \omega\_0 \omega\_1 (\mu\_0 - \mu\_1)^2\\]

The total variance of the histogram does not depend on t, and it splits into the two parts, \\( \sigma\_T^2 = \sigma\_W^2 + \sigma\_B^2 \\). Minimizing the within-class variance is therefore the same as maximizing the between-class variance, which needs only the class means and weights.

**Worked example.** A four-level example makes this concrete. Let levels 0, 1, 2 and 3 have probabilities 0.4, 0.4, 0.1 and 0.1. The overall mean is 0.9 and the total variance is 0.89. Test the three possible cuts:

- After level 0: \\( \omega\_0 = 0.4 \\), \\( \mu\_0 = 0 \\), \\( \mu\_1 = 1.5 \\), so \\( \sigma\_B^2 = 0.4 \cdot 0.6 \cdot 1.5^2 = 0.54 \\).
- After level 1: \\( \omega\_0 = 0.8 \\), \\( \mu\_0 = 0.5 \\), \\( \mu\_1 = 2.5 \\), so \\( \sigma\_B^2 = 0.8 \cdot 0.2 \cdot 2.0^2 = 0.64 \\).
- After level 2: \\( \omega\_0 = 0.9 \\), \\( \mu\_0 = 0.667 \\), \\( \mu\_1 = 3 \\), so \\( \sigma\_B^2 = 0.9 \cdot 0.1 \cdot 2.333^2 = 0.49 \\).

The cut after level 1 is best. As a check, the within-class variance there is \\( 0.8 \cdot 0.25 + 0.2 \cdot 0.25 = 0.25 \\), and \\( 0.25 + 0.64 = 0.89 \\), the total variance.

For the synthetic histogram in the figure below, 62 percent of pixels are dark, around level 70 with a spread of 14, and 38 percent are bright, around level 175 with a spread of 18. The maximum falls at \\( t = 122 \\), where \\( \omega\_0 \approx 0.621 \\), \\( \mu\_0 \approx 70.1 \\), \\( \mu\_1 \approx 175.1 \\) and \\( \sigma\_B^2 \approx 2598 \\).

![Bimodal histogram with the Otsu cut at level 122, and the between-class variance against the threshold](figures/15-otsu-threshold.png)

*Left: a synthetic histogram with a dark class and a bright class, and the cut at t = 122 that Otsu's method chooses. Right: the between-class variance for every possible cut. Its peak marks the threshold, the cut at which the two classes are most separated.*

With three or more modes, the method is applied again. One mode is split, and if the within-class variance drops only a little, the split was not justified.

## Connected components

The foreground pixels of a binary image form blobs. Connected-components labeling gives each blob its own number, so that objects can be counted, measured and described one at a time. Four-connectivity links a pixel to its north, south, east and west neighbors. Eight-connectivity also includes the diagonals. The two-pass algorithm works as follows.

1. Scan the image row by row, left to right. A foreground pixel whose west and north neighbors are both background receives a new label.
2. A foreground pixel with one labeled neighbor takes that neighbor's label.
3. A foreground pixel whose west and north neighbors carry different labels takes the smaller one and records that the two labels belong to the same object.
4. After the scan, merge the recorded equivalences, for example with a union-find structure, and relabel every pixel with its class representative.

Each pixel is visited a fixed number of times, so the cost is proportional to the number of pixels. **Worked example.** Take this 5 by 5 binary image, with 1 for foreground.

| row | pixels |
|---|---|
| 0 | 1 1 0 0 1 |
| 1 | 0 1 0 1 1 |
| 2 | 0 0 0 1 0 |
| 3 | 1 0 1 1 0 |
| 4 | 1 1 0 0 0 |

In the first pass, the pixel at (0, 0) gets label 1, and (0, 1) joins it. The pixel at (0, 4) has no labeled neighbor to its west or north, so it gets label 2. The pixel at (1, 3) starts label 3. The pixel at (1, 4) has west neighbor 3 and north neighbor 2, so it takes 2 and records that 2 and 3 are equal. Pixel (3, 0) starts label 4, pixel (3, 2) starts label 5, and pixel (3, 3) has west neighbor 5 and north neighbor 3, so it takes 3 and records that 3 and 5 are equal. The equivalence classes are {2, 3, 5}, {1} and {4}. Relabeling {2, 3, 5} as 2 and {4} as 3 gives the final image:

| row | labels |
|---|---|
| 0 | 1 1 0 0 2 |
| 1 | 0 1 0 2 2 |
| 2 | 0 0 0 2 0 |
| 3 | 3 0 2 2 0 |
| 4 | 3 3 0 0 0 |

There are three objects, with 3, 6 and 3 pixels. The object labeled 2 is one connected shape, even though its pixels first received three different labels.

## Dilation and erosion

**Dilation and erosion.** Mathematical morphology operates on sets. Let A be the set of foreground pixels and B a structuring element, a small set of offsets with an origin, usually at its center. Dilation and erosion are defined by translations of B:

\\[
A \oplus B = \bigcup\_{b \in B} (A + b), \qquad A \ominus B = \bigcap\_{b \in B} (A - b)\\]

A dilation output pixel is 1 when the element, with its origin there, touches at least one foreground pixel. An erosion output pixel is 1 only when every element pixel lands on foreground, which means the whole element fits inside the set. For a symmetric element, which is the common case, the reflection implicit in the translation convention makes no difference.

**Worked example.** Take a plus-shaped element with origin at \\( c = (2, 2) \\) and offsets \\( B = \\{ (0,0), (\pm 1, 0), (0, \pm 1) \\} \\). Let A be the plus itself, \\( A = c + B \\), which has 5 pixels. Then:

- Dilation adds all sums of two offsets. The set \\( B \oplus B \\) holds the offsets with \\( \lvert r \rvert + \lvert s \rvert \le 2 \\), which is 13 pixels, so \\( A \oplus B \\) is a diamond of 13 pixels.
- Erosion keeps a point z only if \\( z + B \\) lies inside A. The center passes, but each of its neighbors fails, because one of their own neighbors lies outside the plus. So \\( A \ominus B = \\{ c \\} \\).
- Opening, \\( (A \ominus B) \oplus B = \\{ c \\} \oplus B = A \\), leaves the plus unchanged. Closing, \\( (A \oplus B) \ominus B \\), also returns A, because the only points that pass the erosion test are the center and its four neighbors.

A shape that the element fits exactly is left alone by opening and closing. The figure below applies the operators to a larger set with a notch in its top right corner, a hole in the middle and a one-pixel spur at the bottom.

![Dilation, erosion, opening, closing and boundary of a shape with a plus-shaped structuring element](figures/15-morphology-operations.png)

*Black pixels are foreground. Panel (a) is the set A, which has 44 pixels. The other panels apply the plus-shaped element B. The panel titles write erosion as a minus sign and dilation as a plus sign, the usual convention for these operators. Dilation grows the set to 69 pixels and fills the hole. Erosion shrinks it to 20 pixels and enlarges the hole. Opening, with 43 pixels, keeps the hole and cuts the spur back to one pixel. Closing, with 45 pixels, fills the hole. Panel (f) is the boundary, A minus its erosion, a band one pixel wide around the outline.*

Dilation and erosion are not inverses of each other. Their compositions are the compound operations below, and each changes the set in a way the other cannot undo.

## Opening and closing

**Opening.** Opening is erosion followed by dilation, \\( A \circ B = (A \ominus B) \oplus B \\). Equivalently, it is the union of all translates of B that fit entirely inside A. Features narrower than the element cannot contain it, so they disappear, while the parts the element can reach are restored by the dilation. Opening removes spurs, thin necks and isolated specks, and with a disc it rounds convex corners. It is idempotent: a second application changes nothing.

**Closing.** Closing is dilation followed by erosion, \\( A \bullet B = (A \oplus B) \ominus B \\). Equivalently, it is the complement of the union of all translates of B that do not overlap A. It fills gaps, notches and holes that the element cannot reach from outside, and with a disc it rounds concave corners. It is also idempotent.

Opening removes small foreground features, and closing removes small background features. Opening followed by closing cleans a noisy mask: specks and ragged edges go, gaps in real ridges are bridged, and the overall size is largely preserved. A threshold of a shadowed object often includes some of the shadow, and a closing gives a reasonable outline without removing that error.

## Boundaries and thinning

The boundary of a set is the difference between the set and its erosion, \\( \beta(A) = A - (A \ominus B) \\). With a 3 by 3 square element, the erosion removes exactly the outer ring of pixels, so the boundary is one pixel thick.

Thinning removes boundary pixels in repeated passes, stopping whenever a removal would break connectivity, until a one-pixel-wide skeleton remains. It is built from the hit-or-miss transform, which matches a pattern of foreground and background pixels. Thickening is its dual and grows a shape outward.

## Morphology in practice

The power of these operators depends on the images being well behaved. A classic example is a gear with a missing tooth. Template matching locates the holes, hole filling and interior removal isolate the teeth, and a structuring element matched to a tooth tip marks the gap. The sequence works because the tooth size and the kind of defect are known in advance, as they are in industrial inspection.

Most of the time morphology cleans up a result so that later stages can work. It is the step that makes a binary mask reliable enough for counting, measuring or tracking.

## Summary

- Color is a perceptual quantity: three cone responses, each an integral of the spectrum against a sensitivity, determine it, and mixing adds responses linearly.
- CIE chromaticity removes brightness by normalizing. Lab distances approximate perceived differences, and hue differences need the wrap-around distance.
- RGB boxes fail because the shades of one hue form diagonal clusters. YUV separates luma from chroma, and 4:2:2 subsampling stores two-thirds of the samples of full color.
- K-means minimizes the sum of squared distances. The mean is the maximum-likelihood center under a Gaussian model, and the alternating procedure converges only to a local minimum.
- Mean shift climbs a density estimate, since \\( m(x) - x = h^2 \nabla \log \hat p(x) \\). It needs no K, and its basins define the segments, but it struggles in high dimensions.
- Textures are described by filter responses. Textons are clusters of those responses, and texton histograms over windows are clustered to give regions.
- The normalized cut divides each cut by the association of its pieces, which removes the bias of min-cut toward small pieces. Its relaxed solution solves \\( (D - W) y = \lambda D y \\).
- Otsu's method maximizes the between-class variance, which is equivalent to minimizing the within-class variance.
- Connected components labels blobs in two passes, resolving label equivalences in between.
- Dilation grows a set and erosion shrinks it. Opening removes features the element cannot contain, and closing fills gaps it cannot reach. Both are idempotent.

## See Also

- [Frequency Domain and Aliasing](03-frequency-domain-and-aliasing.md), for the sampling ideas behind chroma subsampling and resampling.
- [Tracking as Inference: Kalman and Particle Filters](11-tracking-kalman-and-particle-filters.md), for mean shift used in color tracking.
- [Depth Sensing and Biological Vision](16-depth-sensing-and-biological-vision.md), for the retina and cone system that underlies color.
