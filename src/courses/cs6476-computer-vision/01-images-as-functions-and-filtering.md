# Images as Functions and Linear Filtering

Computer vision starts from a picture treated as data. This chapter makes that idea precise: an image is a function of position, and a digital image is a finite array of samples, each stored with a fixed number of bits. It then develops linear filtering, the operation that averages, blurs, sharpens and differentiates images. Almost every later method in this part of the book is built from these tools.

## What Computer Vision Asks of an Image

Image processing takes an image in and produces an image out. Computer vision takes an image in and produces a statement about it: which objects are present, where they are, and what is happening. A license-plate reader, a face detector in a camera and a pedestrian warning in a car all have this shape. Image processing remains a tool inside computer vision, because the interpretation usually needs a cleaned-up, smoothed or differentiated picture first.

Seeing is also a construction. A standard demonstration shows a checkerboard with a cylinder casting a shadow across part of it. Two squares, one inside the shadow and one outside, look very different: the shadowed square appears dark and the other appears light. Yet their measured intensities are identical, and a gray bar laid across both makes them match exactly. The visual system assumes that a cast shadow darkens a light square, and it reports accordingly. The measurements are the same; the difference comes from the assumptions the interpreter makes.

Computer vision methods make such assumptions explicit. Each method in this book can be read as a triangle of three parts: a computational model, usually written as mathematics; an algorithm that implements it; and real images, which violate the model in ways the algorithm must survive. The derivations serve the first part, the code notes serve the second, and the examples show where the third pushes back.

## The Image as a Function

**Definition (grayscale image).** A grayscale image is a function \\( I : \mathbb{R}^2 \to \mathbb{R} \\) that assigns an intensity \\( I(x,y) \\) to each location \\( (x,y) \\). A real image has a bounded domain, \\( a \le x \le b \\) and \\( c \le y \le d \\), and bounded values, \\( I\_{\min} \le I(x,y) \le I\_{\max} \\).

The range 0 to 255 comes from storing each intensity in 8 bits, with all eight bits set giving 255. Nothing else makes 255 special, and the same picture can be scaled to 0 to 1 by dividing by 255. Derivatives produce negative values, so the general view lets intensity take any real value.

**Definition (color image).** A color image is a function \\( f : \mathbb{R}^2 \to \mathbb{R}^3 \\). Each location holds a vector \\( (R, G, B) \\), which can be viewed as three grayscale images, or channels, stacked together. Any operation on a grayscale image can be applied to each channel separately.

Plotting intensity as height turns the image into a surface. Bright regions become peaks, and smoothing the surface flattens the peaks, which is exactly what blurring does to a picture. This analogy between smoothing a function and blurring an image is the starting point for the rest of the chapter.

![A synthetic grayscale image shown as pixels and as a height map](figures/01-image-as-function.png)

*Figure 1.1. Left: a 40 by 40 synthetic grayscale image, with a red box marking the pixel in row 13 and column 28. Right: the same array drawn as a height map, where the height is the intensity. Bright pixels are high and dark pixels are low. The sloping plane is the left-to-right brightness ramp; the tall columns are the bright disk and the checkered patch.*

### Sampling and Quantization

A computer stores a finite grid of numbers, so the continuous function is discretized twice.

1. **Sampling.** The plane is sampled on a regular grid. Each sample is a pixel, short for picture element, located in row \\( i \\) and column \\( j \\).
2. **Quantization.** Each sampled intensity is stored with \\( b \\) bits, which gives \\( 2^b \\) levels: 256 for 8-bit images and 65,536 for 16-bit images.

Mathematics and matrix software use different coordinates. The point \\( (x,y) \\) has \\( x \\) horizontal, while a matrix is indexed by (row, column) with rows counted downward. The pixel at \\( (x,y) \\) is therefore the entry in row \\( y \\) and column \\( x \\). MATLAB and Octave also count from 1, while the C family counts from 0. Mixing these conventions is a common source of bugs, so write the conversion down once and use it everywhere.

**Worked example (storage).** An RGB image with 320 rows and 500 columns has \\( 320 \times 500 = 160{,}000 \\) pixels and \\( 3 \times 160{,}000 = 480{,}000 \\) values. At one byte per value, it occupies 480,000 bytes before compression.

Pixel counts also depend on how coordinates are described. A continuous domain from \\( x = 10 \\) to \\( x = 330 \\) has width \\( 330 - 10 = 320 \\). If the pixel indices are the inclusive integers from 10 to 330, there are \\( 330 - 10 + 1 = 321 \\) columns. Both are correct for their own convention, and the difference of one matters when cropping.

**Warning (integer types).** Unsigned 8-bit arithmetic clips results to 0 through 255, and integer division rounds. Convert to floating point, for example with `double(img)`, before any computation that might leave the byte range, and convert back only for display or storage.

### Quantization as a Rounding Rule

Quantization is many-to-one, so it is irreversible. Consider a rule that quantizes real values to the integers 0 through 5: round each value down, set values below 0 to 0, and set values above 5 to 5. Applied to

\\[
M = \begin{bmatrix} 1.8 & -1.3 & 4.6 \\\\ 5.7 & 3.0 & 0.9 \end{bmatrix},\\]

rounding down gives \\( 1, -2, 4 \\) and \\( 5, 3, 0 \\). Clipping \\( -2 \\) to 0 gives

\\[
\begin{bmatrix} 1 & 0 & 4 \\\\ 5 & 3 & 0 \end{bmatrix}.\\]

(The matrix is a new example; the values from the source material are not available to reproduce.) Because the limits are integers, rounding down and clipping commute, so their order does not matter. The values 1.8, 1.2 and 1.0 all map to 1, and no later step can tell them apart.

## Arithmetic on Images

Two images of the same size can be added, subtracted and multiplied element by element: \\( C(i,j) = A(i,j) + B(i,j) \\) depends only on the two pixels at the same location. The trouble is saturation. Adding two bright 8-bit images clips the sum at 255, so bright detail is lost. Averaging, \\( C = \tfrac{1}{2}(A + B) \\), keeps values in range.

**Worked example (order of operations).** Let one pixel be 183 in image \\( A \\) and 152 in image \\( B \\), both 8-bit. The exact mean is \\( (183 + 152)/2 = 167.5 \\).

- Divide first. \\( 183/2 = 91.5 \\), which rounds to 92, and \\( 152/2 = 76 \\). The sum is \\( 92 + 76 = 168 \\).
- Add first. \\( 183 + 152 = 335 \\), which saturates to 255. Then \\( 255/2 = 127.5 \\), which rounds to 128.

Dividing first is within half a level of the truth. Adding first is about 40 levels too dark, because saturation destroys information that no later step can restore.

**Scalar multiplication** scales every pixel. Multiplying by 0.5 darkens the image; multiplying by 1.5 brightens it, but a pixel of 200 becomes \\( 300 \\), which clips to 255, so bright regions wash out.

**Alpha blending** combines two images with a weight \\( \alpha \\) between 0 and 1:

\\[
C = \alpha A + (1 - \alpha) B.\\]

The weights sum to one, so a region equally bright in both images keeps its brightness for every \\( \alpha \\). With \\( \alpha = 0.5 \\) the blend is the plain average.

**Image difference.** The difference \\( \lvert A - B \rvert \\) highlights where two images disagree, but unsigned subtraction clips negatives. With \\( A = 20 \\) and \\( B = 56 \\), the true difference is 36, yet \\( 20 - 56 = -36 \\) clips to 0, and taking an absolute value afterwards cannot recover it. Three remedies work. Convert both images to a signed or floating type before subtracting. Use the identity

\\[
\lvert A - B \rvert = \max(A - B,\\, 0) + \max(B - A,\\, 0),\\]

in which no information is lost, because at most one of the two clipped terms is nonzero. Or call a library function such as `imabsdiff`.

## Noise as an Added Function

A simple model of a noisy image is \\( I'(x,y) = I(x,y) + n(x,y) \\). Salt-and-pepper noise scatters isolated extreme pixels. Impulse noise is a sparse version of the same effect. **Gaussian noise** adds an independent value at each pixel, drawn from a normal distribution with mean zero and standard deviation \\( \sigma \\). It is the most common model in analysis, because many small independent errors add up to something close to it. The density is

\\[
p(n) = \frac{1}{\sqrt{2\pi}\\,\sigma}\\, e^{-n^2 / (2\sigma^2)}.\\]

A standard normal sample \\( z \\) has standard deviation 1, so \\( n = \sigma z \\) has standard deviation \\( \sigma \\). About 68 percent of samples lie within one standard deviation of zero, and about 95 percent within two.

**Worked example (scale).** Noise must be sized to the image range. A 0 to 1 image with \\( \sigma = 0.1 \\) receives noise that, after rescaling to 0 to 255, has standard deviation \\( 0.1 \times 255 = 25.5 \\). Noise with \\( \sigma = 1 \\) on the 0 to 255 scale is nearly invisible. Always state the range together with \\( \sigma \\).

Noise takes positive and negative values, so display it with a chosen minimum, such as \\( -20 \\), mapped to black, a maximum, such as \\( +20 \\), mapped to white, and zero mapped to mid gray. Rescaling to fill the display range is acceptable for display only. Applied before a computation, it changes the values that later operations see.

## Linear Operators

An operator \\( H \\) on images is **linear** when, for all images \\( f\_1, f\_2 \\) and constants \\( a \\):

**Definition (linearity).**

1. Additivity: \\( H(f\_1 + f\_2) = H(f\_1) + H(f\_2) \\).
2. Homogeneity: \\( H(a f) = a\\, H(f) \\).

Together they give \\( H(a f\_1 + b f\_2) = a H(f\_1) + b H(f\_2) \\).

A weighted sum over fixed positions is linear. If \\( G = \sum\_k w\_k f(p\_k) \\) with fixed weights and positions, then \\( \sum\_k w\_k (f+g)(p\_k) = \sum\_k w\_k f(p\_k) + \sum\_k w\_k g(p\_k) \\), and scaling \\( f \\) scales the sum. Nearly every filter in this chapter has this form.

Some common operations fail the test. The maximum is not linear: with \\( f\_1 = (1, 0) \\) and \\( f\_2 = (0, 1) \\), \\( \max(f\_1 + f\_2) = 1 \\) but \\( \max f\_1 + \max f\_2 = 2 \\). The square root is not linear: \\( \sqrt{4+9} \approx 3.61 \\), while \\( \sqrt{4} + \sqrt{9} = 5 \\). Division is linear only by a fixed constant, which is why perspective projection, where the divisor varies from point to point, is not linear.

## Impulses, Correlation and Convolution

The discrete **unit impulse** \\( \delta \\) is 1 at the origin and 0 elsewhere. Any image is a sum of shifted and scaled impulses, \\( F(i,j) = \sum\_k \sum\_l F(k,l)\\, \delta(i-k,\\, j-l) \\). Let \\( h = H(\delta) \\) be the **impulse response**. Most vision filters are also **shift invariant**, so the response to an impulse at \\( (k,l) \\) is \\( h(i-k,\\, j-l) \\). Linearity then gives

\\[
G(i,j) = \sum\_k \sum\_l F(k,l)\\, h(i-k,\\, j-l),\\]

which is the **convolution** \\( G = h \* F \\). The filter is completely described by its impulse response.

Most libraries instead slide the kernel without reversing it. This is **correlation**. With kernel \\( H(u,v) \\) and offsets from \\( -k \\) to \\( k \\),

\\[
G(i,j) = \sum\_{u=-k}^{k} \sum\_{v=-k}^{k} H(u,v)\\, F(i+u,\\, j+v).\\]

The window is \\( (2k+1) \times (2k+1) \\), so it has a center. Substituting \\( p = -u \\) and \\( q = -v \\) into a convolution with the reflected kernel \\( K(u,v) = H(-u,-v) \\) shows that correlation with \\( H \\) is convolution with \\( K \\). The two operations differ only by this reflection.

The reflection is visible with an impulse. Correlating a kernel with a unit impulse produces the kernel reflected in both directions, while convolution returns the kernel unchanged (Figure 1.2).

![Kernel, correlation output and convolution output with a unit impulse](figures/01-kernel-flip.png)

*Figure 1.2. Left: a \\( 3 \times 3 \\) kernel with labelled entries and its reference point shaded. Middle: the result of correlating it with a unit impulse, which is the kernel turned upside down and left to right. Right: the result of convolving with the same impulse, which returns the kernel unchanged. To read the middle panel, follow where each entry lands.*

For a symmetric kernel, \\( H(u,v) = H(-u,-v) \\), the reflection changes nothing, so correlation and convolution agree. The Gaussian and the box filter are symmetric. Antisymmetric derivative kernels are not: applied by convolution rather than correlation, a kernel that responds positively to a brightening from left to right gives the opposite sign. Track which operation is in use to get the sign of an edge right.

Convolution is commutative, \\( f \* g = g \* f \\), and associative, \\( (f \* g) \* h = f \* (g \* h) \\). Associativity is what makes separable filters, and the combined derivative kernels of the [next chapter](02-templates-edges-and-hough-transform.md), possible. It also lets differentiation move onto either factor: \\( \frac{d}{dx}(f \* g) = f \* \frac{dg}{dx} \\).

## Cost and Separable Filters

Filtering an \\( N \times N \\) image with an \\( M \times M \\) kernel costs \\( N^2 M^2 \\) multiplications. For \\( N = 512 \\) and \\( M = 31 \\), this is \\( 251{,}920{,}384 \\).

A kernel that is the convolution of a column \\( C \\) with a row \\( R \\) is **separable**. For example,

\\[
\begin{bmatrix} 1 \\\\ 2 \\\\ 1 \end{bmatrix} \* \begin{bmatrix} 1 & 2 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 2 & 1 \\\\ 2 & 4 & 2 \\\\ 1 & 2 & 1 \end{bmatrix}.\\]

By associativity, \\( G = C \* (R \* F) \\), which is one row pass followed by one column pass. Each pass costs about \\( W N^2 \\) multiplications for a width-\\( W \\) kernel, so the total is \\( 2 W N^2 \\) instead of \\( W^2 N^2 \\). The ratio is \\( W/2 \\): for \\( W = 31 \\) the separable form needs \\( 16{,}252{,}928 \\) multiplications, about 15.5 times fewer.

### Output Size and Boundaries

When the kernel reaches past the image edge, three output sizes are possible. The **full** output includes every position the kernel touches and is larger than the input. The **valid** output includes only positions where the whole kernel fits and is smaller. The **same** output matches the input size and centers the kernel on every pixel, including border pixels. Vision usually wants the same size, so that each output pixel can be compared with its input. For a \\( 55 \times 55 \\) image, a \\( 3 \times 3 \\) kernel gives \\( 57 \times 57 \\) in full mode and \\( 53 \times 53 \\) in valid mode.

Values outside the image must still be supplied. Four rules are standard.

- **Zero padding** treats the outside as black, so the border darkens.
- **Circular** wraps the image around, so content from the opposite side appears at the border. It is the natural assumption in the [frequency-domain analysis](03-frequency-domain-and-aliasing.md) but seldom right for photographs.
- **Replicate** repeats the edge values, which flattens the border.
- **Symmetric** mirrors the image about its edge, which preserves local statistics and hides the seam. It is usually the best choice.

![Four boundary rules applied to a short one-dimensional signal](figures/01-boundary-methods.png)

*Figure 1.3. Each row extends a six-sample signal (blue, indices 0 to 5) by two samples on each side (orange). Compare each orange sample with the nearest blue one: zero padding inserts zeros, replicate repeats the end value, symmetric mirrors including the end value, and circular copies samples from the opposite end.*

MATLAB's `imfilter` and the Octave image package accept these rules as constant, `'circular'`, `'replicate'` and `'symmetric'`.

## Averaging and the Box Filter

The simplest smoother replaces each value by the average of its neighbors. In one dimension a five-sample window has weights \\( \tfrac{1}{5}(1,1,1,1,1) \\), which are nonnegative and sum to one, so overall brightness is preserved. In two dimensions the box filter has weights \\( 1/9 \\) on a \\( 3 \times 3 \\) window.

**Worked example (box filter).** Take a \\( 5 \times 5 \\) image that is 0 except for a \\( 2 \times 2 \\) block of 90s at rows 2 and 3 and columns 2 and 3, counting from 0. Each output is the window sum divided by nine, and each window sum is 90 times the number of block pixels it covers.

- Centered at (1, 1): the window covers only (2, 2). The sum is 90, so the output is \\( 90/9 = 10 \\).
- Centered at (1, 2): the window covers (2, 2) and (2, 3). The sum is \\( 180 \\), so the output is \\( 180/9 = 20 \\).
- Centered at (2, 2): the window covers all four block pixels. The sum is \\( 360 \\), so the output is \\( 360/9 = 40 \\).

For rows 1 to 3 and columns 1 to 3 the output is

| | column 1 | column 2 | column 3 |
|---|---|---|---|
| row 1 | 10 | 20 | 20 |
| row 2 | 20 | 40 | 40 |
| row 3 | 20 | 40 | 40 |

The output rises from 10 at the block's corner to 40 over its interior and falls off outside it. Pixels near the image border are smaller than they would be in a larger picture, because zero padding supplies zeros outside.

The box filter has two defects. Its square footprint makes blocky, hard edges on sharp pictures, and its frequency response has side lobes that pass some high frequencies with reversed sign. The next sections replace it with smoother kernels.

## Weighted Averages and the Binomial Filter

Weighting the center more heavily tracks the original more closely. The weights \\( \tfrac{1}{16}(1,4,6,4,1) \\) give the center sample six-sixteenths of the total (Figure 1.4).

![Uniform and center-weighted moving averages of a noisy signal](figures/01-weighted-average.png)

*Figure 1.4. The gray curve with dots is a noisy signal with a step near sample 18. The orange curve is the uniform five-sample average, and the blue curve uses the weights \\( \tfrac{1}{16}(1,4,6,4,1) \\). Both smooth the noise, but the blue curve follows the step more sharply, because its central sample dominates.*

These weights are not arbitrary. They are the binomial coefficients, obtained by repeatedly convolving the two-tap filter \\( (1,1) \\):

\\[
(1,1) \* (1,1) = (1,2,1), \qquad (1,2,1) \* (1,1) = (1,3,3,1), \qquad (1,3,3,1) \* (1,1) = (1,4,6,4,1).\\]

Each copy of \\( (1,1) \\) sums to 2, so four copies sum to \\( 2^4 = 16 \\). As the number of copies grows, the kernel approaches a bell curve, which is the central limit theorem in one dimension. The Gaussian is its continuous limit.

Averaging is justified by three assumptions. The true value of a pixel resembles its neighbors. The noise is independent from pixel to pixel and has mean zero. And closer neighbors are more related, so they should count more. The second assumption can be quantified. For \\( N \\) independent noise values with variance \\( \sigma^2 \\) averaged with weights \\( 1/N \\),

\\[
\operatorname{Var}\left(\frac{1}{N}\sum\_{k=1}^{N} n\_k\right) = \frac{1}{N^2} \cdot N\sigma^2 = \frac{\sigma^2}{N}.\\]

The standard deviation therefore falls as \\( \sigma/\sqrt{N} \\). A \\( 3 \times 3 \\) box has \\( N = 9 \\), so noise with \\( \sigma = 10 \\) drops to about \\( 3.3 \\).

Averaging cannot undo noise by subtraction, because that would require knowing the noise, which the image does not reveal. The price of smoothing is blur, and no choice of weights avoids it.

## Gaussian Smoothing

A single bright point seen through a slightly defocused lens becomes a soft spot, brightest at its center and fading smoothly outward. That bump, not a square, is the natural blurring kernel, and the Gaussian describes it well.

**Definition (two-dimensional Gaussian kernel).** The circularly symmetric Gaussian with scale \\( \sigma \\) is

\\[
H(u,v) = \frac{1}{2\pi\sigma^2}\exp\left(-\frac{u^2+v^2}{2\sigma^2}\right).\\]

It depends only on the distance from the center, so it blurs equally in all directions. Its exponent splits as \\( e^{-(u^2+v^2)/(2\sigma^2)} = e^{-u^2/(2\sigma^2)} \cdot e^{-v^2/(2\sigma^2)} \\), so the two-dimensional kernel is separable, and the constant \\( 1/(2\pi\sigma^2) \\) is the square of the one-dimensional normalization. In practice the weights are normalized to sum to one, after which the constant is irrelevant. Only \\( \sigma \\) controls the blur.

**Worked example (kernel size).** Weights beyond about three standard deviations are negligible, so the radius is \\( k = \lceil 3\sigma \rceil \\). For \\( \sigma = 5 \\), \\( k = 15 \\) and the kernel is \\( 31 \times 31 \\). A \\( 10 \times 10 \\) kernel with the same \\( \sigma \\) would cut off the tails and behave like a different filter. Choose the size from \\( \sigma \\), not the reverse.

Two scales must be kept apart. The filter scale \\( \sigma \\) is measured in pixels, and a larger value blurs more. The noise scale is measured in gray levels, and a larger value means more noise. Consider three versions of a 0 to 1 scene with noise standard deviations 0.2, 0.1 and 0.05. Smoothing each with the same Gaussian leaves residual noise proportional to the original noise, so the least noisy input looks smoothest afterwards.

Gaussian smoothing removes most independent per-pixel noise, but it also softens every structure whose size is comparable to \\( \sigma \\). The choice of \\( \sigma \\) balances noise suppression against sharpness and depends on the size of the structures that matter.

**Code notes.** `fspecial('gaussian', 31, 5)` creates the \\( 31 \times 31 \\) kernel with \\( \sigma = 5 \\), normalized to sum to one, and `imfilter(img, h)` applies it. The kernel is symmetric, so correlation and convolution coincide.

## Median Filtering

Averaging is linear, so one bright speck raises the average of every window containing it. For salt-and-pepper noise a nonlinear filter does better. The **median filter** replaces each pixel by the median of its window, the middle value after sorting.

**Worked example (median).** Consider the \\( 3 \times 3 \\) window

\\[
\begin{bmatrix} 10 & 33 & 15 \\\\ 35 & 90 & 20 \\\\ 12 & 30 & 27 \end{bmatrix}.\\]

Sorted, the nine values are \\( 10, 12, 15, 20, 27, 30, 33, 35, 90 \\), and the fifth is 27. The outlier 90 is removed. The mean would be \\( 272/9 \approx 30.2 \\), which is pulled upward by the outlier and matches none of the typical values.

Three properties distinguish the median. It always returns a value already in the window, for odd windows. It is not linear: \\( f = (0,0,1) \\) and \\( g = (1,0,0) \\) each have median 0, but \\( f + g = (1,0,1) \\) has median 1. And it preserves edges, because a window straddling a step has a middle value equal to one of the two plateau values, so the step stays sharp while a mean would smear it into a ramp.

In MATLAB and Octave the function is `medfilt2`. It must not be replaced by `imfilter`, because the median is not a correlation.

## Sharpening and the Unsharp Mask

Sharpening amplifies the difference between a pixel and its local average. Let \\( B \\) be a blur kernel with weights summing to one, and consider \\( S = 2\delta - B \\). Its weights sum to \\( 2 - 1 = 1 \\), so flat regions keep their brightness. By linearity,

\\[
S \* F = 2F - B \* F = F + \bigl(F - B \* F\bigr).\\]

The term \\( F - B \* F \\) is positive where a pixel is brighter than its neighborhood and negative where it is darker. Adding it back emphasizes edges and texture. This is the **unsharp mask**. Its name comes from darkroom printing, where a blurred copy of a negative was exposed together with the original to subtract the blur.

**Scale of a filter.** If a filter's coefficients sum to \\( s \\), flat regions come out \\( s \\) times brighter. Correct this by dividing the coefficients by \\( s \\), or by multiplying the output by \\( 1/s \\). Correcting by \\( \sqrt{s} \\) is a common mistake: with \\( s = 2.5 \\), multiplying by \\( \sqrt{2.5} \approx 1.58 \\) leaves flat regions about 3.95 times too bright.

## Summary

- An image is a function of position with bounded domain and range. A digital image is a grid of samples, each quantized to a fixed number of bits, and the mathematical and matrix coordinate conventions must be converted explicitly.
- Integer arithmetic saturates. Convert to floating point before computing, and average before adding when values may overflow.
- Gaussian noise is meaningful only with its intensity range attached. Display signed values with zero at mid gray, and never normalize before computing.
- A shift-invariant linear filter is a convolution, determined by its impulse response. Correlation is convolution with a reflected kernel, which matters for antisymmetric derivative kernels.
- Separable kernels cut the cost from \\( W^2 N^2 \\) to \\( 2 W N^2 \\). The two-dimensional Gaussian is separable.
- Averaging reduces independent zero-mean noise by a factor of \\( \sqrt{N} \\) and blurs edges. The Gaussian is the smooth, isotropic form of averaging, with size chosen from \\( \sigma \\).
- The median filter is nonlinear. It removes impulsive noise and keeps edges sharp.
- The unsharp mask adds back the difference between an image and its blurred copy. Scale a filter by dividing by its coefficient sum.

## See Also

- [Templates, Edges and the Hough Transform](02-templates-edges-and-hough-transform.md) uses these filters as templates and derivative operators.
- [Frequency Domain and Aliasing](03-frequency-domain-and-aliasing.md) explains the behavior of the Gaussian and separable filters through Fourier analysis.
