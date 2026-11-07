# Frequency Domain and Aliasing

A filter can be described in two ways: by what it does to pixel values in space, or by what it does to sinusoidal patterns of each frequency. The second description, the Fourier view, turns convolution into multiplication, makes the effect of blurring and sharpening predictable, and explains a common mistake, shrinking an image by throwing away rows and columns. This chapter builds the Fourier transform from the idea of a basis, derives the convolution theorem, and then applies the same tools to sampling and aliasing and to the discrete cosine transform used in JPEG compression.

## Bases and Linear Systems

**Definition (basis).** A set \\( \\{ v\_1, \dots, v\_n \\} \\) of vectors in a vector space \\( V \\) is a *basis* when it is linearly independent and spans \\( V \\). Linear independence means that \\( \sum\_i a\_i v\_i = 0 \\) forces every coefficient \\( a\_i \\) to be zero. Spanning means that every vector of \\( V \\) can be written as some combination \\( \sum\_i a\_i v\_i \\).

The coefficients of a basis expansion are unique, and their values depend on whether the basis is orthogonal. Suppose \\( \langle v\_j, v\_k \rangle = 0 \\) whenever \\( j \ne k \\), and write \\( v = \sum\_i a\_i v\_i \\). Taking the inner product with \\( v\_j \\) kills every term except the one with \\( i = j \\), so

\\[
a\_j = \frac{\langle v, v\_j \rangle}{\langle v\_j, v\_j \rangle}.\\]

Each coefficient is therefore measured by one inner product, with no knowledge of the others. A non-orthogonal basis is still a valid basis, but its coefficients have to be solved for together, which is much less convenient.

The reason a basis helps with image processing is superposition. A linear operator \\( T \\) satisfies \\( T\left(\sum\_i a\_i v\_i\right) = \sum\_i a\_i T(v\_i) \\). If the response of \\( T \\) to each basis element is known, its response to any vector follows by scaling and summing. Most operations on images in this book are linear: convolution with a fixed kernel, blurring and differentiation. The question is which basis makes their responses simple.

An \\( N \times N \\) gray image is a vector with \\( N^2 \\) entries, so a \\( 100 \times 100 \\) image is a point in a 10,000-dimensional space. Two bases illustrate the choice. The pixel basis consists of \\( N^2 \\) images, each with a single bright pixel. These are independent and span the space, but each describes one location. The response of a convolution to a pixel basis image is just the kernel placed at that location, which says nothing new about the filter.

The Fourier basis consists of sinusoidal patterns. Its first element is the constant image. Basis images that vary along the horizontal axis become faster as the frequency index grows; those that vary vertically do the same vertically; and products of the two give oriented gratings. Each basis image records how fast the image changes and in which direction, so a filter's action on the whole image can be read off from its action on each pattern.

## Sinusoids and Their Sums

A sinusoid \\( a \sin(\omega t + \phi) \\) has three parameters: amplitude \\( a \\), angular frequency \\( \omega \\), and phase \\( \phi \\). The amplitude scales the signal, the frequency controls how quickly it oscillates, and the phase shifts it. Expanding the sine of a sum shows that a phase-shifted sinusoid is a combination of a sine and a cosine at the same frequency:

\\[
a \sin(\omega t + \phi) = A \cos \omega t + B \sin \omega t, \qquad A = a \sin \phi, \quad B = a \cos \phi.\\]

Each frequency therefore needs two numbers, a cosine coefficient and a sine coefficient. The amplitude is \\( a = \sqrt{A^2 + B^2} \\), and the phase is fixed by the ratio \\( A / B \\). This is why the transform below stores two numbers per frequency.

A simple example makes the role of frequency concrete. Let \\( g(t) = \sin(ft) + \tfrac{1}{3}\sin(3ft) \\). The signal has a component at frequency \\( f \\) with amplitude 1 and one at \\( 3f \\) with amplitude \\( \tfrac{1}{3} \\), so its spectrum has two peaks in the ratio three to one. Adding more odd multiples of \\( f \\), with amplitudes that fall in the same pattern, produces a square wave:

\\[
\operatorname{sgn}(\sin t) = \frac{4}{\pi} \sum\_{k = 1, 3, 5, \dots} \frac{\sin kt}{k}.\\]

The amplitudes fall off as \\( 1/k \\), and that decay is what makes the corner sharp. Each partial sum overshoots near every jump. The overshoot, known as the Gibbs phenomenon, does not shrink as terms are added; it only narrows. It is the same ringing that appears later when a sharp cut is made in the frequency domain.

![Partial sums of the square-wave series and the amplitude spectrum](figures/cv03-square-wave-partial-sums.png)

*Figure: Left, partial sums of the odd-harmonic series with 1, 2, 5 and 20 terms. Each added term steepens the step, and the overshoot near each jump persists while it narrows. Right, the amplitudes \\( 4/(\pi k) \\) of the odd multiples of the fundamental. They fall as \\( 1/k \\), so a sharp edge needs many frequencies, each with a modest amplitude.*

## The Continuous Fourier Transform

Each frequency needs a cosine and a sine coefficient, and it is convenient to hold both in one complex number. Euler's formula \\( e^{i\theta} = \cos\theta + i\sin\theta \\) connects the two. A complex number \\( F = R + iI \\) has real part \\( R \\), which multiplies the cosine, and imaginary part \\( I \\), which multiplies the sine. Its magnitude \\( \|F\| = \sqrt{R^2 + I^2} \\) is the amplitude of that frequency, and its phase \\( \arg F = \arctan(I/R) \\) has its quadrant set by the signs of \\( R \\) and \\( I \\).

The continuous transform is the limit of a projection onto sinusoids. To see why sinusoids of different frequencies are orthogonal, take one period \\( T \\) and two integer frequencies \\( m, n \ge 1 \\). The product of two sinusoids of different frequencies is a sum of cosines whose integral over a period vanishes, and the integral of \\( \sin^2 \\) over a period is \\( T/2 \\). Together,

\\[
\int\_0^T \sin\frac{2\pi m t}{T}\\, \sin\frac{2\pi n t}{T}\\, dt = \frac{T}{2}\\, \delta\_{mn}.\\]

The same argument shows that sines and cosines are orthogonal to each other. A function is projected onto the sine of frequency \\( n \\) by computing \\( (2/T) \int f(t) \sin(2\pi n t / T)\\, dt \\), and onto the cosine in the same way. Letting the period grow without bound replaces the sum over frequencies by an integral. Combining the cosine and sine projections into one complex exponential gives the transform

\\[
F(u) = \int\_{-\infty}^{\infty} f(x)\\, e^{-i 2\pi u x}\\, dx.\\]

Since \\( e^{-i2\pi ux} = \cos(2\pi ux) - i \sin(2\pi ux) \\), the real part of \\( F(u) \\) is the projection onto cosines, and the imaginary part, with a sign, is the projection onto sines. The signal is recovered by summing the basis functions with these coefficients:

\\[
f(x) = \int\_{-\infty}^{\infty} F(u)\\, e^{i 2\pi u x}\\, du.\\]

The forward and inverse formulas differ only in the sign of the exponent. The transform computes the coefficients, and the inverse adds the basis functions back up.

**Example (transform of a cosine).** Write \\( \cos(2\pi u\_0 x) = \tfrac{1}{2}\left(e^{i2\pi u\_0 x} + e^{-i2\pi u\_0 x}\right) \\). The impulse \\( \delta(u - u\_0) \\) has the sifting property \\( \int \delta(u - u\_0)\\, e^{i2\pi u x}\\, du = e^{i2\pi u\_0 x} \\). So the function with transform \\( F(u) = \tfrac{1}{2}\left[\delta(u - u\_0) + \delta(u + u\_0)\right] \\) reproduces the cosine through the inverse formula. The transform of a cosine is two impulses of weight one half, at \\( \pm u\_0 \\), with the same sign.

**Example (transform of a sine).** Write \\( \sin(2\pi u\_0 x) = \tfrac{1}{2i}\left(e^{i2\pi u\_0 x} - e^{-i2\pi u\_0 x}\right) \\). The same argument gives the transform \\( -\tfrac{i}{2}\\,\delta(u - u\_0) + \tfrac{i}{2}\\,\delta(u + u\_0) \\). The sine's transform is purely imaginary, with impulses of opposite sign.

For a real signal the transform has conjugate symmetry, \\( F(-u) = \overline{F(u)} \\), so the negative frequencies carry no new information. Spectra are usually displayed as the magnitude \\( \|F(u)\| \\), which discards phase. Phase carries the position of features, so a signal cannot be reconstructed from its magnitude alone.

The transform exists when the integral converges. A sufficient condition is absolute integrability, \\( \int \|f(x)\|\\, dx < \infty \\). Periodic signals such as sinusoids are handled by allowing impulses, as in the example above. A signal confined to a window of width \\( T \\) centered on zero needs its integral taken only over \\( [-T/2, T/2] \\). That finite case is the one computers can handle, and it leads to the discrete transform.

## The Discrete Fourier Transform

An image is a finite array of samples, so the transform used in practice is the discrete Fourier transform. For \\( N \\) samples \\( f(0), \dots, f(N-1) \\),

\\[
F(k) = \frac{1}{N} \sum\_{x=0}^{N-1} f(x)\\, e^{-i 2\pi k x / N}, \qquad f(x) = \sum\_{k=0}^{N-1} F(k)\\, e^{i 2\pi k x / N}.\\]

The discrete exponentials are orthogonal. For integers \\( m \\) and \\( n \\), the geometric series gives

\\[
\sum\_{x=0}^{N-1} e^{i 2\pi (m - n) x / N} = N\\, \delta\_{mn},\\]

because \\( r = e^{i2\pi(m-n)/N} \\) satisfies \\( r^N = 1 \\), so the sum \\( (1 - r^N)/(1 - r) \\) is zero unless \\( m - n \\) is a multiple of \\( N \\). The \\( N \\) vectors \\( e^{i2\pi kx/N} \\) form an orthogonal basis of \\( \mathbb{C}^N \\), and \\( F(k) \\) is the inner product of the signal with the \\( k \\)th basis vector, scaled by \\( 1/N \\).

The index \\( k \\) counts cycles across the whole signal. The highest frequency is \\( k = N/2 \\), where \\( e^{i2\pi (N/2) x / N} = e^{i\pi x} = (-1)^x \\). That pattern alternates sample by sample, a period of two pixels, which is the finest variation a grid can record. Two further facts follow from the formula. Index \\( k \\) and index \\( k + N \\) give identical basis vectors, so frequencies wrap around. And negative frequency \\( -k \\) is the same as index \\( N - k \\). For display, the origin is moved to the center of the array, so low frequencies lie near the middle and the highest ones at the edges.

In two dimensions the transform is

\\[
F(k, l) = \frac{1}{N^2} \sum\_{x=0}^{N-1} \sum\_{y=0}^{N-1} f(x, y)\\, e^{-i 2\pi (kx + ly)/N}.\\]

A pattern that varies only along \\( x \\), such as vertical stripes, has energy at \\( (k, 0) \\) and \\( (-k, 0) \\), which are dots on the horizontal axis of the spectrum. Horizontal stripes give dots on the vertical axis. A general grating has dots on the line through the origin perpendicular to its stripes, the direction in which intensity changes, and the farther a dot lies from the center, the finer the stripes.

The same rule explains the spectra of photographs. Natural images have most of their power at low frequencies, and the magnitude falls as frequency rises. A sharp edge spreads energy across all frequencies, and a long straight edge concentrates that energy along a line in the spectrum. In general, a discontinuity along a line in space produces energy along the perpendicular line in frequency.

### Periodic extension and the wrap-around artifact

The discrete transform treats the image as one period of an infinitely repeated pattern. The right edge is then adjacent to the left edge, and the bottom to the top. If those edges do not match, the repetition creates a step at each seam. A photograph of a building with strong vertical structure is a typical case. The seam between the left and right borders is a vertical discontinuity, and it puts a strong band of energy along the horizontal axis of the spectrum. That band is an artifact of the assumed periodicity, not something in the scene.

The standard remedy is to multiply the image by a window that tapers to zero at its borders, such as a two-dimensional Gaussian, before transforming. The product is close to zero at every seam, so there is no artificial step. Padding the image with zeros to a larger size has the same effect, because it separates the copies of the image so that the seams fall on zero values.

## The Convolution Theorem

The most useful property of the transform is that convolution becomes multiplication. Let \\( g = f \* h \\), so \\( g(x) = \int f(\tau)\\, h(x - \tau)\\, d\tau \\). Its transform is

\\[
G(u) = \int g(x)\\, e^{-i2\pi u x}\\, dx = \int\int f(\tau)\\, h(x - \tau)\\, e^{-i2\pi u x}\\, d\tau\\, dx.\\]

Substitute \\( x = \tau + s \\), so that \\( dx = ds \\) and \\( e^{-i2\pi u x} = e^{-i2\pi u \tau}\\, e^{-i2\pi u s} \\). The double integral separates into two single integrals:

\\[
G(u) = \int f(\tau)\\, e^{-i2\pi u \tau}\\, d\tau \cdot \int h(s)\\, e^{-i2\pi u s}\\, ds = F(u)\\, H(u).\\]

Convolution in space is multiplication in frequency. The same argument run in reverse shows that multiplication in space is convolution in frequency, which is the statement needed for sampling below.

The theorem has a practical consequence. Convolving an \\( N \times N \\) image with an \\( M \times M \\) kernel directly costs about \\( N^2 M^2 \\) multiply-adds. For \\( N = 512 \\) and \\( M = 64 \\), that is about \\( 1.1 \times 10^9 \\) operations. The frequency route transforms the image and the kernel, multiplies the spectra pointwise, and transforms back. Each two-dimensional fast Fourier transform costs on the order of \\( N^2 \log N \\) operations, so the same job takes a few tens of millions. The advantage grows with kernel size, which is why large filters are normally applied in the frequency domain.

The discrete version has a subtlety. Multiplying two DFTs gives a *circular* convolution, in which indices wrap modulo \\( N \\). Output pixels near one border then receive contributions from the opposite border. This is the same periodicity that produces the wrap-around artifact, and it is removed by zero-padding both signals to length \\( N + M - 1 \\) before transforming.

## Blurring, Gaussians and the Low-Pass Filter

To smooth a noisy signal, convolve it with a Gaussian kernel \\( g\_\sigma(x) = e^{-x^2 / (2\sigma^2)} \\). Its transform follows by completing the square in the exponent. The identity that does the work is

\\[
\frac{x^2}{2\sigma^2} + i 2\pi u x = \frac{(x + i 2\pi u \sigma^2)^2}{2\sigma^2} + 2\pi^2 \sigma^2 u^2.\\]

Since the exponent of the transform is minus the left side, it equals minus the right side. The first term is a Gaussian centered in the complex plane, and shifting the integration variable leaves its integral unchanged, which gives \\( \sqrt{2\pi}\\,\sigma \\). The result is

\\[
G\_\sigma(u) = \sqrt{2\pi}\\, \sigma\\, e^{-2\pi^2 \sigma^2 u^2}.\\]

The transform of a Gaussian is again a Gaussian, and its width is inversely proportional to the spatial width. A Gaussian with standard deviation \\( \sigma \\) in space has a spectrum with standard deviation \\( 1/(2\pi\sigma) \\) in frequency. The relation is inverse, and the constant \\( 2\pi \\) matters when frequencies are quoted in cycles. A wide blur therefore has a narrow spectrum and keeps only low frequencies, while a narrow kernel is nearly an impulse and keeps almost every frequency.

![Gaussian kernels in space and their transforms](figures/cv03-gaussian-width-tradeoff.png)

*Figure: Left, two Gaussian kernels in space. Right, their transforms, each normalized to peak at one. The narrow kernel (sigma = 0.5) has a broad transform that passes high frequencies; the wide kernel (sigma = 1.5) has a narrow transform that passes only low ones.*

Multiplying the spectrum by \\( G\_\sigma(u) \\) attenuates each frequency by a known factor. Take \\( \sigma = 2 \\) pixels. A pattern with 0.05 cycles per pixel, a period of 20 pixels, is attenuated by \\( e^{-2\pi^2 \cdot 4 \cdot 0.05^2} \approx 0.82 \\), so it keeps 82 percent of its amplitude. A pattern with 0.25 cycles per pixel, a period of 4 pixels, is attenuated by \\( e^{-2\pi^2 \cdot 4 \cdot 0.25^2} \approx 0.007 \\), so it is almost removed. The Gaussian is a *low-pass* filter because it passes the center of the spectrum and suppresses its edges, smoothly and without ringing.

### Derivatives and scaling

Two more properties are used throughout. The first concerns derivatives. Integration by parts gives

\\[
\int f'(x)\\, e^{-i2\pi u x}\\, dx = i 2\pi u\\, F(u),\\]

so differentiation multiplies the spectrum by \\( i2\pi u \\). Differentiation therefore amplifies high frequencies in proportion to \\( u \\). This is why a derivative taken of a noisy image is dominated by the noise, and why edge detectors smooth before they differentiate.

The second is the scaling property. Substituting \\( y = ax \\) in the transform of \\( f(ax) \\) gives

\\[
\int f(ax)\\, e^{-i2\pi u x}\\, dx = \frac{1}{\|a\|}\\, F\\!\left(\frac{u}{a}\right).\\]

A function compressed in space by a factor \\( a > 1 \\) oscillates faster, and its transform spreads out by the same factor. The Gaussian pair above is one instance: a fatter function in space has a skinnier transform.

### Box filters, sinc functions and ringing

The box function \\( b\_W(x) \\), equal to one for \\( \|x\| < W/2 \\) and zero elsewhere, has transform

\\[
\int\_{-W/2}^{W/2} e^{-i2\pi u x}\\, dx = \frac{\sin(\pi u W)}{\pi u} = W\\, \operatorname{sinc}(uW),\\]

where \\( \operatorname{sinc}(t) = \sin(\pi t)/(\pi t) \\) is the normalized sinc. Its value at \\( t = 0 \\) is 1, as the limit of \\( \sin(\pi t)/(\pi t) \\) shows. The sinc has a central lobe and side lobes that decay slowly.

The symmetry works in both directions. A box in space has a sinc spectrum, and a sinc in space corresponds to a box in frequency. The second case matters most. Multiplying the spectrum by a sharp frequency cut-off, such as a disc of radius \\( R \\) in two dimensions (a pillbox), is the same as convolving the image with the inverse transform of that disc. That inverse transform is a sinc-like kernel with side lobes, and the side lobes cause the ringing seen after a hard cut-off: a bright edge is followed by alternating bands of overshoot and undershoot. The Gaussian avoids this because its transform is also a Gaussian with no side lobes. A hard cut in the frequency domain should therefore be avoided in favor of smooth filters.

### High-pass filtering and sharpening

Subtracting the low-pass result from the original leaves the high frequencies:

\\[
f\_{\text{high}} = f - G\_\sigma \* f.\\]

In the frequency domain the multiplier is \\( 1 - G\_\sigma(u) \\). It is close to zero at low frequencies and close to one at high ones, so the output is dominated by edges and fine texture. This chapter calls the operation high-pass filtering, as defined above. The word "coring" is used in the literature for a different, nonlinear operation that suppresses small values, so it is not used here.

Sharpening adds a multiple of this high-pass result back to the image. Choosing the combination that gives twice the original minus a slightly blurred copy,

\\[
f\_{\text{sharp}} = 2f - G\_\sigma \* f,\\]

gives a gain of about one at low frequencies, where \\( G\_\sigma \approx 1 \\), and about two at high frequencies, where \\( G\_\sigma \approx 0 \\). The sharpened image keeps its large-scale appearance and has stronger fine detail. The same expression amplifies noise, the usual trade-off of any sharpening filter.

## Sampling and Aliasing

A camera or a microphone records values at discrete positions. Sampling a continuous signal is a multiplication by a comb of impulses. Let

\\[
\operatorname{comb}\_M(x) = \sum\_{n = -\infty}^{\infty} \delta(x - nM)\\]

be an impulse train with spacing \\( M \\). The comb is periodic with period \\( M \\), so its Fourier series has coefficients \\( 1/M \\): \\( \frac{1}{M} \sum\_k e^{i2\pi k x / M} \\). Transforming each exponential gives another impulse train,

\\[
\mathcal{F}\\{\operatorname{comb}\_M\\}(u) = \frac{1}{M} \sum\_{k} \delta\\!\left(u - \frac{k}{M}\right).\\]

The spacing in frequency is \\( 1/M \\). Sparse sampling in space gives dense impulses in frequency, and the reverse also holds. In two dimensions the comb becomes a lattice of impulses, a bed of nails, whose transform is another lattice with inverse spacing.

Sampling the signal \\( f \\) gives \\( f\\,\operatorname{comb}\_M \\), whose spectrum is the convolution of \\( F \\) with the comb's transform:

\\[
F\_s(u) = \frac{1}{M} \sum\_{k} F\\!\left(u - \frac{k}{M}\right).\\]

The sampled spectrum is a set of replicas of \\( F \\), centered on multiples of \\( 1/M \\) and scaled by \\( 1/M \\).

Suppose \\( F(u) = 0 \\) for \\( \|u\| > W \\). The replicas do not overlap when \\( W < 1/(2M) \\). The original spectrum can then be recovered exactly by keeping only the central replica, which is an ideal low-pass filter passing \\( \|u\| < 1/(2M) \\) with gain \\( M \\). The inverse transform of that filter is \\( \operatorname{sinc}(x/M) \\), so the reconstruction is

\\[
f(x) = \sum\_{n} f(nM)\\, \operatorname{sinc}\\!\left(\frac{x - nM}{M}\right).\\]

Each sample contributes a sinc centered on its position. The condition \\( W < 1/(2M) \\) says that the sampling rate \\( 1/M \\) must exceed twice the highest frequency in the signal. That threshold is the Nyquist rate. Audio with content up to 20 kHz must be sampled above 40 kHz. Compact discs use 44.1 kHz, so they represent content up to 22.05 kHz, just above the limit of human hearing.

### How aliasing happens

When \\( W > 1/(2M) \\), the replicas overlap, and high-frequency content lands on top of low frequencies. The mechanism can be stated exactly. Consider a sinusoid of frequency \\( u\_0 \\) sampled at \\( x = nM \\), and a second sinusoid of frequency \\( u\_0 - k/M \\) for an integer \\( k \\). At the sample points,

\\[
e^{i2\pi (u\_0 - k/M) nM} = e^{i2\pi u\_0 nM}\\, e^{-i2\pi k n} = e^{i2\pi u\_0 nM}.\\]

The two signals are identical at every sample. No processing of the samples can tell them apart, so the high frequency has disguised itself as a low one, and this cannot be undone after sampling.

**Example (a cosine at 0.9 cycles per unit).** Sample \\( \cos(2\pi \cdot 0.9\\, x) \\) at integer positions, so \\( M = 1 \\). The highest representable frequency is \\( 1/(2M) = 0.5 \\) cycles per unit. At \\( x = n \\), \\( \cos(2\pi \cdot 0.9\\, n) = \cos(2\pi n - 2\pi \cdot 0.1\\, n) = \cos(2\pi \cdot 0.1\\, n) \\). The samples are exactly those of a cosine at 0.1 cycles per unit. At \\( n = 2 \\) both give \\( \cos(0.4\pi) \approx 0.31 \\), and at \\( n = 1 \\) both give \\( \cos(0.2\pi) \approx 0.81 \\). The frequency 0.9 aliases to \\( 1 - 0.9 = 0.1 \\).

The figure below shows the two cases.

![A low-frequency and an aliased cosine sampled at unit spacing](figures/cv03-aliased-cosine.png)

*Figure: Left, a cosine at 0.3 cycles per unit with dots at integer positions; the dots trace the curve faithfully because 0.3 is below the limit of 0.5. Right, a cosine at 0.9 cycles per unit with the same dots. The dashed curve through them is a cosine at 0.1 cycles per unit, which fits every sample exactly.*

The figure below shows the same replicas in the two regimes.

![Spectral replicas for two bandwidths, with and without overlap](figures/cv03-spectral-replicas.png)

*Figure: Solid curve, the spectrum after sampling with spacing \\( M = 1 \\); dashed curves, the individual replicas centered on the integers. Left, the band of width \\( W = 0.4 \\) stays inside the pass band \\( \|u\| < 0.5 \\) (dotted lines), so the central copy is the original spectrum. Right, with \\( W = 0.7 \\) the copies overlap (shaded), and the overlapping parts add together, so no filter can separate them.*

### Anti-aliasing

Two strategies avoid aliasing. The first is to sample more densely, which raises the threshold \\( 1/(2M) \\). This cannot be pushed indefinitely, because scenes always contain finer detail than a sensor can record, and fine detail far from the camera is the usual culprit in images. The second is to remove high frequencies before sampling, by convolving the signal with a low-pass kernel \\( h \\) so that its bandwidth falls below \\( 1/(2M) \\). A Gaussian is the usual choice. If its width equals the sample spacing, \\( \sigma = M \\), its attenuation at the sampling limit, relative to the zero-frequency value, is

\\[
\frac{G\_M\\!\left(\frac{1}{2M}\right)}{G\_M(0)} = e^{-2\pi^2 M^2 / (4M^2)} = e^{-\pi^2/2} \approx 0.007,\\]

so frequencies at the limit are reduced to under one percent of their original amplitude. The Gaussian is not an exact cut-off, so a little energy still lies above the limit, but it is too small to produce visible aliasing. The reconstruction side needs the same care: a low-pass filter after the samples removes any replica that sampling created.

## Aliasing in Images

The same ideas apply to two-dimensional images. A sensor is a grid of pixels, so an image is sampled on a lattice. The sampling limit in each direction is one half cycle per pixel, and any pattern finer than that aliases.

A radial sine wave, whose intensity varies as \\( \cos(a r^2) \\) with \\( r \\) the distance from the center, has a local frequency that grows with radius. Its phase is \\( \phi(r) = a r^2 \\), and the local frequency is the phase derivative divided by \\( 2\pi \\), namely \\( a r / \pi \\) cycles per pixel. With \\( a = 0.1 \\) the local frequency reaches one half cycle per pixel at \\( r = \pi/(2a) \approx 16 \\) pixels. Beyond that radius the rings are too close for the grid to record, and the outer region shows false, coarse rings. Any pattern whose frequency increases across the image behaves the same way.

Reducing an image by discarding rows and columns is sampling with no anti-aliasing filter. Keeping every second row and column gives \\( M = 2 \\) in each direction, so anything with a frequency above a quarter cycle per pixel aliases. Repeating the operation makes matters worse, because each step halves the sampling rate again. Enlarging an eighth-size result by pixel replication produces blocky, aliased patterns rather than a blurred copy of the original. The correct procedure is to blur first, with a Gaussian whose width matches the reduction factor, and then sample. Halving several times, with a blur at each step, is roughly equivalent to one reduction with a wider blur, because the variances of successive Gaussian blurs add.

This matters in practice. Searching a 1920 by 1080 frame for faces of about 100 pixels is expensive at full resolution. Reducing the image by a factor of eight in each direction, after a Gaussian blur, makes those faces about 12 pixels across, and the detector runs on a much smaller image. Picking pixels at random from the full frame creates the same aliasing as a bad reduction and breaks the detector.

### Temporal aliasing

Sampling in time follows the same rule. A wheel with \\( n \\) equally spaced spokes looks the same after a rotation of \\( 2\pi/n \\). If it turns by \\( \theta \\) between two frames, the camera records the rotation modulo \\( 2\pi/n \\), and the apparent motion is the representative of \\( \theta \\) of smallest magnitude. A four-spoke wheel that turns by slightly less than \\( 90^\circ \\) between frames appears to turn slightly backwards, because its apparent step is \\( \theta - 90^\circ \\), a small negative number. This is an aliased rotation, with the same algebra as the sampled cosine above.

## Contrast Sensitivity and JPEG Compression

Aliasing is a fact about the sampling grid, but whether a detail is visible depends on the observer. The contrast sensitivity chart measures how faint a sinusoidal grating can be before it disappears, as a function of spatial frequency. Sensitivity is highest at middle frequencies and falls at high ones. A grating that is too fine, or too faint, cannot be seen, and information that cannot be seen can be discarded without a visible loss. That is the principle behind lossy image compression.

JPEG applies the principle to blocks of \\( 8 \times 8 \\) pixels. Each block is transformed with the two-dimensional discrete cosine transform,

\\[
B(u, v) = \tfrac{1}{4}\\, C(u)\\, C(v) \sum\_{x=0}^{7} \sum\_{y=0}^{7} f(x, y) \cos\frac{(2x+1) u \pi}{16} \cos\frac{(2y+1) v \pi}{16},\\]

where \\( C(0) = 1/\sqrt{2} \\) and \\( C(k) = 1 \\) for \\( k > 0 \\). The 64 basis images are products of one-dimensional cosines of frequencies 0 to 7. The coefficient \\( B(0, 0) \\) is the DC term. In this normalization it equals 8 times the block mean, because the 64 pixels each contribute one eighth of their value.

The cosine transform is used instead of the DFT for a reason that comes from periodicity. The DCT is equivalent to a DFT of the block reflected at its edges, so the extended signal is continuous at the seams. A DFT of the block itself would treat the right edge as adjacent to the left, which creates the wrap-around step discussed earlier, and that step spreads energy across many coefficients. Without it, a smooth block has its energy concentrated in the few low-frequency coefficients near the top left of the \\( 8 \times 8 \\) array.

Compression comes from quantization. Each coefficient is divided by a step size \\( Q(u, v) \\) and rounded, and the decoder multiplies back:

\\[
\hat{B}(u, v) = Q(u, v) \cdot \operatorname{round}\\!\left(\frac{B(u, v)}{Q(u, v)}\right).\\]

Steps are small at low frequencies, where the eye is sensitive and errors show, and large at high frequencies, where most coefficients round to zero and cost almost no bits. In an illustrative calculation, the low-frequency coefficients were rounded to a step of 3 and the high-frequency ones to a step of 31.

**Worked example (quantizing the DC term).** Let a block have mean 103, so \\( B(0,0) = 8 \times 103 = 824 \\). With step \\( Q(0,0) = 16 \\), the quantized value is \\( \operatorname{round}(824 / 16) = \operatorname{round}(51.5) = 52 \\). The decoder reconstructs \\( 52 \times 16 = 832 \\), which corresponds to a block mean of \\( 832 / 8 = 104 \\). The error is one gray level, and the stored value is a small integer instead of 824.

**Worked example (a high-frequency coefficient).** Suppose a high-frequency coefficient equals 40 and its step is 31. Then \\( \operatorname{round}(40/31) = 1 \\), and the decoder returns 31. The error of 9 is large in coefficient units, but errors of this size in a high-frequency term are hard to see, and the coefficient now costs a small symbol instead of a precise number.

In one illustrative comparison the raw block data took 89,000 bytes, and the DCT with quantization took 12,000 bytes, a ratio of about 7.4 to 1. The saving comes from coarse quantization of the coefficients the eye cannot resolve, and from the fact that most remaining nonzero coefficients sit in the top left corner of the block.

## Summary

- A basis is a set of independent patterns that span a space. An orthogonal basis gives each coefficient by a single inner product, and a linear system is fully described by its response to a basis.
- The Fourier transform expresses a signal as a sum of complex exponentials. Its magnitude gives amplitude and its phase gives position. The discrete transform uses \\( N \\) frequencies, from zero to \\( N/2 \\) cycles, and the highest is the alternating pattern with a period of two pixels.
- Convolution in space is multiplication in frequency. Direct convolution with an \\( M \times M \\) kernel costs \\( N^2 M^2 \\) operations, while the frequency route costs roughly \\( N^2 \log N \\) for each transform.
- The DFT assumes periodic extension, so edges create wrap-around energy and circular convolution. Tapering with a window or padding with zeros removes the artifact.
- The Gaussian's transform is a Gaussian with spectral width \\( 1/(2\pi\sigma) \\). Smooth low-pass filters avoid the ringing of hard cut-offs, which convolve the image with a sinc.
- Sampling multiplies the signal by a comb, which replicates its spectrum at spacing \\( 1/M \\). The original is recovered by an ideal low-pass filter when the bandwidth is below \\( 1/(2M) \\), and the sinc formula gives the interpolated signal.
- Frequencies above the Nyquist limit fold back as aliases that cannot be separated from true low frequencies after sampling. Remove them with a blur before sampling, and blur before reducing an image.
- The DCT used in JPEG concentrates the energy of smooth \\( 8 \times 8 \\) blocks in a few low-frequency coefficients. Coarse quantization of the high-frequency coefficients saves most of the bits at a cost the eye rarely notices.

## See Also

- [Images as Functions and Linear Filtering](01-images-as-functions-and-filtering.md) introduces convolution, the Gaussian and separable filters that this chapter analyzes in the frequency domain.
- [Templates, Edges and the Hough Transform](02-templates-edges-and-hough-transform.md) uses derivative filters, whose frequency response is derived here.
- [Motion, Optical Flow and Feature Tracking](10-motion-optical-flow-and-feature-tracking.md) builds Laplacian pyramids that rely on the anti-aliasing argument from this chapter.
- [Color, Segmentation and Binary Morphology](15-color-segmentation-and-morphology.md) uses sampled color representations, including chroma subsampling, whose aliasing follows the same rules.
