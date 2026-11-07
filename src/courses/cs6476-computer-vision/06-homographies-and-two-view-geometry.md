# Homographies and Two-View Geometry

The earlier chapters treated one image at a time. When the same scene is photographed from two or more positions, the images are linked by geometry, and that geometry is what makes stereo, mosaics and structure from motion possible. The chapter starts with the planar transformations that relate two images of a flat surface, which are the homographies. It then introduces the projective geometry that makes these maps linear, and uses it to derive the essential matrix for calibrated cameras and the fundamental matrix for uncalibrated ones.

## Transformations Between Images

### Families of two-dimensional transformations

A point \\((x, y)\\) is written in homogeneous form as \\((x, y, 1)^T\\). Every planar transformation in this chapter is then a \\(3 \times 3\\) matrix applied to that vector, followed by division by the last entry. The families differ in how much of the matrix is free. From the most restricted to the most general:

\\[
\text{translation: } \begin{bmatrix} 1 & 0 & t\_x \\\\ 0 & 1 & t\_y \\\\ 0 & 0 & 1 \end{bmatrix}, \qquad \text{Euclidean: } \begin{bmatrix} R & t \\\\ 0^T & 1 \end{bmatrix}, \qquad \text{similarity: } \begin{bmatrix} sR & t \\\\ 0^T & 1 \end{bmatrix},\\]

\\[
\text{affine: } \begin{bmatrix} a & b & c \\\\ d & e & f \\\\ 0 & 0 & 1 \end{bmatrix}, \qquad \text{projective: } H = \begin{bmatrix} h\_{11} & h\_{12} & h\_{13} \\\\ h\_{21} & h\_{22} & h\_{23} \\\\ h\_{31} & h\_{32} & h\_{33} \end{bmatrix}.\\]

Here \\(R\\) is a \\(2 \times 2\\) rotation, \\(t\\) is a translation vector, and \\(s\\) is a scale. A translation has two degrees of freedom, a Euclidean map has three (one angle and two translations), and a similarity has four (one more for the scale). An affine map has six free entries. The general projective map has nine entries, but because scaling \\(H\\) does not change the image point, only eight are free. That is the number of degrees of freedom of a homography.

The transformations keep different properties of the picture, as Figure 1 shows.

![Five planar transformations applied to a unit square](figures/cv06-transform-hierarchy.png)

*Figure 1: A unit square (dashed) and its image (solid) under each family, from translation on the left to a general homography on the right. Each step to the right allows more change, so fewer properties of the square survive. The label under each panel lists what that family keeps.*

| Family | Free parameters | What it preserves |
|---|---|---|
| Translation | 2 | lengths, angles, parallelism |
| Euclidean | 3 | lengths, angles, areas |
| Similarity | 4 | angles, parallelism, ratios of lengths |
| Affine | 6 | parallelism, ratios of areas, lines |
| Projective | 8 | lines and whether points lie inside them |

The affine case preserves parallel lines. The projective case does not, and the reason is visible in the last panel of Figure 1: the top and bottom edges of the square are no longer parallel. A homography describes the image of a tilted plane. Its near edge is drawn longer than its far edge, and parallel lines in the plane converge toward a vanishing point.

### Counting point pairs

Each pair of corresponding points gives two equations, one for each coordinate, so the number of pairs needed is half the number of unknowns, rounded up. For a translation there are two unknowns, so one pair suffices. An affine map has six unknowns, so three pairs are needed. A homography has eight free parameters, so four pairs are needed, and four is the answer that matters in practice.

Four pairs are enough only if the configuration is not degenerate. No three of the four points in the first image may lie on a line, and no three of their images may lie on a line either. The reason is that a homography maps lines to lines. If three points on one line are sent to three points that are not collinear, no homography can do it, and the linear system for \\(H\\) has no solution.

## Homographies from Point Correspondences

### Two linear formulations

Suppose that \\(\mathbf{x} = (x, y)\\) in one image corresponds to \\(\mathbf{x}' = (x', y')\\) in the other, and that the relation is \\(\tilde{\mathbf{x}}' \sim H \tilde{\mathbf{x}}\\). Written out with the division, the two coordinates of the image point are

\\[
x' = \frac{h\_{11} x + h\_{12} y + h\_{13}}{h\_{31} x + h\_{32} y + h\_{33}}, \qquad y' = \frac{h\_{21} x + h\_{22} y + h\_{23}}{h\_{31} x + h\_{32} y + h\_{33}}.\\]

Multiplying through by the denominator removes the division. The result is linear in the nine entries of \\(H\\), and it is cleanest to take the homogeneous form. Each correspondence contributes two rows:

\\[
\begin{bmatrix} -x & -y & -1 & 0 & 0 & 0 & x' x & x' y & x' \\end{bmatrix} \mathbf{h} = 0, \qquad \begin{bmatrix} 0 & 0 & 0 & -x & -y & -1 & y' x & y' y & y' \\end{bmatrix} \mathbf{h} = 0,\\]

where \\(\mathbf{h}\\) holds the nine entries of \\(H\\) row by row. With \\(n\\) correspondences the result is a \\(2n \times 9\\) system \\(A \mathbf{h} = 0\\), solved by the singular value decomposition exactly as for the camera matrix in the previous chapter. The solution is the right singular vector with the smallest singular value.

An alternative fixes one entry, usually \\(h\_{33} = 1\\), and moves the constant terms to the right-hand side. The unknowns are then the eight remaining entries, and the system is \\(A \mathbf{h} = \mathbf{b}\\) with \\(\mathbf{b} = (x', y')\\) for each point. Each correspondence contributes the rows \\((x, y, 1, 0, 0, 0, -x x', -y x')\\) with right-hand side \\(x'\\), and \\((0, 0, 0, x, y, 1, -x y', -y y')\\) with right-hand side \\(y'\\). Four points give exactly eight equations, and more points give an overdetermined system solved by least squares.

**Worked example.** Map the corners of the unit square to the quadrilateral with corners \\((0,0)\\), \\((2,0)\\), \\((2,2)\\) and \\((0,1)\\), taking the corners in that order. Use the normalization \\(h\_{33} = 1\\) and write the conditions one correspondence at a time.

The point \\((0, 0)\\) maps to \\((0, 0)\\). Because the denominator is \\(h\_{33} = 1\\) there, this gives \\(h\_{13} = 0\\) and \\(h\_{23} = 0\\).

The point \\((0, 1)\\) maps to \\((0, 1)\\). The denominator is \\(h\_{32} + 1\\), so \\(x' = h\_{12} / (h\_{32} + 1) = 0\\) gives \\(h\_{12} = 0\\), and \\(y' = h\_{22} / (h\_{32} + 1) = 1\\) gives \\(h\_{22} = h\_{32} + 1\\).

The point \\((1, 0)\\) maps to \\((2, 0)\\). The denominator is \\(h\_{31} + 1\\), so \\(y' = h\_{21} / (h\_{31} + 1) = 0\\) gives \\(h\_{21} = 0\\), and \\(x' = h\_{11} / (h\_{31} + 1) = 2\\) gives \\(h\_{11} = 2 (h\_{31} + 1)\\).

The point \\((1, 1)\\) maps to \\((2, 2)\\). The denominator is \\(h\_{31} + h\_{32} + 1\\), and the numerators reduce to \\(h\_{11} + h\_{12}\\) and \\(h\_{22}\\) because \\(h\_{13} = h\_{23} = h\_{21} = 0\\). So \\(h\_{11} = 2 (h\_{31} + h\_{32} + 1)\\) and \\(h\_{22} = 2 (h\_{31} + h\_{32} + 1)\\).

Comparing the two expressions for \\(h\_{11}\\) gives \\(h\_{32} = 0\\). Then \\(h\_{22} = 1\\), and \\(h\_{22} = 2 (h\_{31} + 1)\\) gives \\(h\_{31} = -\tfrac12\\), so \\(h\_{11} = 1\\). The homography is

\\[
H = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 1 & 0 \\\\ -\tfrac12 & 0 & 1 \end{bmatrix}.\\]

Check the corner \\((1, 1)\\): \\(H (1, 1, 1)^T = (1, 1, \tfrac12)^T\\), and dividing by the last entry gives \\((2, 2)\\). The same check passes at the other three corners. The homogeneous method gives the same matrix up to scale, which is all that the mapping depends on.

## Warping Images

### Forward and inverse warping

Once \\(H\\) is known, the whole image can be transformed. There are two ways to do it. In **forward warping**, each source pixel \\(\mathbf{x}\\) is sent to \\(H \mathbf{x}\\) and its colour is copied to that destination. The destinations are generally not integers, and they leave gaps. A destination pixel that no source pixel lands on is a hole. Splatting spreads each colour over the neighbouring destination pixels to reduce the holes, but it blurs the result.

In **inverse warping**, each destination pixel \\(\mathbf{x}'\\) is sent back through \\(H^{-1}\\) to find its source location, and the colour is read from the source there. Every destination pixel receives a value, so there are no holes. The new problem is that the source location is generally not an integer, so the value must be interpolated.

### Bilinear interpolation

Let the source location be \\((i + a, j + b)\\) with \\(0 \le a, b < 1\\). The four surrounding pixels are \\((i, j)\\), \\((i+1, j)\\), \\((i, j+1)\\) and \\((i+1, j+1)\\). Bilinear interpolation interpolates linearly along the top and bottom rows, then between the two results. Combining the steps gives one formula:

\\[
f(i+a,\\, j+b) = (1-a)(1-b)\\, f(i,j) + a(1-b)\\, f(i+1,j) + (1-a)\\, b\\, f(i,j+1) + a b\\, f(i+1,j+1).\\]

The weights are areas. The weight of each corner is the area of the rectangle that lies diagonally opposite it, inside the unit cell, as Figure 2 shows. The four weights are non-negative and add to one.

![Bilinear weights shown as areas inside the unit cell](figures/cv06-bilinear-weights.png)

*Figure 2: The unit cell has its four corner pixels at the corners of the square, and the red dot is the source location at offset a horizontally and b vertically. The shaded rectangle opposite each corner has the area that becomes that corner's weight. Nearby corners get large weights and far corners get small ones, so the interpolated value changes smoothly as the location moves.*

Take \\(a = 0.25\\) and \\(b = 0.5\\), with values \\(f(i,j) = 10\\), \\(f(i+1,j) = 20\\), \\(f(i,j+1) = 30\\) and \\(f(i+1,j+1) = 40\\). The weights are \\(0.75 \times 0.5 = 0.375\\), \\(0.25 \times 0.5 = 0.125\\), \\(0.75 \times 0.5 = 0.375\\) and \\(0.25 \times 0.5 = 0.125\\). The value is \\(0.375 \cdot 10 + 0.125 \cdot 20 + 0.375 \cdot 30 + 0.125 \cdot 40 = 22.5\\). The same answer comes from interpolating first along each row, giving \\(12.5\\) at the top and \\(32.5\\) at the bottom, and then halfway between them, \\(12.5 + 0.5 (32.5 - 12.5) = 22.5\\).

Nearest-neighbour interpolation takes the value of the closest pixel. It is cheaper but produces blocky results, and its value changes abruptly where the nearest pixel switches. Bicubic interpolation fits smooth cubic functions through a \\(4 \times 4\\) neighbourhood and gives smoother results at a higher cost.

## Mosaics and Rectification

### Images from a common centre

Consider a camera that rotates about its optical centre and takes two images. Let \\(K\\) be the intrinsic matrix, and let \\(R\\) be the rotation between the two orientations. A pixel \\(\mathbf{x}\\) in the first image corresponds to the viewing ray \\(K^{-1} \tilde{\mathbf{x}}\\) in the first camera's frame. The same ray expressed in the second camera's frame is \\(R K^{-1} \tilde{\mathbf{x}}\\), and it lands at the pixel \\(K R K^{-1} \tilde{\mathbf{x}}\\). The matrix \\(H = K R K^{-1}\\) is therefore a homography between the two images.

The derivation uses no depth. Because the camera does not translate, a scene point's distance along its ray does not change where it lands in the second image. The mapping depends only on the ray direction and the rotation. This is why a rotating camera can build a panorama without knowing the three-dimensional structure of the scene.

### Building a mosaic

A panorama is built from a sequence of overlapping images taken while the camera rotates about its centre. For each pair of neighbouring images, compute the homography, warp one image onto the other, and blend the overlap. Repeat for each further image. Overlap is essential, because the homography must be estimated from points visible in both images. In practice the points are matched automatically, and outliers are removed with a robust procedure such as RANSAC, described in [Descriptors, Matching and Robust Fitting](08-descriptors-matching-and-robust-fitting.md).

A tripod that rotates the camera about its focal point is the simplest setup. The planar projection works for a limited field of view. A full wraparound panorama needs a different surface: consumer software projects the images onto a cylinder and unwraps it, because the rays toward the sides of a wide view are not well represented on one plane.

### Homographies induced by a plane

A homography also arises from scene geometry. Suppose all world points lie on the plane \\(aX + bY + cZ = d\\) with \\(c \ne 0\\). Solve for \\(Z = (d - aX - bY)/c\\) and substitute into the camera matrix. Writing \\(M^{(j)}\\) for the \\(j\\)-th column of \\(M\\), the product becomes

\\[
M \begin{bmatrix} X \\\\ Y \\\\ Z \\\\ 1 \end{bmatrix} = \left(M^{(1)} - \frac{a}{c} M^{(3)}\right) X + \left(M^{(2)} - \frac{b}{c} M^{(3)}\right) Y + \left(M^{(4)} + \frac{d}{c} M^{(3)}\right).\\]

The three bracketed columns form a \\(3 \times 3\\) matrix that acts on \\((X, Y, 1)^T\\). That matrix is a homography. It maps each point of the plane to its image, and the same argument applies to any plane in the scene. Four points on each plane determine the map, so homographies appear throughout computer vision.

### Rectifying a plane

If the homography between a plane and its image is known, the plane can be viewed as if it faced the camera. This is **rectification**. A building facade, a floor, or a sports field has lines that converge in the image. Choose four points that form a known rectangle on the plane, such as the corners of a floor tile, and warp them to a square. The rest of the plane follows from the same homography.

Floor tiles provide a concrete check. A tile of 9 inches is 9 \\(\times\\) 2.54 = 22.86 cm, and after rectification the tiles in the image are squares of that size, so lengths on the plane can be measured directly. The same method applied to a painted football field produces an overhead view in which the lines are parallel and the players' feet lie in their correct places. Their bodies are stretched, because the body is not in the plane.

## Projective Geometry

### Rays, points and lines

Projective geometry gives a single language for the points and lines that appear above. Take the camera frame with \\(x\\) to the right, \\(y\\) down and \\(z\\) along the viewing direction, which is right-handed. An image point \\((x, y)\\) is the ray \\((x, y, 1)\\) from the centre of projection. Every point \\((sx, sy, s)\\) on the same ray projects to the same image point. Two homogeneous vectors represent the same point when they are proportional, and this is what the symbol \\(\sim\\) means.

A line in the image is the set of points satisfying \\(ax + by + c = 0\\). Write it as the homogeneous vector \\(\mathbf{l} = (a, b, c)^T\\). A point \\(\mathbf{p} = (x, y, 1)^T\\) lies on the line exactly when \\(\mathbf{l}^T \mathbf{p} = 0\\). If \\((a, b)\\) is a unit normal, the line is at signed distance \\(-c\\) from the origin along that normal.

### Cross products give lines and intersections

The key identities follow from the fact that the cross product of two vectors is perpendicular to both. Let \\(\mathbf{p}\_1\\) and \\(\mathbf{p}\_2\\) be two points. The line through them must be perpendicular to both, so

\\[
\mathbf{l} = \mathbf{p}\_1 \times \mathbf{p}\_2.\\]

Dually, the intersection of two lines \\(\mathbf{l}\_1\\) and \\(\mathbf{l}\_2\\) is the point perpendicular to both, so \\(\mathbf{p} = \mathbf{l}\_1 \times \mathbf{l}\_2\\).

For example, let \\(\mathbf{p}\_1 = (1, 2, 1)\\) and \\(\mathbf{p}\_2 = (3, 1, 1)\\). Then \\(\mathbf{l} = (2 \cdot 1 - 1 \cdot 1,\ 1 \cdot 3 - 1 \cdot 1,\ 1 \cdot 1 - 2 \cdot 3) = (1, 2, -5)\\), which is the line \\(x + 2y - 5 = 0\\). Both points satisfy it: \\(1 + 4 - 5 = 0\\) and \\(3 + 2 - 5 = 0\\). Intersect it with the vertical line \\(x = 4\\), which is \\((1, 0, -4)\\). The cross product is \\((1, 2, -5) \times (1, 0, -4) = (-8, -1, -2)\\), which is proportional to \\((4, \tfrac12, 1)\\) and so represents the image point \\((4, \tfrac12)\\). Substituting confirms it: \\(4 + 1 - 5 = 0\\).

The same algebra gives the test for incidence. A point lies on a line exactly when the dot product of their homogeneous vectors is zero. Points and lines are both three-vectors, and the formulas for joining and intersecting swap roles under this duality. The same duality links the points in one image to the epipolar lines in the other, which is the central idea of the two-view relations below.

### Ideal points and the line at infinity

A ray parallel to the image plane never meets the plane at a finite point. Its homogeneous form \\((x, y, 0)\\) is an **ideal point**, a point at infinity in the direction \\((x, y)\\). Parallel lines meet at an ideal point. The lines \\(x + y = 0\\) and \\(x + y = 1\\) have homogeneous vectors \\((1, 1, 0)\\) and \\((1, 1, -1)\\). Their cross product is \\((-1, 1, 0)\\), which is the ideal point in the direction \\((1, -1)\\) shared by both lines.

All ideal points lie on one line, the **line at infinity** \\(\mathbf{l}\_\infty = (0, 0, 1)^T\\), because \\((0, 0, 1)\\) dotted with \\((x, y, 0)\\) is zero. A line whose homogeneous vector has a zero third entry, such as \\((a, b, 0)\\), is a different object. It is the line \\(ax + by = 0\\), which passes through the image origin. When the origin is the principal point, such a line passes through the point where the optical axis meets the image. It is not the line at infinity.

In three dimensions the same ideas hold with more coordinates. A plane \\(AX + BY + CZ + D = 0\\) is a four-vector, and so is a point. Points and planes are dual in three dimensions, and projective transformations are \\(4 \times 4\\) matrices. The two-view relations below use only the two-dimensional case.

## The Essential Matrix

### Epipolar geometry

Two cameras observe the same scene point \\(P\\). The line joining their two centres is the **baseline**. Together the baseline and \\(P\\) define the **epipolar plane**, and each world point defines its own. The plane meets each image plane in a line, the **epipolar line**. The **epipole** in an image is the point where the baseline meets that image plane.

The epipolar constraint follows. If \\(P\\) appears at \\(\mathbf{x}\\) in the first image, its match in the second image lies somewhere on the epipolar line through \\(\mathbf{x}\\). The search for the match is therefore one-dimensional. Figure 3 shows the geometry in a slice through the epipolar plane, where the image planes appear as lines.

![Two cameras and two world points on one ray from the first camera, drawn in the epipolar plane](figures/cv06-epipolar-plane.png)

*Figure 3: The plane shown contains both camera centres and the world point X, so it is an epipolar plane, and each image plane appears as a line. The second world point X' lies on the same ray from the first camera, so both project to the same point x in image 1. Their images in image 2 differ, and both lie on the same epipolar line, with the separation set by the depth of each point.*

Figure 3 also shows the key consequence. Depth decides where the match sits along the epipolar line. A point close to the cameras moves a long way between the two images, and a distant point moves very little. Matching is therefore a search along a known line, not over the whole image.

### Calibrated cameras

Suppose both cameras are calibrated, so that each image point can be converted to a ray in its camera's frame. Let the first camera frame be the world frame, and let the second frame be related by a rotation \\(R\\) and a translation \\(T\\). A point \\(X\\) in the first frame appears in the second frame as

\\[
X' = R X + T.\\]

The derivation of the epipolar constraint takes four steps.

1. Take the cross product of both sides with \\(T\\). Since \\(T \times T = 0\\), the result is \\(T \times X' = T \times R X\\).
2. Take the dot product of both sides with \\(X'\\). The left side vanishes, because \\(T \times X'\\) is perpendicular to \\(X'\\). This gives \\(X' \cdot (T \times R X) = 0\\).
3. Write the cross product as a matrix. For any \\(\mathbf{a}\\), \\(\mathbf{a} \times \mathbf{b} = [\mathbf{a}]\_\times \mathbf{b}\\), where

\\[
[\mathbf{a}]\_\times = \begin{bmatrix} 0 & -a\_3 & a\_2 \\\\ a\_3 & 0 & -a\_1 \\\\ -a\_2 & a\_1 & 0 \end{bmatrix}.\\]

4. Substitute, so that \\(X'^T [T]\_\times R X = 0\\). The matrix

\\[
E = [T]\_\times R\\]

is the **essential matrix**, and the constraint is \\(X'^T E X = 0\\).

The essential matrix has rank two. The matrix \\([\mathbf{a}]\_\times\\) annihilates \\(\mathbf{a}\\), because \\(\mathbf{a} \times \mathbf{a} = 0\\), so its rank is at most two. When \\(\mathbf{a} \neq 0\\) some \\(2 \times 2\\) minor of it is non-zero, so the rank is exactly two. Multiplying by the rotation does not change the rank, so \\(E\\) has rank two as well.

The constraint holds for any scale of \\(X\\). Replacing \\(X\\) by \\(\lambda X\\) multiplies both sides by \\(\lambda\\), so the equation depends only on the directions of the two rays. For image points written in normalized camera coordinates \\(\mathbf{x} = (x, y, 1)\\) and \\(\mathbf{x}' = (x', y', 1)\\), the constraint is \\(\mathbf{x}'^T E \mathbf{x} = 0\\). For a given \\(\mathbf{x}\\), the vector \\(\mathbf{l}' = E \mathbf{x}\\) is the epipolar line in image 2, since \\(\mathbf{x}'\\) must satisfy \\(\mathbf{l}'^T \mathbf{x}' = 0\\).

### Parallel image planes

When the image planes are parallel, \\(R\\) is the identity and \\(T = (-B, 0, 0)^T\\), where \\(B\\) is the baseline length. Then \\([T]\_\times\\) gives

\\[
E = \begin{bmatrix} 0 & 0 & 0 \\\\ 0 & 0 & B \\\\ 0 & -B & 0 \end{bmatrix}.\\]

Take a world point whose two camera rays are \\((x, y, f)\\) and \\((x', y', f)\\), where \\(f\\) is the focal length. Then \\(E (x, y, f)^T = (0,\ Bf,\ -By)^T\\), and the constraint becomes

\\[
(x', y', f) \cdot (0,\ Bf,\ -By)^T = Bf\\,y' - Bf\\,y = 0.\\]

Dividing by \\(Bf\\) gives \\(y' = y\\). The match of a point at height \\(y\\) lies on the same horizontal line in the other image. This is the familiar result for stereo with parallel cameras, now derived from the essential matrix rather than assumed.

## The Fundamental Matrix

### Weak calibration

Suppose now that the intrinsic matrices \\(K\\) and \\(K'\\) of the two cameras are unknown, but of the usual form, with a focal length, offsets, and zero skew. Their pixels are \\(\mathbf{x} = K \mathbf{x}\_c\\) and \\(\mathbf{x}' = K' \mathbf{x}'\_c\\) in the camera coordinates \\(\mathbf{x}\_c\\) and \\(\mathbf{x}'\_c\\). The calibrated constraint \\(\mathbf{x}'\_c{}^T E \mathbf{x}\_c = 0\\) still holds, with \\(\mathbf{x}\_c = K^{-1} \mathbf{x}\\) and \\(\mathbf{x}'\_c = K'^{-1} \mathbf{x}'\\). Substituting gives \\((K'^{-1} \mathbf{x}')^T E (K^{-1} \mathbf{x}) = 0\\), and the transpose of \\(K'^{-1}\\) moves to the left:

\\[
\mathbf{x}'^T F \mathbf{x} = 0, \qquad F = K'^{-T} E K^{-1}.\\]

The matrix \\(F\\) is the **fundamental matrix**. It contains everything that the epipolar relation needs, and it does not require knowing \\(K\\), \\(K'\\), \\(R\\) or \\(T\\) separately. Some references swap the labels of the two images, which only changes the side of \\(F\\) on which each point appears.

### Epipolar lines and epipoles from F

For a point \\(\mathbf{x}\\) in image 1, the epipolar line in image 2 is \\(\mathbf{l}' = F \mathbf{x}\\), and for a point \\(\mathbf{x}'\\) in image 2, the epipolar line in image 1 is \\(\mathbf{l} = F^T \mathbf{x}'\\). The matching point must lie on the line, so the search for correspondences is a search along \\(F \mathbf{x}\\).

The epipoles are the points that lie on every epipolar line in their image. A point \\(\mathbf{e}\\) in image 1 lies on every line \\(F^T \mathbf{x}'\\) exactly when \\((F^T \mathbf{x}')^T \mathbf{e} = \mathbf{x}'^T F \mathbf{e} = 0\\) for every \\(\mathbf{x}'\\), which means \\(F \mathbf{e} = 0\\). Similarly the epipole \\(\mathbf{e}'\\) in image 2 satisfies \\(F^T \mathbf{e}' = 0\\). The epipoles are therefore the null vectors of \\(F\\) and \\(F^T\\).

### Why F has rank two

Because \\(F\\) has a non-trivial null vector, its determinant is zero, and in fact \\(F\\) has rank two. A short argument shows why. Suppose a plane in the scene has a homography \\(H\\) that maps points of image 1 to image 2, so \\(\mathbf{x}' \sim H \mathbf{x}\\) for points on that plane. The epipolar line of \\(\mathbf{x}\\) in image 2 passes through the epipole \\(\mathbf{e}'\\) and through \\(H \mathbf{x}\\). Its homogeneous vector is their cross product:

\\[
\mathbf{l}' = \mathbf{e}' \times H \mathbf{x} = [\mathbf{e}']\_\times H \mathbf{x}.\\]

Since \\(\mathbf{l}' = F \mathbf{x}\\) for all \\(\mathbf{x}\\), we get \\(F = [\mathbf{e}']\_\times H\\). The factor \\([\mathbf{e}']\_\times\\) has rank two, so \\(F\\) has rank at most two, and rank two in the generic case. The same factorization \\(F = [\mathbf{e}']\_\times G\\) holds for any pair of cameras, with a general \\(3 \times 3\\) matrix \\(G\\) in place of \\(H\\), so every fundamental matrix is singular.

### The eight-point algorithm

The constraint is linear in the nine entries of \\(F\\). Write \\(\mathbf{x} = (x, y, 1)\\) and \\(\mathbf{x}' = (x', y', 1)\\), and let \\(\mathbf{f}\\) be the vector of the nine entries of \\(F\\) taken row by row. Each correspondence gives one equation,

\\[
\begin{bmatrix} x' x & x' y & x' & y' x & y' y & y' & x & y & 1 \end{bmatrix} \mathbf{f} = 0.\\]

Because the constraint is homogeneous, \\(F\\) is determined only up to scale, so there are eight unknowns and eight correspondences are the minimum. The method is called the eight-point algorithm. With more correspondences the system \\(A \mathbf{f} = 0\\) is overdetermined, and its solution is the right singular vector of \\(A\\) with the smallest singular value, as before.

The coordinates should be normalized first, for the same reason as in the calibration chapter: pixel values in the hundreds make the columns of \\(A\\) very different in size. Normalization transforms the points by a similarity so that they are centred and have a mean distance of about \\(\sqrt{2}\\) from the origin. The matrix is estimated in normalized coordinates and then transformed back.

The eight-point solution is generally not singular, because noise in the correspondences pushes it away from rank two. Epipolar lines computed from such an \\(F\\) do not meet at a common epipole. The fix is to project the estimate onto the set of rank-two matrices.

### Enforcing rank two

Take the singular value decomposition \\(F = U D V^T\\) with \\(D = \operatorname{diag}(r, s, t)\\) and \\(r \ge s \ge t\\). Set the smallest singular value to zero, giving \\(\hat{D} = \operatorname{diag}(r, s, 0)\\), and form \\(\hat{F} = U \hat{D} V^T\\). For a square matrix, \\(U\\) and \\(V\\) are both \\(3 \times 3\\) orthogonal matrices, and \\(\hat{F}\\) has rank two. Among all rank-two matrices, \\(\hat{F}\\) is the one closest to \\(F\\) in the Frobenius norm. If the singular values were \\(3\\), \\(2\\) and \\(1\\), the correction keeps \\(3\\) and \\(2\\) and replaces \\(1\\) by zero. In practice the correction is applied to the normalized matrix, which is better conditioned.

## Applications

### Stereo rectification

When \\(F\\) is known, each point in one image has a known epipolar line in the other, but these lines differ from point to point. Stereo matching would then search along a different line for each pixel. **Rectification** removes this complication by warping both images so that the epipolar lines become horizontal and aligned, which requires a homography for each image. The mapping sends the epipole to a point at infinity along the horizontal axis. All epipolar lines then pass through that point and are parallel horizontal lines. The correspondence of each pixel lies on the same row in the other image, and standard stereo methods can search along rows.

The effect is large when the two views differ greatly. Two photographs of a sculpture from very different viewpoints have skewed epipolar lines. After rectification the same pair has horizontal lines, and a row-based search finds the matches directly.

### Structure from many images

When many photographs of a scene are available, each pair of images gives its own fundamental matrix once correspondences are found. The pairwise relations are combined into a consistent set of cameras and three-dimensional points. The systems built on this idea, usually called photo tourism, reconstructed well-photographed landmarks from collections of photographs of the same site. Fundamental matrices are the first step. By themselves they give only the epipolar geometry, and the cameras and points must still be recovered from it. When the images are consecutive frames of a video, the correspondences come from tracking, as described in [Motion, Optical Flow and Feature Tracking](10-motion-optical-flow-and-feature-tracking.md).

## Summary

- A homography is a \\(3 \times 3\\) matrix with eight free parameters. It maps a plane to its image, and it is determined by four points, no three collinear.
- Affine maps keep parallelism. Projective maps keep lines but not parallelism.
- Inverse warping with bilinear interpolation avoids the holes that forward warping leaves.
- A camera that rotates about its centre relates its images by \\(H = K R K^{-1}\\), which needs no depth.
- Points and lines are both three-vectors in homogeneous coordinates. A line through two points is their cross product, and the intersection of two lines is also a cross product.
- The essential matrix \\(E = [T]\_\times R\\) satisfies \\(\mathbf{x}'^T E \mathbf{x} = 0\\) for calibrated cameras.
- The fundamental matrix \\(F = K'^{-T} E K^{-1}\\) satisfies the same constraint for uncalibrated ones. It has rank two, and its epipoles are its null vectors.
- The eight-point algorithm estimates \\(F\\) linearly. The estimate is then projected onto rank-two matrices.

## See Also

- [Cameras, Perspective and Stereo Geometry](04-cameras-perspective-and-stereo.md)
- [Camera Parameters and Calibration](05-camera-parameters-and-calibration.md)
- [Descriptors, Matching and Robust Fitting](08-descriptors-matching-and-robust-fitting.md)
- [Motion, Optical Flow and Feature Tracking](10-motion-optical-flow-and-feature-tracking.md)
