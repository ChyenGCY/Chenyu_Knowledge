# Cameras, Perspective and Stereo Geometry

A camera maps a three-dimensional scene onto a two-dimensional sensor, and each pixel records the light that arrived along one ray. Many image questions therefore reduce to the geometry of rays: where a scene point lands, how focus and field of view depend on the lens, and how two cameras constrain each other. This chapter derives the projection in stages. It starts with the pinhole and the thin lens, develops perspective projection in homogeneous coordinates and the vanishing points it creates, and then treats two views: depth from disparity for a parallel rig, epipolar geometry for any pair of cameras, and the correspondence problem from window matching to global energy minimization.

## Image Formation: Pinholes and Lenses

An imaging system projects light from points in space onto a medium that records the pattern, such as film or a sensor. Projection is the cause of the central difficulty. Every point along a ray through the camera center lands at the same image point, so depth is lost. A single image cannot distinguish a small object close to the camera from a large one farther away. Recovering the lost dimension requires knowledge about the scene or additional views, and the second half of this chapter takes up the second option.

The earliest surviving photograph, made in 1826, was exposed for roughly eight hours in sunlight on a pewter plate coated with bitumen. The long exposure is the reason for its name, heliograph, from the Greek for sun. Exposing film directly to a scene produces a mess, because every point on the film receives light from every point in the scene. A barrier with a small hole, the aperture, fixes this. Each point on the film then sees light from one direction only, and the image is inverted.

### The pinhole and its limits

A pinhole of diameter \\( a \\) does not produce a perfect point image. Light from one scene point spreads over a spot about \\( a \\) across on the sensor, so the geometric blur grows with the hole. Diffraction works the other way. Light passing through a small opening spreads through an angle of order \\( \lambda / a \\), where \\( \lambda \\) is the wavelength. On a sensor at distance \\( f \\) from the hole, this gives a spot of diameter about \\( 2.44\\, \lambda f / a \\), the same formula that describes the Airy disk of a lens with f-number \\( f/a \\). The total blur is roughly

\\[
b(a) \approx a + \frac{2.44\\, \lambda f}{a}.\\]

Setting the derivative to zero gives the best aperture, \\( a = \sqrt{2.44\\, \lambda f} \\). For \\( f = 50 \\) mm and green light with \\( \lambda = 550 \\) nm, the optimum is about \\( \sqrt{2.44 \times 550 \times 10^{-9} \times 0.05} \approx 0.26 \\) mm. Smaller holes admit too little light and blur by diffraction, and larger holes blur geometrically. Lenses avoid this trade-off: they collect light through a wide aperture and still bring each object point to a single image point.

### The thin lens

A thin lens is modeled as a single plane with focal length \\( f \\). Take an object point at height \\( y \\) and distance \\( z \\) in front of the lens, imaged at height \\( y' \\) (negative, since the image is inverted) and distance \\( z' \\) behind it. Two rays give two expressions for the magnification. The ray through the center of the lens is undeviated, so \\( \|y'\|/y = z'/z \\). The ray from the object tip, parallel to the axis, is bent through the focal point on the far side, which lies at distance \\( f \\) from the lens. Similar triangles give \\( \|y'\|/y = (z' - f)/f \\). Equating the two expressions gives \\( z'/z = (z' - f)/f \\), that is \\( z'(z - f) = zf \\). Dividing by \\( zz'f \\) yields the thin lens equation,

\\[
\frac{1}{z} + \frac{1}{z'} = \frac{1}{f}.\\]

A point at distance \\( z \\) is in focus only when the sensor sits at the distance \\( z' \\) given by this equation. Moving the sensor, or the lens, changes which distance is in focus.

**Example (focusing at 1 m and 2 m).** Let \\( f = 50 \\) mm. For an object at \\( z = 1000 \\) mm, \\( 1/z' = 1/50 - 1/1000 = 0.019 \\), so \\( z' = 52.63 \\) mm. For \\( z = 2000 \\) mm, \\( 1/z' = 0.0195 \\), so \\( z' = 51.28 \\) mm. Moving focus from 1 m to infinity moves the sensor from 52.63 mm to 50 mm, a shift of 2.63 mm. The farther the object, the closer the sensor sits to the focal plane.

The figure below shows the in-focus ray construction and a point that is out of focus.

![Thin lens ray diagram with an in-focus point and a defocused point](figures/cv04-thin-lens-ray-diagram.png)

*Figure: The blue object is in focus: the central ray passes straight through the lens, the ray parallel to the axis bends through the far focal point F', and the two meet at the inverted image tip. The gray point lies at twice the in-focus distance. Its rays cross before the sensor, so on the sensor they form the green blur spot, whose width is set by the aperture.*

### Defocus and depth of field

A point out of focus spreads over a disc. The cone of rays from a point at distance \\( z\_s \\) converges at distance \\( z\_s' \\) behind the lens, and the aperture has diameter \\( A \\). At a sensor placed at \\( z' \\), the cone has cross-section given by similar triangles,

\\[
c = A\\, \frac{\|z' - z\_s'\|}{z\_s'}.\\]

The blur diameter \\( c \\) is proportional to the aperture and to the mis-focus. With f-number \\( N = f/A \\), the blur is \\( c = (f/N)\\, \|z' - z\_s'\|/z\_s' \\). The depth of field is the range of \\( z\_s \\) for which \\( c \\) stays below an acceptable limit, typically a fraction of a pixel in the displayed image. Because \\( c \\) is proportional to \\( A \\), doubling the f-number halves the blur for a given mis-focus and roughly doubles the depth of field. This is why a wide aperture separates a sharp subject from a blurred background, and a small aperture keeps a whole landscape sharp.

**Example (defocus blur).** Take \\( f = 50 \\) mm and \\( N = 2 \\), so \\( A = 25 \\) mm. Focus on an object at 2 m, so the sensor is at \\( z' = 51.28 \\) mm. An object at 1 m focuses at \\( z\_s' = 52.63 \\) mm, which is \\( 1.35 \\) mm beyond the sensor. Its blur is \\( c = 25 \times 1.35 / 52.63 \approx 0.64 \\) mm. Closing the aperture to \\( N = 8 \\) gives \\( A = 6.25 \\) mm and \\( c \approx 0.16 \\) mm, a quarter of the blur.

### Real lenses

Real lenses depart from the ideal in three main ways. Geometric distortion bends straight lines: pincushion distortion bows them inward toward the center, and barrel distortion bows them outward. Radial distortion can be corrected in software once it is measured. Chromatic aberration occurs because the refractive index depends on wavelength, so red and blue light from one point focus at slightly different places, producing colored fringes at high-contrast edges. Vignetting darkens the corners because some rays from off-axis points are blocked by the lens barrel or the aperture. Lens designers use several glass elements, sometimes aspherical, to reduce all three, and the remaining errors are corrected computationally.

### Field of view

The field of view depends on focal length and sensor size. For a sensor of width \\( d \\) at focal length \\( f \\), the half angle \\( \phi \\) satisfies

\\[
\tan \phi = \frac{d}{2f}, \qquad \phi = \arctan\\!\left(\frac{d}{2f}\right).\\]

A longer focal length gives a narrower field of view, and a larger sensor gives a wider one for the same lens. Zooming changes the focal length, while moving closer changes the distance. The two are not equivalent, because perspective depends on distance. A portrait taken from close up with a wide-angle lens exaggerates the nose and flattens the background in a way that a telephoto portrait from farther away does not, even when the face is the same size in both photographs.

**Example (field of view).** A 35 mm sensor behind a 50 mm lens has a half angle \\( \arctan(0.35) \approx 19.3^\circ \\), a full angle of about \\( 38.6^\circ \\). Halving the focal length to 25 mm gives \\( \arctan(0.7) \approx 35^\circ \\) as a half angle, a full angle of about \\( 70^\circ \\).

**Example (framing a painting).** A painting of width \\( w = 700 \\) mm is to fill a sensor of width \\( d = 35 \\) mm through a lens of focal length \\( f = 15 \\) mm. Two relations hold. The thin lens equation links \\( z \\) and \\( z' \\), and similar triangles through the lens center give \\( d / z' = w / z \\), so \\( z = (w/d)\\, z' \\). Substituting this into the thin lens equation gives \\( (d/w)/z' + 1/z' = 1/f \\), hence

\\[
z' = f\left(1 + \frac{d}{w}\right).\\]

With \\( f = 15 \\) mm, \\( z' = 15 \times 1.05 = 15.75 \\) mm, and \\( z = 20 \times 15.75 = 315 \\) mm. Check: \\( 1/315 + 1/15.75 = 1/15 \\). Using \\( f = 50 \\) mm instead gives \\( z' = 52.5 \\) mm and \\( z = 1.05 \\) m, so those values belong to a 50 mm lens.

## Perspective Projection

Place the camera center at the origin, with \\( x \\) to the right and \\( y \\) up. The image plane is placed in front of the center, at distance \\( f \\), rather than behind it as a real sensor sits. This keeps the image upright, so no rotation is needed before display. In a right-handed system with \\( x \\) to the right and \\( y \\) up, \\( z \\) points toward the viewer, so points in front of the camera have negative \\( z \\). To avoid carrying minus signs, write the depth as a positive number \\( Z \\) for points in front of the camera. Similar triangles then give

\\[
u = \frac{f X}{Z}, \qquad v = \frac{f Y}{Z},\\]

where \\( (u, v) \\) are image coordinates measured from the principal point at the center of the image. Division by \\( Z \\) is what makes distant objects smaller.

### Homogeneous coordinates

The map \\( (X, Y, Z) \mapsto (fX/Z, fY/Z) \\) is not linear, because the division involves the variable \\( Z \\). Homogeneous coordinates remove this problem by adding a coordinate. A 2D point \\( (x, y) \\) is written \\( (x, y, 1) \\), and a 3D point \\( (X, Y, Z) \\) as \\( (X, Y, Z, 1) \\). Any nonzero multiple of a homogeneous vector represents the same point, so \\( (\lambda x, \lambda y, \lambda) \\) is the point \\( (x, y) \\). Conversion back divides by the last entry.

With this representation the projection is a single matrix product. Let

\\[
P = \operatorname{diag}(f, f, 1)\\, [\\, I \mid 0 \\,],\\]

a \\( 3 \times 4 \\) matrix whose first three columns form \\( \operatorname{diag}(f, f, 1) \\) and whose last column is zero. Then \\( P (X, Y, Z, 1)^T = (fX, fY, Z)^T \\), and dividing by the last entry gives \\( (fX/Z, fY/Z) \\). The projection is linear in homogeneous coordinates, and linear maps are easy to invert and compose, which is the basis of projective geometry.

**Example (projecting a point).** Let \\( f = 50 \\) mm and \\( (X, Y, Z) = (2, 1, 10) \\) mm. Then \\( P(2, 1, 10, 1)^T = (100, 50, 10)^T \\). Dividing by 10 gives \\( (u, v) = (10, 5) \\) mm, which agrees with \\( fX/Z = 50 \times 2/10 \\) and \\( fY/Z = 50 \times 1 / 10 \\).

Two geometric properties follow directly. Each world point maps to one image point, through the single ray that joins it to the center. Each world line maps to an image line, because the plane through the center and the line meets the image plane in a line. Polygons therefore map to polygons.

### Parallel lines and vanishing points

Parallel lines in the world appear to converge in the image, as railway tracks do toward the horizon. To see why, let a 3D line start at \\( (X\_0, Y\_0, Z\_0) \\) and move along the direction \\( (a, b, c) \\), so that \\( X(t) = X\_0 + ta \\), \\( Y(t) = Y\_0 + tb \\), \\( Z(t) = Z\_0 + tc \\). Its image is

\\[
u(t) = \frac{f(X\_0 + ta)}{Z\_0 + tc}, \qquad v(t) = \frac{f(Y\_0 + tb)}{Z\_0 + tc}.\\]

Letting \\( t \to \infty \\), with \\( c \ne 0 \\), gives

\\[
\lim\_{t \to \infty} (u(t), v(t)) = \left(\frac{fa}{c}, \frac{fb}{c}\right).\\]

The starting point \\( (X\_0, Y\_0, Z\_0) \\) does not appear in the limit. Every line with direction \\( (a, b, c) \\) therefore passes toward the same image point, the vanishing point of that direction. If \\( c = 0 \\), the line stays at constant depth and remains parallel to the image plane, so its image has no vanishing point.

Lines that lie in one plane have vanishing points on one line, the horizon of that plane. The ground plane's horizon is the line where the image of infinity in the ground plane sits. Three sets of parallel edges on a box in the air give three vanishing points, the three-point perspective of an architectural photograph. Because a vanishing point depends on the direction of the lines and on the camera's orientation, a set of vanishing points in a photograph is hard to fake consistently, and composites often show vanishing points that disagree.

The figure below shows two families of ground-plane lines, each converging to its own vanishing point on the horizon.

![Two families of ground-plane lines converging to vanishing points on the horizon](figures/cv04-vanishing-point-horizon.png)

*Figure: Blue lines run along the viewing direction and meet at the origin of the image. Orange lines run in the diagonal direction \\( (1, 0, 1) \\) and meet at \\( u = 1 \\). Both vanishing points lie on the dashed horizon at \\( v = 0 \\). Each line approaches its vanishing point as its depth grows, so the lines appear to converge with distance.*

### Other projection models

When the depth varies little across an object, compared with its distance from the camera, the object can be treated as lying at one depth \\( Z\_0 \\). The projection then becomes \\( u = sX \\), \\( v = sY \\) with the scale \\( s = f / Z\_0 \\). This is the weak perspective model. Its scale differs from object to object, but within one object the projection is a uniform scaling. Taking the limit of a very distant camera gives orthographic projection, in which the depth is dropped completely. Orthographic projection is a good model for telephoto lenses that look at small objects from far away.

The perspective model also explains the dolly zoom. Keep a subject the same size by holding \\( f/Z\_s \\) constant, where \\( Z\_s \\) is the distance to the subject. A background at distance \\( Z\_b \\) then has image size proportional to \\( f/Z\_b \\), so its size relative to the subject is \\( Z\_s / Z\_b \\). Moving away while zooming in increases this ratio, so the background grows. Moving closer while zooming out decreases it, so the background shrinks. The effect is a change of perspective, not of image size.

## Stereo: Depth from Disparity

Two views of one scene constrain depth. The simplest arrangement is a rig in which both cameras have the same focal length \\( f \\), their optical axes are parallel, and their image planes are coplanar. The centers are separated by a baseline \\( B \\) along the \\( x \\) axis. Image coordinates are measured from each principal point, and both are taken in the same direction, so \\( x\_l \\) is the left coordinate and \\( x\_r \\) is the right coordinate of the same world point.

Let a point \\( P \\) lie at depth \\( Z \\) from the centers. Both image points lie on the common image plane, which is at distance \\( f \\) in front of the centers, so it is at distance \\( Z - f \\) from \\( P \\). The right principal point lies a distance \\( B \\) to the right of the left one, and \\( x\_r \\) is measured from it in the same direction, so the two image points are separated by \\( B - (x\_l - x\_r) \\). The triangle formed by \\( P \\) and the two image points is similar to the triangle formed by \\( P \\) and the two centers. Hence

\\[
\frac{B - (x\_l - x\_r)}{Z - f} = \frac{B}{Z}.\\]

Cross-multiplying gives \\( BZ - (x\_l - x\_r) Z = BZ - Bf \\), so \\( (x\_l - x\_r) Z = Bf \\). Writing \\( d = x\_l - x\_r \\) for the disparity,

\\[
Z = \frac{f B}{d}.\\]

Depth is inversely proportional to disparity. Points at infinity have zero disparity, and nearby points have large disparity. For every point in front of both cameras, \\( d = fB/Z \\) is positive. Because the disparity at each pixel gives the depth at that pixel, a disparity map is a depth map up to the scale \\( fB \\).

The figure below shows the rig in top-down view with the two similar triangles.

![Top-down view of a parallel stereo rig with similar triangles](figures/cv04-stereo-parallel-rig.png)

*Figure: The two centers sit on the baseline at the bottom. The shared image plane lies at depth \\( f \\) above them. The point \\( P \\) projects to \\( p\_l \\) and \\( p\_r \\) on that plane. The blue triangle (the centers and \\( P \\)) and the red triangle (\\( P \\) and its image points) have parallel sides, which gives the depth relation.*

**Example (depth from a disparity).** Let \\( f = 600 \\) pixels and \\( B = 0.10 \\) m. A point with disparity \\( d = 30 \\) pixels lies at \\( Z = 600 \times 0.10 / 30 = 2.0 \\) m. The error in depth from an error in disparity is

\\[
\left\|\frac{dZ}{dd}\right\| = \frac{fB}{d^2} = \frac{Z^2}{fB}.\\]

At \\( Z = 2 \\) m, \\( Z^2/(fB) = 4 / 60 \\) m per pixel, so a one-pixel error in disparity corresponds to about 6.7 cm of depth. Doubling the baseline halves this error, and doubling the distance quadruples it. Stereo is most accurate for nearby objects and for wide baselines.

Stereo is one of several depth cues. From a single image, perspective, shading, texture, defocus and motion also indicate depth, but each relies on an assumption about the scene, such as houses being of similar size. Stereo relies on the geometry of two viewpoints, which is why it gives metric depth directly.

## Epipolar Geometry

A parallel rig is a special case. In general the second camera has an arbitrary rotation and position. Work in normalized image coordinates, so that a point with image coordinates \\( p = (x, y) \\) corresponds to the 3D direction \\( \tilde p = (x, y, 1) \\) from the camera center. Let the right camera have world-to-camera rotation \\( R \\) and center \\( C \\) in left-camera coordinates. A point \\( X \\) in left coordinates is then \\( R(X - C) \\) in right coordinates.

Every point on the left ray through \\( p \\) has the form \\( X = \lambda \tilde p \\), with unknown depth \\( \lambda > 0 \\). Its image in the right camera is

\\[
\pi\big(R(\lambda \tilde p - C)\big), \qquad \pi(X) = (X\_1/X\_3,\\; X\_2/X\_3).\\]

At \\( \lambda = 0 \\) the image is \\( \pi(-RC) \\), which is the image of the left camera center. This point is the *epipole* \\( e' \\). As \\( \lambda \to \infty \\) the image tends to \\( \pi(R\tilde p) \\), the image of the ray's direction. Every point \\( R(\lambda \tilde p - C) \\) lies in the plane spanned by \\( R\tilde p \\) and \\( RC \\), and that plane meets the right image plane in a line. The image of the left ray is therefore the line through \\( e' \\) and \\( \pi(R\tilde p) \\). This is the *epipolar line* \\( \ell' \\) of \\( p \\). The match of \\( p \\) in the right image must lie on \\( \ell' \\), whatever its depth. The search for correspondences is reduced from two dimensions to one.

The epipolar constraint has a symmetric partner. Each epipolar line in one image passes through that image's epipole, and the baseline, the line joining the two centers, meets each image plane at its epipole. The epipolar plane through a point is the plane containing the baseline and the point. It cuts each image plane in the corresponding epipolar line.

### Parallel image planes

Take \\( R = I \\) and \\( C = (B, 0, 0) \\). The epipole is \\( \pi(-B, 0, 0) \\), which is at infinity in the \\( x \\) direction, because the third homogeneous coordinate is zero. Every epipolar line passes through this point at infinity, so every epipolar line is horizontal. The match of \\( p = (x, y) \\) lies in the same row, which is the constraint used by the stereo rig above.

Horizontal lines are not, by themselves, the signature of parallel image planes. The lines are horizontal here only because the baseline happens to be horizontal in the image. Rotating the pair about the optical axes tilts the lines but leaves them parallel to each other, and the parallel-plane configuration is the one in which the epipolar lines are parallel and the epipoles lie at infinity.

### Verged cameras

When the cameras are turned toward each other, the epipolar lines fan out from the epipole, and the epipole may lie outside the sensor. The figure below shows three epipolar lines for a pair of verged cameras.

![Epipolar lines of three points in a verged stereo pair](figures/cv04-epipolar-lines-verged.png)

*Figure: Left, three points in the left image, in normalized coordinates, with the image frame drawn as a box. Right, the epipolar lines of these points in the right image. Each line starts at the epipole (star), which lies outside the frame, and crosses the frame toward the direction of its ray. The open circle is the right-image projection of a 3D point at depth 4 on the first ray; it lies on that ray's epipolar line.*

The figure was computed with the right camera rotated 20 degrees toward the scene, which places the epipole at \\( (-2.74, 0) \\) in normalized coordinates. Every line passes through the star, and the line for each point is the set of projections of its ray at all depths.

## Correspondence

Given a point in the left image, its correspondence is the point in the right image that images the same scene point. The epipolar constraint restricts the search to a line, but it does not choose the match. Several cues help: the intensities around a point should look alike in both images, most points visible in one view are visible in the other, and nearby points usually have similar depth. This section covers three families of methods. Window matching compares small patches. Scanline dynamic programming optimizes one row at a time. Global energy minimization optimizes the whole image at once.

### Window matching

For a pixel \\( (x, y) \\) in the left image and a disparity \\( d \\), compare a window \\( W \\) of the left image with the window shifted by \\( d \\) in the right image, which is centered at \\( (x - d, y) \\) under the convention above. The sum of squared differences is

\\[
C\_{\text{SSD}}(x, y, d) = \sum\_{(i,j) \in W} \bigl( I\_L(x + i,\\, y + j) - I\_R(x + i - d,\\, y + j) \bigr)^2.\\]

The best disparity is the one that minimizes this cost over the allowed range. SSD is sensitive to overall brightness. If one camera is brighter, every squared difference is inflated, and the best match can move. Normalized cross-correlation removes this sensitivity. Subtract the mean of each window and divide by its standard deviation, then take the inner product of the two normalized windows. The score is unchanged if one image is replaced by \\( \alpha I + \beta \\) with \\( \alpha > 0 \\), so it compensates for gain and offset differences between cameras.

**Example (SSD along one scanline).** Let the left window centered at position 3 be \\( (10, 20, 30) \\) at positions 2, 3 and 4. Let the right scanline, at positions 0 to 4, be \\( (11, 19, 31, 10, 25) \\). For a disparity \\( d \\), the candidate window is centered at \\( 3 - d \\). For \\( d = 0 \\) the window is \\( (31, 10, 25) \\), giving \\( 21^2 + 10^2 + 5^2 = 566 \\). For \\( d = 1 \\) it is \\( (19, 31, 10) \\), giving \\( 9^2 + 11^2 + 20^2 = 602 \\). For \\( d = 2 \\) it is \\( (11, 19, 31) \\), giving \\( 1^2 + 1^2 + 1^2 = 3 \\). The minimum is at \\( d = 2 \\).

A short implementation of dense window matching along a rectified pair is:

```python
import numpy as np

def best_disparity(left, right, x, y, half=1, max_d=64):
    """Return the disparity minimizing the SSD of a window at (x, y)."""
    patch = left[y - half:y + half + 1, x - half:x + half + 1]
    best_d, best_cost = 0, np.inf
    for d in range(max_d + 1):
        xr = x - d
        if xr - half < 0:
            break
        cand = right[y - half:y + half + 1, xr - half:xr + half + 1]
        cost = np.sum((patch - cand) ** 2)
        if cost < best_cost:
            best_d, best_cost = d, cost
    return best_d
```

The method has three well-known failure modes, and they follow from the geometry of the window. The first is window size. A small window captures fine detail but is noisy, because a few pixels of noise can change the best match. A large window is robust, but at a depth boundary it contains pixels from both surfaces, so the boundary is blurred. The second is texture. A window on a uniform wall has nearly identical scores at many disparities, so the best match is arbitrary. Good windows contain a corner or a distinct vertical boundary, since such structure is unique along the scanline. A horizontal edge is not useful, because it looks the same at every position along a horizontal epipolar line. The third is brightness. Windows that are very bright or very dark carry little information, and specular highlights that move with the viewpoint break the assumption that the same point looks the same in both images.

### Occlusion, uniqueness and ordering

The matching is not one to one. Some points visible in one image are hidden in the other. In the example of a green bar in front of a red bar, the left row shows a part of the red bar that the right row does not, and the right row shows a part of the red bar that the left does not. These half-occluded pixels occur along occlusion edges, and a method must leave them unmatched rather than force a wrong match. The uniqueness constraint, that each pixel has at most one match, therefore holds only up to occlusion.

The ordering constraint says that if the points \\( a, b, c \\) appear in that order on one scanline, they appear in the same order on the other. This holds for a single solid surface. It fails in two situations: a transparent surface, where the order seen through the surface can be permuted, and a thin object in front of a more distant one, such as a finger held in front of another finger, where each eye sees the order of the two swapped. Stereo algorithms that enforce ordering strictly fail near these objects.

### Scanline dynamic programming

Window matching chooses each pixel's disparity independently. Dynamic programming makes the choices along one scanline consistent. Let the left and right scanlines be sequences indexed by \\( i \\) and \\( j \\). A matching is a monotone path through the grid of pairs \\( (i, j) \\) from the first to the last pixel. A diagonal step matches \\( i \\) with \\( j \\), at cost \\( c(i, j) \\), which is a match cost such as SSD. A horizontal or vertical step leaves one pixel unmatched, which corresponds to occlusion, at a fixed penalty \\( o \\). Let \\( A(i, j) \\) be the least accumulated cost of any path to \\( (i, j) \\). Then

\\[
A(i, j) = \min\bigl\\{\\, A(i-1, j-1) + c(i, j),\\; A(i-1, j) + o,\\; A(i, j-1) + o \\,\bigr\\}.\\]

The recurrence visits each grid cell once, so the cost is proportional to the number of cells, about \\( N^2 \\) for an \\( N \\)-pixel scanline, even though the number of possible paths grows exponentially. The occlusion penalty is chosen in several ways, some of them Bayesian. The result is a single best path, which is read back to give disparities along the row.

Scanline methods produce horizontal streaks, because each row is solved without knowledge of its neighbors. A disparity that is consistent along the row may not be consistent with the row above. Nothing in the recurrence links one scanline to the next.

### Global energy minimization

A spatially coherent disparity map is found by minimizing one energy over the whole image. Write the disparity field as \\( D(x, y) \\). The data term measures how well each pixel matches its partner in the other image,

\\[
E\_{\text{data}} = \sum\_{x, y} \bigl( I\_L(x, y) - I\_R(x - D(x, y),\\, y) \bigr)^2.\\]

The smoothness term penalizes differences between neighboring disparities,

\\[
E\_{\text{smooth}} = \sum\_{(p, q)\\ \text{neighbors}} \rho\bigl( D(p) - D(q) \bigr),\\]

where \\( \rho(t) = \min(t^2, \tau) \\) is a truncated quadratic. Small changes in disparity are cheap, and the cost of a change grows quadratically until it reaches the constant \\( \tau \\). Large jumps usually come from occlusion rather than from a genuine change of depth, so the penalty should stop growing. The total energy is \\( E = E\_{\text{data}} + \lambda E\_{\text{smooth}} \\), and the task is to find the disparity field \\( D \\) that minimizes it. The weight \\( \lambda \\) balances fidelity to the images against smoothness.

Note the sign convention: \\( D = d \\) is the disparity defined above, so the right-image coordinate is \\( x - D \\). Some references define disparity with the opposite sign, and the formula then changes accordingly.

Minimizing this energy exactly is hard, because the smoothness term couples every pixel to its neighbors. Graph cut algorithms find labelings with very low energy for this kind of energy. Applied to stereo, they produce disparity maps that agree closely with laser-measured ground truth on benchmark scenes. The remaining errors lie mainly near occlusions and along depth boundaries. Compared with window matching, the improvement is large, particularly on textureless regions, where the smoothness term carries the decision.

Several challenges remain. Textureless regions need the smoothness term to dominate. Occlusions are unobserved by definition. Specular highlights violate brightness constancy. Large baselines produce strong foreshortening, so the two images differ in more than a horizontal shift, and one camera may see only the side of an object. Errors in calibration corrupt the epipolar lines, so every candidate match is searched along the wrong line. Stereo is accurate on many scenes but is not a solved problem.

## Summary

- A pinhole trades geometric blur against diffraction, and the best aperture grows with the square root of the wavelength times the focal distance. A thin lens focuses rays from one object distance to one image distance, through \\( 1/z + 1/z' = 1/f \\).
- Defocus blur is proportional to the aperture and to the mis-focus, so a smaller aperture increases depth of field. Field of view depends on \\( \tan\phi = d/(2f) \\).
- Homogeneous coordinates turn perspective projection into a linear map followed by division. Parallel lines meet at a vanishing point determined by their direction, and the vanishing points of a plane lie on its horizon.
- For a parallel stereo rig, depth is \\( Z = fB/d \\), where \\( d \\) is the disparity. The error in depth grows with the square of the distance and falls with the baseline.
- For any two calibrated views, the epipolar line of a point is the line through the epipole and the image of the point's ray direction, so correspondence is a one-dimensional search.
- Window matching compares patches with SSD or normalized correlation. It fails on textureless regions, and its window size trades noise against blur at boundaries.
- Scanline dynamic programming finds the best path through the grid of scanline pairs, with occlusion penalties. Global energy minimization adds a truncated smoothness term over the whole image, which avoids the streaks of scanline methods.

## See Also

- [Images as Functions and Linear Filtering](01-images-as-functions-and-filtering.md) covers the image as a function, which the projection in this chapter maps from the world.
- [Camera Parameters and Calibration](05-camera-parameters-and-calibration.md) turns the projection matrix into intrinsic and extrinsic parameters and estimates them from images.
- [Homographies and Two-View Geometry](06-homographies-and-two-view-geometry.md) develops the essential and fundamental matrices, which give the epipolar lines derived here in matrix form.
- [Color, Segmentation and Binary Morphology](15-color-segmentation-and-morphology.md) covers region grouping, which uses the same correspondence and smoothness ideas.
- [Depth Sensing and Biological Vision](16-depth-sensing-and-biological-vision.md) compares stereo with other depth sensors and with depth cues in the visual system.
