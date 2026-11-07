# Photometry and Shape from Shading

The brightness of an image pixel is not a property of the object alone. It depends on how the surface is oriented, what it is made of, and where the light comes from and how it arrives. Photometry is the study of that light: how it is emitted, reflected and received. Shape from shading turns the question around and asks what the shading in a single image reveals about the surface that produced it. This chapter builds the physical model first, then uses it to ask when shape, reflectance and lighting can be separated and when they cannot.

## What Shapes an Image

Computer graphics runs from a model to an image. Given the geometry, the materials and the lights, it renders a picture. Much of early computer vision was the inverse problem, going from the picture back to the light and the surface. That inverse problem needs physics, because a pixel records many effects at once: lighting, shadows, reflection, refraction, interreflection and scattering all change what reaches the sensor.

Some everyday cases make the point. A shadow on a road looks like darker asphalt, not like a different material painted on the road, yet the brain has to work to make that distinction. A white stripe laid on the asphalt is read as a marking on the surface, while a shadow is read as less light falling on the same surface. A window shows a reflection of the room behind the viewer, laid over the scene beyond the glass. The wavy lines on the floor of a swimming pool are on the water surface, not on the floor, because refraction at the moving surface bends the rays. When light bounces between nearby surfaces, the colour of one object shifts toward the colour of its neighbours. Haze adds a layer of light along the whole line of sight, so distant objects look paler and lower in contrast, and that extra brightness can serve as a depth cue.

The rest of the chapter starts with the quantities that describe light, then the reflection models that relate incoming light to outgoing light, and finally the inverse problems that these models make possible: recovering lightness, recovering shape, and separating the two.

## Radiometry

Radiometry measures light energy. Two quantities are needed throughout.

### Radiance

**Definition (radiance).** The radiance carried by a ray is the power per unit area perpendicular to the ray, per unit solid angle:
\\[
L = \frac{d^2 \Phi}{dA\_\perp \\, d\omega},\\]
where \\(\Phi\\) is power, \\(dA\_\perp\\) is the area measured perpendicular to the ray, and \\(d\omega\\) is the solid angle of the beam. Its unit is watts per square metre per steradian, W m\\(^{-2}\\) sr\\(^{-1}\\). A steradian is the solid angle of a cone that cuts a unit sphere in a region of unit area, so a whole sphere spans \\(4\pi\\) steradians.

Radiance is what a camera records. It is the light that leaves a surface along a ray and enters the lens, and in free space it stays constant along the ray. That is why a pixel's value can be tied to the radiance of the surface patch it looks at.

### Irradiance and the Cosine Law

**Definition (irradiance).** The irradiance at a surface is the power arriving per unit area of that surface, \\(E = d\Phi / dA\\), in W m\\(^{-2}\\).

Irradiance depends on the angle at which the light arrives. Take a surface patch of area \\(dA\\) whose normal makes an angle \\(\theta\\) with a narrow beam of radiance \\(L\\) that comes from a source patch of solid angle \\(d\omega\\). Seen from the surface, the beam's cross section is smaller than the patch by the factor \\(\cos\theta\\), so the power it delivers to the patch is
\\[
d\Phi = L \\, d\omega \\, \cos\theta \\, dA .\\]
Dividing by \\(dA\\) gives the cosine law of irradiance:
\\[
E = L \cos\theta \\, d\omega .\\]
A tilted card receives less light per unit area for the same reason: the same beam is spread over a larger area.

**Worked example.** Let \\(L = 100\\) W m\\(^{-2}\\) sr\\(^{-1}\\) and \\(d\omega = 0.01\\) sr. Facing the beam head-on (\\(\theta = 0\\)) gives \\(E = 100 \times 0.01 \times 1 = 1.0\\) W m\\(^{-2}\\). At \\(\theta = 60^\circ\\) the cosine is \\(0.5\\), so \\(E = 0.5\\) W m\\(^{-2}\\). At \\(\theta = 80^\circ\\) the cosine is about \\(0.17\\), so \\(E \approx 0.17\\) W m\\(^{-2}\\). The irradiance falls to zero as the surface turns edge-on to the beam.

## Reflectance: The BRDF

The radiance leaving a surface depends on the direction the light arrives from and the direction it leaves in. The bidirectional reflectance distribution function, or BRDF, is the ratio that captures this dependence.

**Definition (BRDF).** Let light arrive from the direction with tilt \\(\theta\_i\\) and azimuth \\(\phi\_i\\) measured from the surface normal, and let it leave toward \\(\theta\_r, \phi\_r\\). Then
\\[
f\_r(\theta\_i, \phi\_i; \theta\_r, \phi\_r) = \frac{dL\_r(\theta\_r, \phi\_r)}{dE\_i(\theta\_i, \phi\_i)} .\\]
The unit is inverse steradians. The BRDF says how much of the light arriving from one direction is sent out in another.

Three properties constrain every physical BRDF.

**Helmholtz reciprocity.** Exchanging the incoming and outgoing directions leaves the value unchanged, \\(f\_r(\theta\_i, \phi\_i; \theta\_r, \phi\_r) = f\_r(\theta\_r, \phi\_r; \theta\_i, \phi\_i)\\). A light path can be traversed in either direction, so ordinary surfaces cannot act as one-way devices.

**Isotropy.** Most materials look the same when rotated about their normal. For these, only the relative azimuth matters, and the BRDF depends on \\(\phi\_r - \phi\_i\\) and not on the absolute angles. Brushed metal and wood grain are anisotropic, and then the full four-angle function is needed.

**Energy.** A surface cannot reflect more power than it receives. The reflected flux per unit area is the integral of the outgoing radiance over the outgoing hemisphere, and it must not exceed the incident irradiance. For each incoming direction,
\\[
\int\_{\Omega\_r} f\_r(\theta\_i, \phi\_i; \theta\_r, \phi\_r) \cos\theta\_r \\, d\omega\_r \le 1 .\\]
A single value of \\(f\_r\\) may exceed 1 when the outgoing solid angle is small, so the constraint applies to the integral, not to \\(f\_r\\) pointwise.

### Diffuse and Specular Parts

Most opaque materials can be described, to a useful approximation, as the sum of two components.

- **Body (diffuse) reflection.** Light enters the material, scatters among pigment particles and grains, and leaves over a wide range of directions. It takes on the colour of the material. A clay pot is close to pure body reflection: it looks about equally bright from every direction.
- **Surface (specular) reflection.** Some light reflects at the interface without entering the material. It produces highlights concentrated near the mirror direction, and it usually keeps the colour of the light source. Metals and glossy varnishes show it strongly.

A perfectly matte surface is rare. Even matte spray paint has a faint sheen. The two-component model is accurate enough for most of computer vision, and separating the components from a single image is itself a useful task.

## Lambertian Reflection

Lambert's law describes the diffuse component. The BRDF is a constant, \\(f\_r = \rho\\), where \\(\rho\\) is the albedo, the reflectance of the surface.

The reason the brightness does not depend on the viewing direction comes from two facts that cancel each other.

First, the power leaving a unit area of a Lambertian surface in a direction \\(\theta\_r\\) from the normal is proportional to \\(\cos\theta\_r\\). Light leaves most strongly straight up from the surface and falls off toward grazing directions.

Second, a camera pixel subtends a fixed solid angle at the lens. The patch of surface it looks at has an area on the surface equal to the area perpendicular to the viewing ray divided by \\(\cos\theta\_r\\). A tilted view therefore sees a larger patch, and the area grows as \\(1/\cos\theta\_r\\).

Multiplying the two factors, the \\(\cos\theta\_r\\) from the emission cancels the \\(1/\cos\theta\_r\\) from the patch area. Figure 1 shows the two curves and their product.

![Lambertian foreshortening: emitted power falls with cosine, seen area grows with inverse cosine, and their product is constant](figures/09-lambert-foreshortening.png)

*How to read it: the two dashed curves are the power leaving a unit of surface (falling as cos theta) and the surface area a fixed pixel sees (growing as 1/cos theta). Their product, the solid black line, is flat at every viewing angle, which is why a Lambertian patch looks equally bright from every direction.*

For a distant point light whose irradiance on a face-on patch is \\(I\\), the irradiance on a tilted patch is \\(E = I\cos\theta\_i\\), where \\(\theta\_i\\) is the angle between the light and the normal. Writing the normal as \\(\mathbf{n}\\) and the unit vector toward the source as \\(\mathbf{l}\\), the radiance is
\\[
L = \rho \\, I \cos\theta\_i = \rho \\, I \\, (\mathbf{n} \cdot \mathbf{l}) .\\]
This is the Lambertian shading equation. It is the dot product between the normal and the light direction, scaled by the albedo and the source intensity.

**Worked example.** Take \\(I = 2\\) and \\(\rho = 0.5\\). For a patch whose normal is \\(30^\circ\\) from the light, \\(L = 0.5 \times 2 \times \cos 30^\circ = 0.866\\). For a patch at \\(60^\circ\\), \\(L = 0.5\\). For a patch facing away from the light, \\(\cos\theta\_i \le 0\\) and the value is zero, because the surface receives no light.

**Normalization.** For a constant BRDF, the energy constraint gives \\(\int \rho \cos\theta\_r \\, d\omega\_r = \pi\rho \le 1\\), so physically \\(\rho \le 1/\pi\\). Many texts write the diffuse BRDF as \\(\rho/\pi\\) so that \\(\rho\\) is the fraction of incident light that is reflected. This chapter keeps the constant form, as is common in the shape-from-shading literature. If the normalized form is used instead, every expression with \\(\rho\\) picks up a factor of \\(1/\pi\\), and the rest of the argument is unchanged.

### Mirror and Glossy Reflection

A perfect mirror reflects all of the incoming light in one direction. If the light arrives along \\(\mathbf{l}\\) and the normal is \\(\mathbf{n}\\), the mirror direction is
\\[
\mathbf{m} = 2(\mathbf{n} \cdot \mathbf{l})\\,\mathbf{n} - \mathbf{l} .\\]
Its BRDF is zero everywhere except at the mirror direction, where it is a product of two delta functions, one in the tilt and one in the azimuth. The azimuth offset is \\(\pi\\), so the outgoing ray lies in the plane spanned by the normal and the incoming ray. Up to a normalizing factor,
\\[
f\_r = \rho\_s \\, \delta(\theta\_r - \theta\_i) \\, \delta(\phi\_r - \phi\_i - \pi) .\\]
An equivalent statement uses the half-vector \\(\mathbf{h} = (\mathbf{l} + \mathbf{v})/\lVert \mathbf{l} + \mathbf{v} \rVert\\), where \\(\mathbf{v}\\) points toward the viewer. A mirror is seen as a reflection exactly when \\(\mathbf{h} = \mathbf{n}\\), that is, when \\(\mathbf{v} = \mathbf{m}\\).

Most shiny surfaces are not perfect mirrors. They are glossy: the light is spread into a lobe around the mirror direction. A convenient model replaces the delta function with a power of a cosine. Let \\(\alpha\\) be the angle between \\(\mathbf{m}\\) and \\(\mathbf{v}\\). The glossy term is
\\[
f\_s = \rho\_s \\, (\mathbf{m} \cdot \mathbf{v})^k = \rho\_s \\, (\cos\alpha)^k .\\]
At \\(\alpha = 0\\) the value is 1, because any power of 1 is 1. As \\(\alpha\\) grows, the cosine drops below 1, and a larger exponent makes it drop faster. So a large \\(k\\) gives a tight, mirror-like highlight and a small \\(k\\) gives a broad, blurred one. The half-maximum angle, where \\((\cos\alpha)^k = 1/2\\), is \\(\alpha\_{1/2} = \arccos(2^{-1/k})\\). Figure 2 plots the lobes.

![Four glossy lobes, each a cosine raised to the power k, with half-maximum angles of 45, 21, 9.5 and 4.3 degrees](figures/09-glossy-lobes.png)

*How to read it: each curve is the specular term as a function of the angle from the mirror direction. The half-maximum angle, quoted in the legend, measures the width of the highlight. Increasing the exponent from 2 to 250 narrows the highlight from 45 degrees to 4.3 degrees, and the limit of large k is the mirror delta.*

### The Phong Model

Combining the diffuse and glossy terms for a point light gives the Phong reflection model:
\\[
L = k\_d \\, I \\, \max(0, \mathbf{n} \cdot \mathbf{l}) + k\_s \\, I \\, \max(0, \mathbf{m} \cdot \mathbf{v})^k .\\]
The first term is the matte component, and the second is the glossy highlight with its falloff set by \\(k\\). The Blinn variant replaces \\(\mathbf{m} \cdot \mathbf{v}\\) with \\(\mathbf{n} \cdot \mathbf{h}\\), which is cheaper and behaves similarly for most geometries.

The model explains the common appearance of a glazed ceramic: a matte body with a glossy glaze on top. From a single image of such an object, the matte and specular components can be separated, and that separation is an inverse problem in its own right.

## Lightness and Retinex

Lightness is the perceived brightness of a surface, which is a different quantity from the amount of light reaching the eye. A black coal in sunlight sends more light to the eye than a white sheet of paper indoors, yet the coal looks black and the paper looks white. To understand why, we need a model that separates the paint from the light.

### The Image as a Product

Assume a Lambertian surface. Let \\(E(x, y)\\) be the illumination at each point, which includes the cosine factor, and let \\(R(x, y)\\) be the reflectance, the albedo. The brightness that the camera records is
\\[
L(x, y) = R(x, y) \\, E(x, y) .\\]
The product form has a simple reading. \\(E\\) is what a white sheet would look like under the same light, and \\(R\\) is the paint pattern on the surface.

The problem is that \\(L\\) alone does not determine \\(R\\). Many pairs of \\(R\\) and \\(E\\) give the same product. A dark patch in shadow and a light patch in sunlight can produce the same pixel value. To recover \\(R\\) we need assumptions about how \\(E\\) and \\(R\\) usually behave.

The human visual system makes such assumptions all the time, and it is good at it. Two checkerboard squares that differ strongly in apparent lightness can have exactly the same image intensity. If a cylinder casts a shadow over one of them, the brain discounts the shadow and judges the shadowed square to be lighter, even though its intensity is the same. A thin grey bar laid across both squares shows that they match. Simultaneous contrast is a related effect: an identical grey patch looks lighter on a dark surround and darker on a light one.

Those illusions are consistent with a simple observation. Reflectance changes sharply across object boundaries and surface markings, while illumination changes gradually across a scene, because lights are large and shadows are soft. The two factors therefore have different spatial frequencies, and separating them is a matter of identifying which changes are sharp and which are smooth.

### The Mondrian World

A computational model makes the two assumptions explicit. Its name comes from the painter Piet Mondrian, whose canvases are fields of flat colour separated by sharp lines.

1. **Illumination is slowly varying.** Even across a cast shadow, the change is gradual because the light source has finite size. Sharp changes in the image are attributed to reflectance.
2. **Reflectance is constant inside patches.** Within an object or a region of uniform paint, \\(R\\) does not change, and it changes sharply at boundaries.

Under these assumptions, the image is a sharp reflectance pattern multiplied by a smooth illumination. The task is to remove the smooth factor and keep the sharp one.

### Retinex in One Dimension

The retinex procedure, whose name combines retina and cortex, works in the logarithm, where the product becomes a sum:
\\[
\log L = \log R + \log E .\\]
Taking the derivative along a scan line gives
\\[
\frac{d}{dx}\log L = \frac{d}{dx}\log R + \frac{d}{dx}\log E .\\]
The second term is small, because \\(E\\) is smooth. The first term is zero inside a constant patch and has a spike at each reflectance edge. Thresholding the derivative by absolute value keeps the spikes and discards the small values. Integrating the thresholded derivative returns \\(\log R\\) up to an additive constant, and exponentiating gives \\(R\\) up to a multiplicative constant.

**Worked example.** Let the reflectance be \\(R = 0.8\\) for pixels \\(x < 50\\) and \\(R = 0.2\\) for \\(x \ge 50\\). Let the illumination fall linearly, \\(E(x) = 1 - 0.004x\\), so \\(E\\) runs from 1.0 at \\(x = 0\\) to 0.604 at \\(x = 99\\). The image is \\(L = RE\\).

Across the reflectance step, between \\(x = 49\\) and \\(x = 50\\), the change in \\(\log L\\) is
\\[
\log(0.2) - \log(0.8) + \log\frac{0.800}{0.804} \approx -1.386 - 0.005 = -1.391 .\\]
Away from the step, the change is only the illumination slope, \\(\frac{d}{dx}\log E = -0.004 / E(x)\\), which lies between \\(-0.0050\\) and \\(-0.0040\\) before the step and between \\(-0.0066\\) and \\(-0.0050\\) after it. A threshold of 0.5 keeps the single value \\(-1.391\\) and zeroes everything else. Integrating from \\(x = 0\\) gives \\(\log R\\) equal to 0 on the left and \\(-1.391\\) on the right, so the recovered reflectance is 1.0 on the left and \\(0.249\\) on the right, relative to the value at \\(x = 0\\). The true ratio is 0.25. The small error is the illumination's own change across the step, which the threshold cannot remove completely.

Figure 3 shows each stage of this calculation.

![One-dimensional retinex: image as product, derivative of log image, thresholded derivative, and recovered reflectance staircase](figures/09-retinex-1d.png)

*How to read it: panel (a) is the image, a sharp reflectance step multiplied by a slowly falling illumination. Panel (b) is the derivative of the log image, with one large spike at the step and small values elsewhere. Panel (c) keeps only the spike. Panel (d) integrates back to a staircase that matches the true reflectance up to a constant factor.*

Two points follow from the example. First, the threshold must sit between the size of the illumination's slope and the size of the reflectance step, and this works only when the two are well separated. Second, the integration fixes the reflectance only up to a constant. A derivative contains no absolute level, so the retinex output cannot tell whether an offset belongs to the reflectance or the illumination. Only relative lightness is recovered.

### Colour Retinex and Lightness Constancy

Colour retinex applies the procedure to each channel. Two dimensions are harder than one. Thresholding gradients in an image does not automatically give a set of gradients that integrates to a consistent picture, so the reconstruction is done by a least-squares fit to the thresholded gradients.

The result shows the purpose of the method. Consider a colour board under two lights: one square that is white but in shadow, and one square that is black but in direct sunlight. Both squares send the same amount of light to the eye, with a measured value of 119 in each case. A viewer nonetheless reports that one square is white and the other black, because the visual system calibrates to the surrounding illumination. Running retinex on the image gives two outputs, 126 and 175. The example does not say which square produces which value. The assignment used here is an assumption: the white square gives 175 and the black square gives 126, which is the only assignment in which retinex makes the white square look brighter than the black one, as the example requires.

Lightness constancy is the name for this stability of perceived lightness under changing illumination. Colour constancy is the analogous stability of perceived hue. Purple shirts look purple indoors and outdoors, and green trousers look green under a coloured light, even though the light reaching the eye has changed considerably.

Retinex also fails in a characteristic way. Consider two squares that have the same intensity but lie on opposite sides of a sharp shape boundary, so that one is in shadow. The shaded square looks darker, even though the picture contains no boundary between the two squares. A sharp change in shape produces a sharp change in illumination. Retinex treats any sharp change as a change of reflectance, so it cannot account for this case. Sharp shadows and sharp reflectance edges look the same to the algorithm.

Computational methods for colour constancy estimate the colour of the light first and then remove it. The gray-world method assumes that the average colour of a scene is grey, and attributes any departure from grey to the illuminant. The white-patch method assumes the brightest region is white. The full-gamut method assumes that the colours in a scene should span the available colour range. Camera automatic white balance uses these ideas, and the results are acceptable for photography, where a viewer's own brain corrects small errors. None of them is reliable enough to analyse scenes quantitatively, and lightness constancy remains an open problem.

## Shape from Shading

The previous sections treated the surface orientation as known and asked about reflectance. Now the surface is the unknown. Shape from shading asks for the height of the surface from the image intensity, given a model of the light and the reflection.

### Surface Notation

Let the surface be \\(z = z(x, y)\\), viewed from above along the \\(z\\) axis. Define the two partial derivatives
\\[
p = -\frac{\partial z}{\partial x}, \qquad q = -\frac{\partial z}{\partial y} .\\]
The sign convention is a choice. Many older texts define \\(p\\) and \\(q\\) without the minus sign, and the formulas change only by signs. The minus sign here makes the normal simple. The tangent vectors in the \\(x\\) and \\(y\\) directions are \\((1, 0, -p)\\) and \\((0, 1, -q)\\), and their cross product is \\((p, q, 1)\\). The unit normal is therefore
\\[
\mathbf{n} = \frac{(p, q, 1)}{\sqrt{1 + p^2 + q^2}} .\\]

### Gradient Space

Each unit normal is a point on the Gaussian sphere. For a surface visible from the camera, only the upper hemisphere is needed. Gradient space is a planar projection of that hemisphere. Follow the normal outward from the centre of the sphere until it meets the plane \\(z = 1\\). The meeting point is \\((p, q, 1)\\), so its coordinates are exactly \\((p, q)\\). Every surface orientation facing the camera therefore corresponds to one point in the \\((p, q)\\) plane. A flat surface facing the camera is the origin, \\((0, 0)\\), and a tilted plane is a single point further out.

### The Reflectance Map

For a Lambertian surface with unit albedo, the image brightness is the cosine between the normal and the light direction. Let the source direction be \\((p\_s, q\_s, 1)\\), normalized. The brightness depends on the orientation only through \\((p, q)\\):
\\[
R(p, q) = \frac{1 + p\\, p\_s + q\\, q\_s}{\sqrt{1 + p^2 + q^2}\\,\sqrt{1 + p\_s^2 + q\_s^2}} .\\]
This function is the reflectance map. It gives the image value expected at each orientation, up to the overall scale \\(\rho I\\). It reaches its maximum of 1 at \\((p\_s, q\_s)\\), where the normal points at the source. It is zero along the straight line \\(1 + p\\,p\_s + q\\,q\_s = 0\\), where the normal is perpendicular to the light.

The curves of constant \\(R\\) are the iso-brightness contours. They are conic sections, not circles, and their shape depends on the source direction. For a source at \\((p\_s, q\_s) = (1, 0)\\), which lies 45 degrees from the viewing direction, the contour \\(R = 1/\sqrt{2}\\) satisfies \\((1 + p)^2 = 1 + p^2 + q^2\\), that is, \\(q^2 = 2p\\). This is a parabola, and the flat surface at the origin lies on it, because the flat surface has \\(R = 1/\sqrt{2} \approx 0.707\\). The contour \\(R = 1/2\\) satisfies \\((p + 2)^2 - q^2 = 3\\), which is a hyperbola. Figure 4 draws a family of contours for this source.

![Iso-brightness contours of the Lambertian reflectance map in gradient space, nested around the source point, with a straight zero line at p equal to minus one](figures/09-gradient-space-contours.png)

*How to read it: the star marks the source direction, where brightness is maximal. Each curve joins all orientations that produce one brightness value, labelled by R in the legend. The flat surface at the origin has R = 0.707, just inside the R = 0.7 contour. The dashed line is the terminator, where the normal is perpendicular to the light and the surface is dark.*

### One Image Is Not Enough

Suppose a pixel has measured brightness 0.5. That value constrains the normal to lie on one iso-brightness contour, but not at one point on it. Every point on the contour is an equally good explanation of the pixel. The problem is ill-posed for a single image, and shape from shading needs extra constraints. There are two main routes.

The first route adds constraints to a single image. The boundary condition uses the silhouette of the object. At the occluding contour, the surface turns away from the viewer, so the normal is perpendicular to the viewing direction. Its direction in the image is the outward normal of the silhouette, which fixes part of the solution along the boundary. The integrability condition requires that \\(p\\) and \\(q\\) come from one height function, so their cross-derivatives must agree, \\(\partial p / \partial y = \partial q / \partial x\\). A smoothness term is then added, and a global solution minimizes the total error. These methods work on rendered images, where the albedo is constant and the light is known exactly. On real photographs they are brittle, because the albedo varies, the light direction is uncertain, and interreflection adds light that the model does not include.

The second route adds images. If the same surface is photographed from the same viewpoint under several known lights, each light gives a separate reflectance map, and the normal is pinned down by their combination. This is photometric stereo, and it is the method that works well in practice.

## Photometric Stereo

Photometric stereo keeps the camera fixed and changes the light. The surface height is still a function of \\((x, y)\\), but the albedo may now vary from point to point, because it is recovered along with the normal.

### Three Lights at One Pixel

Let \\(\mathbf{s}\_k\\) be the unit direction of light \\(k\\), with the source intensity absorbed into its length if it is known. Under the Lambertian model, the intensity at a pixel for light \\(k\\) is \\(I\_k = \rho \\, \mathbf{s}\_k \cdot \mathbf{n}\\). Define the scaled normal \\(\tilde{\mathbf{n}} = \rho \mathbf{n}\\), whose length is the albedo. Then each measurement is linear in \\(\tilde{\mathbf{n}}\\):
\\[
I\_k = \mathbf{s}\_k \cdot \tilde{\mathbf{n}} .\\]
Stacking the measurements for \\(M\\) lights gives the system
\\[
\mathbf{I} = S \tilde{\mathbf{n}},\\]
where \\(\mathbf{I} = (I\_1, \ldots, I\_M)^{\mathsf T}\\) and the rows of \\(S\\) are the known source directions \\(\mathbf{s}\_k^{\mathsf T}\\). With three lights that are not coplanar, \\(S\\) is invertible and
\\[
\tilde{\mathbf{n}} = S^{-1} \mathbf{I}, \qquad \rho = \lVert \tilde{\mathbf{n}} \rVert, \qquad \mathbf{n} = \frac{\tilde{\mathbf{n}}}{\rho} .\\]
Three images thus determine the albedo and the normal at every pixel, with no assumption that the albedo is constant.

**Worked example.** Let the three lights be \\(\mathbf{s}\_1 = (1, 0, 1)/\sqrt{2}\\), \\(\mathbf{s}\_2 = (0, 1, 1)/\sqrt{2}\\) and \\(\mathbf{s}\_3 = (0, 0, 1)\\). Let the true surface have albedo \\(\rho = 0.5\\) and normal \\(\mathbf{n} = (0.6, 0, 0.8)\\), so \\(\tilde{\mathbf{n}} = (0.3, 0, 0.4)\\). The three measurements are
\\[
I\_1 = \frac{0.3 + 0.4}{\sqrt{2}} = 0.4950, \qquad I\_2 = \frac{0 + 0.4}{\sqrt{2}} = 0.2828, \qquad I\_3 = 0.4000 .\\]
Inverting the system, the third equation gives \\(\tilde{n}\_z = 0.4\\). The first gives \\((\tilde{n}\_x + 0.4)/\sqrt{2} = 0.4950\\), so \\(\tilde{n}\_x = 0.3\\). The second gives \\((\tilde{n}\_y + 0.4)/\sqrt{2} = 0.2828\\), so \\(\tilde{n}\_y = 0\\). Then \\(\rho = \sqrt{0.3^2 + 0.4^2} = 0.5\\) and \\(\mathbf{n} = (0.6, 0, 0.8)\\), which recovers the original values exactly.

Geometrically, each light gives one iso-brightness curve in gradient space, as in Figure 4. Two curves generally cross at more than one point, so a second light leaves some ambiguity. A third curve passes through the same point as the first two only at the correct orientation. That common point gives the orientation, and the albedo then follows from the measured brightness at that point.

### More Than Three Lights

With \\(M > 3\\) lights the system is overdetermined. The least-squares solution uses the pseudo-inverse of \\(S\\):
\\[
\tilde{\mathbf{n}} = (S^{\mathsf T} S)^{-1} S^{\mathsf T} \mathbf{I} ,\\]
after which \\(\rho\\) and \\(\mathbf{n}\\) are computed as before. Extra lights reduce the effect of noise. They also make the method robust to pixels that violate the model. A pixel in a cast shadow, or on a specular highlight, produces a residual that is large compared with the others, and it can be detected and discarded.

### Limits and Applications

Photometric stereo depends on several assumptions that must be met in practice.

- The reflectance is Lambertian, possibly with a small specular term that is discarded.
- Shadows and interreflections are absent, or are removed by discarding the affected pixels. Interreflection makes the intensity depend on more than the local orientation, and the model cannot represent that.
- The lights are far from the object, so the light direction is constant across it, and the camera is effectively orthographic.
- The camera response is linear in the light it receives. Photometric calibration is therefore needed before the measurements are used.

Within these limits the method is effective. One practical application uses the shading of a page photographed on a scanner. A book placed face down on the glass bends away from it, and the bend appears as a smooth change of shading across the page. Recovering the shape of the page from the shading and then undoing the shading flattens the image, and the white paper and the text become clear. The same principle, with known light sources, is used to capture fine surface relief in laboratory and inspection settings.

### Human Shape Perception

The human visual system also reads shape from shading, and it has a clear prior. A sphere lit from above is seen as a bump. If the same picture is rotated by 180 degrees, so that the light appears to come from below, the sphere is seen as a dimple, pushed in. The visual system appears to assume that light comes from above, which is a reasonable assumption for outdoor scenes lit by the sun.

Make-up uses the same mechanism. Foundation and contouring change the shading on the cheekbones and the hollows of the face. The shading is read as a change of shape, so the cheekbones look higher and the face looks more or less rounded, even though the geometry has not changed.

## Summary

- Radiance is power per unit projected area per unit solid angle. Irradiance is power per unit surface area, and for a beam it obeys the cosine law \\(E = L\cos\theta\\, d\omega\\).
- The BRDF relates outgoing radiance to incoming irradiance. Reciprocity, isotropy and energy conservation constrain it.
- A Lambertian surface has a constant BRDF. Its brightness is independent of the viewing direction because the emitted cosine cancels the foreshortened patch area. Its shading is \\(L = \rho I (\mathbf{n} \cdot \mathbf{l})\\).
- The glossy term \\((\cos\alpha)^k\\) gives a highlight whose width shrinks as \\(k\\) grows. The Phong model adds it to the matte term.
- Image brightness is the product of reflectance and illumination. Retinex separates them by working in the log domain, thresholding the derivative and integrating back. It recovers reflectance only up to a constant, and it fails at sharp shape edges.
- Shape from shading uses the reflectance map in gradient space. A single image constrains the normal only to an iso-brightness contour, so extra constraints are needed.
- Photometric stereo solves a linear system per pixel. Three known lights give the albedo and the normal exactly, and more lights give a least-squares solution that is robust to shadows and highlights.

## See Also

- [Templates, Edges and the Hough Transform](02-templates-edges-and-hough-transform.md): the derivative filters and gradients used by retinex and by shape from shading.
- [Cameras, Perspective and Stereo Geometry](04-cameras-perspective-and-stereo.md): the projection and viewing geometry behind the normal and the viewing direction.
- [Color, Segmentation and Binary Morphology](15-color-segmentation-and-morphology.md): colour perception, colour spaces and white balance.
- [Depth Sensing and Biological Vision](16-depth-sensing-and-biological-vision.md): active depth sensors, and how the human visual system uses shading and lighting cues.
