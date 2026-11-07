# Camera Parameters and Calibration

The chapter on cameras and stereo derived perspective projection for an idealized pinhole camera, which assumes that the camera frame is the world frame and that pixels are the units of length. Real cameras differ on both counts. This chapter separates their parameters into extrinsic parameters, which place the camera in the world, and intrinsic parameters, which turn camera coordinates into pixel coordinates. The two groups combine into one 3 by 4 camera matrix, and calibration estimates that matrix from images of points whose world positions are known.

## Extrinsic Parameters: Where the Camera Sits

### Rigid bodies and their degrees of freedom

A camera's pose is a rigid transformation, because the camera body keeps its shape as it moves. A **rigid body** is a set of points whose mutual distances never change. The number of independent numbers needed to place a rigid body in space is its number of degrees of freedom.

To count them, take a box. Place one corner anywhere in space; that takes three numbers, x, y and z. Rigidity fixes the distance from that corner to a second corner, so the second corner lies on a sphere around the first. Its direction needs two angles, latitude and longitude, which adds two more. The box can then spin about the line joining the two corners, which adds one more angle. The total is 3 + 2 + 1 = 6. A rigid transformation therefore has six degrees of freedom: three for translation and three for rotation.

**Definition (extrinsic parameters).** The six numbers that describe the rigid transformation from world coordinates to camera coordinates. They give the camera's position and orientation, and they change when the camera moves but not when its lens is changed.

### Frames and notation

We write \\(P^A\\) for the coordinates of a point \\(P\\) in a frame \\(A\\), meaning its components along the basis vectors of \\(A\\). The same physical point has different components in different frames, but the point itself does not move. If two frames have the same orientation and differ only by an origin shift, then

\\[
P^B = P^A + O\_A^B,\\]

where \\(O\_A^B\\) is the position of the origin of \\(A\\) written in frame \\(B\\). This is a translation.

### Rotations between frames

A rotation changes the components of a point without changing the point. The rotation matrix \\(R\_{AB}\\) takes components in \\(A\\) to components in \\(B\\), so \\(P^B = R\_{AB} P^A\\) when the origins coincide. Its column \\(j\\) is the \\(j\\)-th basis vector of \\(A\\) written in \\(B\\), and its row \\(i\\) is the \\(i\\)-th basis vector of \\(B\\) written in \\(A\\). Since both sets of basis vectors are orthonormal, the matrix is orthogonal:

\\[
R^T R = I, \qquad R^{-1} = R^T, \qquad \det R = 1.\\]

The inverse change of frame is therefore \\(R\_{BA} = R\_{AB}^T\\). The determinant is 1 rather than -1 because both frames are right-handed.

A rotation about the \\(z\\) axis by an angle \\(\theta\\) keeps the \\(z\\) component fixed and rotates the \\(x\\) and \\(y\\) components in their plane:

\\[
R\_z(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\\\ \sin\theta & \cos\theta & 0 \\\\ 0 & 0 & 1 \end{bmatrix}.\\]

The matrices for rotations about \\(x\\) and \\(y\\) follow the same pattern with the axis fixed:

\\[
R\_x(\varphi) = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & \cos\varphi & -\sin\varphi \\\\ 0 & \sin\varphi & \cos\varphi \end{bmatrix}, \qquad R\_y(\theta) = \begin{bmatrix} \cos\theta & 0 & \sin\theta \\\\ 0 & 1 & 0 \\\\ -\sin\theta & 0 & \cos\theta \end{bmatrix}.\\]

### Euler angles and the order of rotations

Any rotation can be written as a product of three elementary rotations. Rotations about different axes do not commute, so the order matters: \\(R\_z R\_x\\) and \\(R\_x R\_z\\) are different matrices. Other fields use other sequences, and the one that matters is the one fixed by the software or convention in use. This chapter uses the aviation convention of heading, pitch and roll. Start with a roll \\(\varphi\\) about the \\(x\\) axis, then pitch \\(\theta\\) about the new \\(y\\) axis, then yaw \\(\psi\\) about the newest \\(z\\) axis. Written with fixed axes, the composed rotation is

\\[
R = R\_z(\psi)\\, R\_y(\theta)\\, R\_x(\varphi).\\]

Two cautions apply. The sign of each angle follows the right-hand rule, so a positive angle is counterclockwise when the axis points toward the viewer. And the three angles do not determine the rotation until the order is fixed; the same numbers in a different order give a different matrix.

### Homogeneous coordinates for rigid motion

A point \\(P = (x, y, z)^T\\) becomes \\((x, y, z, 1)^T\\) in homogeneous coordinates. With this convention, a rotation followed by a translation, \\(P^B = R P^A + O\\), is a single matrix product:

\\[
\begin{bmatrix} P^B \\\\ 1 \end{bmatrix} = \begin{bmatrix} R & O \\\\ 0^T & 1 \end{bmatrix} \begin{bmatrix} P^A \\\\ 1 \end{bmatrix}.\\]

The \\(4 \times 4\\) matrix is invertible. Its inverse is \\(\begin{bmatrix} R^T & -R^T O \\\\ 0^T & 1 \end{bmatrix}\\), which can be checked by multiplying the two matrices: the top-right block becomes \\(-R R^T O + O = 0\\), and the top-left block becomes \\(R R^T = I\\). Inverting a transform is how a camera-to-world description becomes a world-to-camera one, and the reverse, so the two descriptions carry the same information.

### The extrinsic matrix

Projection needs the transformation from world coordinates to camera coordinates. Let \\(C\\) be the camera centre in world coordinates, and let \\(R\\) rotate world directions into camera directions. A world point \\(P\\) is seen along the vector \\(P - C\\), and in camera coordinates that vector is \\(R(P - C)\\). Hence

\\[
P^C = R P^W - R C = R P^W + t, \qquad t = -RC.\\]

The translation column \\(t\\) is therefore \\(-RC\\), not the camera centre itself. The centre is recovered from the same parameters as \\(C = -R^T t\\). In homogeneous form the world-to-camera transform is

\\[
\begin{bmatrix} P^C \\\\ 1 \end{bmatrix} = \begin{bmatrix} R & t \\\\ 0^T & 1 \end{bmatrix} \begin{bmatrix} P^W \\\\ 1 \end{bmatrix},\\]

and the top three rows, the \\(3 \times 4\\) matrix \\([R \mid t]\\), are the extrinsic matrix used in projection.

A small example fixes the conventions. Take \\(R = R\_z(90^\circ) = \begin{bmatrix} 0 & -1 & 0 \\\\ 1 & 0 & 0 \\\\ 0 & 0 & 1 \end{bmatrix}\\) and \\(t = (1, 2, 3)^T\\). The world point \\((1, 0, 0)\\) maps to \\(P^C = R(1, 0, 0)^T + t = (0, 1, 0) + (1, 2, 3) = (1, 3, 3)\\). The centre is \\(C = -R^T t\\). Since \\(R^T t = (2, -1, 3)^T\\), the centre is \\(C = (-2, 1, -3)\\). As a check, \\(R(P^W - C) = R(3, -1, 3)^T = (1, 3, 3)^T\\), which agrees with the direct computation.

**Degrees of freedom of the extrinsic matrix.** The \\(3 \times 4\\) matrix has twelve entries, but only six are free. The rotation block has nine entries, and \\(R^T R = I\\) gives six independent equations, so \\(R\\) carries three free parameters. Adding the three entries of \\(t\\) gives six. This is why a camera pose is described by three angles and three translations, even though the matrix that carries them has twelve numbers.

## Intrinsic Parameters: From Camera Coordinates to Pixels

### The ideal projection and its departures

In the idealized model, a point \\((x, y, z)\\) in camera coordinates, with \\(z > 0\\), projects to the image at \\(u = f x / z\\) and \\(v = f y / z\\), where \\(f\\) is the focal length. Four assumptions behind these equations fail in practice.

1. **Units.** The focal length \\(f\\) is a length, measured in millimetres, while pixel coordinates count pixels. Each image axis needs a scale factor that converts length into pixels. For example, a 50 mm lens over a sensor with 5 µm pixels gives a focal length of 50 mm / 0.005 mm = 10,000 pixels. Sometimes the focal length is quoted directly in pixels for this reason.

2. **Non-square pixels.** The horizontal and vertical scales need not be equal, so the image has two scales, \\(\alpha\\) and \\(\beta\\). Their ratio \\(\beta / \alpha\\) is the aspect ratio. Some calibration examples report a ratio of about 95 percent, but they do not make clear which dimension the 95 percent refers to. The argument below therefore uses only the fact that the ratio can differ from one.

3. **Principal point.** The optical axis meets the sensor at a point \\((c\_x, c\_y)\\) that need not be the image origin. A sensor cropped from a larger array, or one that is slightly misaligned with the lens, shifts the origin.

4. **Skew.** The two sampling directions need not be perpendicular. If the sampling axes make an angle \\(\theta\\), the lattice of pixels is a set of parallelograms rather than squares. Figure 1 shows the difference.

![Pixel lattices with perpendicular and skewed sampling axes](figures/cv05-sensor-skew.png)

*Figure 1: Each dot is a pixel centre. On the left the sampling axes are perpendicular to each other, so the lattice is made of squares. On the right the sampling directions meet at an angle theta, so each cell is a parallelogram, and the skew parameter measures how far the sampling deviates from perpendicular. The dashed arrows show the ideal coordinate axes.*

Including the four departures, the projection equations become \\(u = \alpha x / z + s\\, y / z + c\_x\\) and \\(v = \beta y / z + c\_y\\), where \\(s\\) is the skew. The skew term makes \\(u\\) depend on \\(y\\): moving along the second sampling direction also moves the pixel along the first, which is exactly what non-perpendicular sampling axes do. Written in homogeneous form, the relation is linear:

\\[
\begin{bmatrix} u z \\\\ v z \\\\ z \end{bmatrix} = \begin{bmatrix} \alpha & s & c\_x \\\\ 0 & \beta & c\_y \\\\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\\\ y \\\\ z \end{bmatrix}.\\]

The point \\((u z, v z, z)\\) is the homogeneous pixel vector. Dividing by its last entry recovers \\((u, v)\\). The \\(3 \times 3\\) matrix on the right is the **intrinsic matrix** \\(K\\).

### The five intrinsic parameters

The intrinsic matrix is

\\[
K = \begin{bmatrix} \alpha & s & c\_x \\\\ 0 & \beta & c\_y \\\\ 0 & 0 & 1 \end{bmatrix},\\]

and it has five parameters: the two scales \\(\alpha\\) and \\(\beta\\), the skew \\(s\\), and the principal point \\((c\_x, c\_y)\\). One standard arrangement writes the horizontal scale as the focal length in pixels, \\(f = \alpha\\), and the vertical scale as \\(a f\\), where \\(a = \beta / \alpha\\) is the aspect ratio. Then \\(K\\) has entries \\(f\\), \\(s\\), \\(c\_x\\), \\(a f\\) and \\(c\_y\\). The two forms carry the same five numbers.

A quick count seems to give six: the focal length, the two pixel sizes, the two offsets and the skew. The count is five because the focal length and the pixel sizes never appear separately. They enter only through the products \\(\alpha = f / s\_x\\) and \\(\beta = f / s\_y\\), where \\(f\\) is the focal length in millimetres and \\(s\_x\\) and \\(s\_y\\) are the physical pixel sizes in millimetres. Only two scale numbers are independent, so the total is two scales plus two offsets plus one skew, which is five.

Many practical calibrations assume more. Square pixels remove the aspect ratio, zero skew removes \\(s\\), and a principal point at the image centre removes \\(c\_x\\) and \\(c\_y\\). What remains is the focal length alone, and a rough "lightweight" calibration can search for that one number.

## The Full Camera Matrix

### Combining extrinsic and intrinsic parameters

For a world point \\(P^W\\), the extrinsic step gives camera coordinates \\(P^C = R P^W + t\\), and the intrinsic step gives the homogeneous pixel vector \\(w\\,(u, v, 1)^T = K P^C\\), where \\(w = z\\) is the depth of the point. Substituting the first into the second gives

\\[
w \begin{bmatrix} u \\\\ v \\\\ 1 \end{bmatrix} = K [R \mid t] \begin{bmatrix} P^W \\\\ 1 \end{bmatrix} = M \tilde{P}.\\]

The \\(3 \times 4\\) matrix \\(M = K [R \mid t]\\) is the **camera matrix**. It maps a homogeneous world point to a homogeneous pixel. Once \\(M\\) is known, the pixel of any world point follows by one matrix product and a division.

Write the rows of \\(M\\) as \\(m\_1, m\_2, m\_3 \in \mathbb{R}^4\\). The division by the last coordinate gives

\\[
u = \frac{m\_1 \cdot \tilde{P}}{m\_3 \cdot \tilde{P}}, \qquad v = \frac{m\_2 \cdot \tilde{P}}{m\_3 \cdot \tilde{P}}.\\]

**Degrees of freedom.** \\(M\\) has twelve entries, but \\(\lambda M\\) projects every point to the same pixel as \\(M\\) for any non-zero \\(\lambda\\). So \\(M\\) is defined only up to scale, and it has eleven free parameters. This count matches the parameters: five intrinsic, three rotation and three translation. Figure 2 shows how the parameters are chained.

![Block diagram of the projection chain from world point to pixel](figures/cv05-calibration-pipeline.png)

*Figure 2: Reading left to right, a world point is moved into the camera frame by the extrinsic matrix, then mapped to homogeneous pixel coordinates by the intrinsic matrix, and finally divided by its last entry. The green and orange labels show how many parameters each stage holds. The full matrix M has eleven free numbers after the scale is removed.*

### The camera centre from M

Write \\(M = [Q \mid b]\\), where \\(Q\\) is the \\(3 \times 3\\) block on the left and \\(b\\) is the last column. From \\(M = K[R \mid t]\\) we get \\(Q = KR\\), which is invertible, and \\(b = Kt\\). The camera centre \\(C\\) is the one world point that is not projected anywhere, so its homogeneous form \\(\tilde{C}\\) satisfies \\(M \tilde{C} = 0\\). Solving this directly gives

\\[
\tilde{C} = \begin{bmatrix} -Q^{-1} b \\\\ 1 \end{bmatrix}.\\]

The check is immediate: \\(M \tilde{C} = -Q Q^{-1} b + b = 0\\). The same fact can be derived without the factorization. Take a world point \\(P\\), and write the points on the line through \\(P\\) and the centre as \\(P + \mu C\\). All of these project to the image of \\(P\\), so \\(M(P + \mu C) = MP + \mu MC\\) must be proportional to \\(MP\\) for every \\(\mu\\). For \\(\mu \neq 0\\) this forces \\(MC\\) to be parallel to \\(MP\\). Choose three world points whose images \\(MP\\) are linearly independent; \\(MC\\) must be parallel to all three, which is possible only if \\(MC = 0\\).

As a numerical example, take \\(K\\) with \\(\alpha = \beta = 800\\), \\(s = 0\\) and a principal point \\((320, 240)\\), together with the \\(R\\) and \\(t\\) of the earlier example. Then

\\[
M = K[R \mid t] = \begin{bmatrix} 0 & -800 & 320 & 1760 \\\\ 800 & 0 & 240 & 2320 \\\\ 0 & 0 & 1 & 3 \end{bmatrix}.\\]

The point \\((1, 0, 0, 1)^T\\) maps to \\((1760, 3120, 3)^T\\), so its pixel is \\((1760/3, 3120/3) = (586.7, 1040)\\). The centre gives \\(Q = \begin{bmatrix} 0 & -800 & 320 \\\\ 800 & 0 & 240 \\\\ 0 & 0 & 1 \end{bmatrix}\\) and \\(b = (1760, 2320, 3)^T\\). Then \\(-Q^{-1} b\\) is \\((-2, 1, -3)^T\\), the centre found in the extrinsic example.

## Calibration from Known Points

### Resectioning

Suppose the world positions \\(P\_i\\) of \\(n\\) points are known and their pixels \\((u\_i, v\_i)\\) have been measured. Estimating \\(M\\) from these correspondences is called **resectioning**. The term comes from photogrammetry, the older discipline of measuring geometry from photographs. A typical setup places markers on the scene, measures their world positions with a surveyor's theodolite to define a world frame, and then locates each marker in the image.

### Linear equations for one point

Take one correspondence, with homogeneous world point \\(\tilde{P} = (X, Y, Z, 1)^T\\) and pixel \\((u, v)\\). From the division formulas, \\(u (m\_3 \cdot \tilde{P}) = m\_1 \cdot \tilde{P}\\), and similarly for \\(v\\). Collect the twelve entries of \\(M\\) into one vector \\(\mathbf{m} = (m\_1^T, m\_2^T, m\_3^T)^T\\). The two equations become

\\[
\tilde{P}^T m\_1 - u\\, \tilde{P}^T m\_3 = 0, \qquad \tilde{P}^T m\_2 - v\\, \tilde{P}^T m\_3 = 0.\\]

As rows acting on \\(\mathbf{m}\\), these read

\\[
\begin{bmatrix} \tilde{P}^T & 0^T & -u\\, \tilde{P}^T \end{bmatrix} \mathbf{m} = 0, \qquad \begin{bmatrix} 0^T & \tilde{P}^T & -v\\, \tilde{P}^T \end{bmatrix} \mathbf{m} = 0.\\]

Written out, the two rows are linear in the twelve unknowns. For the point \\((1, 2, 3, 1)\\) with pixel \\((5, 4)\\), they are

\\[
\begin{bmatrix} 1 & 2 & 3 & 1 & 0 & 0 & 0 & 0 & -5 & -10 & -15 & -5 \\end{bmatrix}, \qquad \begin{bmatrix} 0 & 0 & 0 & 0 & 1 & 2 & 3 & 1 & -4 & -8 & -12 & -4 \\end{bmatrix}.\\]

Each correspondence contributes two rows to a matrix \\(A\\) with \\(2n\\) rows and twelve columns, and the calibration problem is \\(A \mathbf{m} = 0\\). This system is homogeneous, so \\(\mathbf{m} = 0\\) is always a solution. That trivial solution is useless, so the problem is to find a non-zero \\(\mathbf{m}\\). Because \\(M\\) is defined only up to scale, a unit-length solution is what we want.

### How many points, and which points

Each correspondence gives two equations, and \\(M\\) has eleven free parameters, so at least six points are needed: twelve equations for eleven unknowns. More points give a better estimate, because the measured pixels contain errors.

Six points are not enough if they lie on one plane. Suppose every world point has \\(Z = 0\\). Then the entries of \\(\tilde{P}\\) in the third position are zero, so the columns of \\(A\\) that multiply \\(m\_{13}\\), \\(m\_{23}\\) and \\(m\_{33}\\) vanish. The matrix then has rank at most nine, and the solution is not unique. The points must span three dimensions. This restriction explains why the planar calibration target discussed below needs a different method.

### Solving with the singular value decomposition

We want the unit vector \\(\mathbf{m}\\) that makes \\(\lVert A \mathbf{m} \rVert\\) as small as possible. Use the singular value decomposition \\(A = U D V^T\\), where \\(V\\) is a \\(12 \times 12\\) orthogonal matrix, \\(U\\) has orthonormal columns, and \\(D = \operatorname{diag}(\sigma\_1, \dots, \sigma\_{12})\\) with \\(\sigma\_1 \ge \dots \ge \sigma\_{12} \ge 0\\).

Because \\(U\\) has orthonormal columns, multiplying by it does not change lengths. So \\(\lVert A \mathbf{m} \rVert = \lVert D V^T \mathbf{m} \rVert\\). Substitute \\(\mathbf{y} = V^T \mathbf{m}\\). Since \\(V\\) is orthogonal, \\(\lVert \mathbf{y} \rVert = \lVert \mathbf{m} \rVert = 1\\), and

\\[
\lVert A \mathbf{m} \rVert^2 = \sum\_{i=1}^{12} \sigma\_i^2 y\_i^2.\\]

This sum is smallest when all the weight of the unit vector \\(\mathbf{y}\\) sits on the smallest singular value, that is \\(\mathbf{y} = (0, \dots, 0, 1)^T\\). Then \\(\mathbf{m} = V \mathbf{y}\\) is the last column of \\(V\\). The same answer comes from the eigenvector view: \\(A^T A = V D^2 V^T\\), so the last column of \\(V\\) is the eigenvector of \\(A^T A\\) with the smallest eigenvalue.

The procedure has three steps. Build \\(A\\) from the correspondences. Take the right singular vector of \\(A\\) with the smallest singular value. Reshape its twelve entries row by row into the \\(3 \times 4\\) matrix \\(M\\). The result is \\(M\\) up to a scale and a sign, since \\(-M\\) also projects every point to the same pixel. With exact data \\(\sigma\_{12}\\) is zero and the solution is exact. With measured data it is the best fit in the algebraic sense.

Pixel coordinates in the hundreds sit next to homogeneous ones equal to one, so the columns of \\(A\\) differ greatly in size. This scale mismatch degrades the accuracy of the SVD, and it is the reason for the normalization step in the gold standard procedure below.

### The inhomogeneous alternative

Because \\(M\\) is defined only up to scale, one could instead fix one entry, usually the bottom-right one, to 1. The equations then become an inhomogeneous system \\(A \mathbf{x} = b\\) with eleven unknowns, and the known pixels move to the right-hand side. This is simpler to write, but it is risky. Fixing an entry to 1 is valid only if that entry is not close to zero in the true solution. If it is, the other entries must take very large values to compensate, and the solve becomes ill-conditioned. The SVD method avoids choosing any entry, so it is preferred.

### Strengths and limits of the linear method

The linear method, usually called direct linear calibration or the direct linear transformation, is simple to set up and solve. It has four limits.

1. It does not return the camera parameters directly. The matrix \\(M\\) must be factored into \\(K\\), \\(R\\) and \\(t\\) afterwards.
2. It is approximate, because it assumes that the projection is exactly linear. Radial lens distortion cannot be represented within the projective model.
3. It cannot enforce a known value. If the focal length is known precisely, the linear method has no way to keep it fixed.
4. It minimizes an algebraic error, \\(\lVert A \mathbf{m} \rVert\\), rather than the distance between measured and predicted pixels, which is the quantity we care about.

The last limit motivates the next section.

## Geometric Error and the Gold Standard

### What to minimize

The natural error for a camera model is the distance in the image between each measured pixel \\(x\_i\\) and the pixel \\(\hat{x}\_i(M)\\) that \\(M\\) predicts for the same world point. The total **geometric error** is

\\[
E(M) = \sum\_i \lVert x\_i - \hat{x}\_i(M) \rVert^2.\\]

Unlike the algebraic error, this sum is measured in pixels, and each point contributes in proportion to its image distance. The algebraic error multiplies each equation by its own denominator \\(m\_3 \cdot \tilde{P}\\), so distant points and nearby points are weighted differently. The geometric error avoids that bias.

Minimizing \\(E\\) is a nonlinear problem because \\(\hat{x}\_i(M)\\) divides by a function of \\(M\\). It is solved iteratively, typically with the Levenberg–Marquardt algorithm, starting from the linear solution. The same machinery also accepts nonlinear models: radial distortion terms can be added as parameters, and a known focal length can be imposed as a constraint.

### The gold standard

The **gold standard** of calibration is the maximum-likelihood estimate. If the measured pixels are perturbed by independent Gaussian noise of equal variance, then the likelihood is largest when \\(E\\) is smallest, so minimizing the geometric error is the right thing to do. The standard procedure has five steps.

1. Normalize the coordinates. Translate and scale the world points, and separately the image points, so that their values are of order one. Hartley and Zisserman's multiple view geometry text recommends this for numerical stability, and it addresses the scale mismatch noted above.
2. Compute a linear solution with the direct linear transformation and the SVD.
3. Use that solution to predict the image points of the normalized world points.
4. Minimize the total geometric error with a nonlinear method, starting from the linear solution.
5. Undo the normalization to obtain \\(M\\) in the original coordinates.

Only the first two steps are needed for the linear result, which is the cheaper version. The full procedure costs more but is the estimate one should report when accuracy matters. Six points are the minimum for either. The procedure works best with many more points spread over a non-planar set of positions.

![Observed and predicted pixels with residual segments for a candidate camera matrix](figures/cv05-reprojection-error.png)

*Figure 3: Red dots are measured pixels, and open circles are the pixels predicted by a candidate camera matrix for the same world points. Each grey segment is a residual, and the geometric error E(M) is the sum of their squared lengths. Minimizing E moves the open circles onto the red dots, so the figure shows what the nonlinear step is doing.*

## Calibrating with a Planar Target

### Why a single plane fails and several planes work

The linear method of the earlier section needs world points that do not all lie on one plane. A flat calibration target gives coplanar points, so the linear method cannot be used on one view of it. The solution is to photograph the same flat target in several poses. Each pose is a different plane in space, so the combined point set is not coplanar, but the method works with the homography between the target and each image instead of the full \\(3 \times 4\\) matrix.

### Constraints from one view

Choose the world frame so that the target is the plane \\(Z = 0\\). A target point \\((X, Y, 0, 1)^T\\) then projects through \\(M = K [r\_1\ r\_2\ t]\\), where \\(r\_1\\) and \\(r\_2\\) are the first two columns of \\(R\\). The third column of \\(R\\) drops out because \\(Z = 0\\). So the pixel is \\(\mathbf{x} \sim H (X, Y, 1)^T\\) with

\\[
H = K [r\_1 \ r\_2 \ t] = [h\_1 \ h\_2 \ h\_3].\\]

Here \\(h\_1\\), \\(h\_2\\) and \\(h\_3\\) are the columns of \\(H\\), and \\(\sim\\) means equality up to scale. This is a homography, which is the subject of the next chapter. Since \\(r\_1\\) and \\(r\_2\\) are orthonormal, \\(r\_1^T r\_2 = 0\\) and \\(\lVert r\_1 \rVert = \lVert r\_2 \rVert\\). Put \\(\omega = K^{-T} K^{-1}\\), a symmetric matrix that depends only on the intrinsics. Using \\(h\_i = \lambda K r\_i\\) for some scale \\(\lambda\\), the two orthonormality conditions become

\\[
h\_1^T \omega h\_2 = 0, \qquad h\_1^T \omega h\_1 = h\_2^T \omega h\_2.\\]

Each view therefore supplies two linear equations in the six entries of the symmetric matrix \\(\omega\\). Because \\(\omega\\) is defined only up to scale, it has five free values, and the five intrinsic parameters are recovered from it. In general three views are needed, and the intrinsics come from a factorization of \\(\omega\\). Once \\(K\\) is known, each view gives its extrinsics directly. With \\(\mu = \lVert K^{-1} h\_1 \rVert\\), the rotation columns are \\(r\_1 = K^{-1} h\_1 / \mu\\) and \\(r\_2 = K^{-1} h\_2 / \mu\\), the third column is \\(r\_3 = r\_1 \times r\_2\\), and the translation is \\(t = K^{-1} h\_3 / \mu\\). The intrinsics do not depend on knowing the target's pose, which is why the positions of the target need not be measured.

### Practical procedure

Print a checkerboard pattern and check that the squares print square. Mount it on a rigid board, so that it does not bend between shots. Move the board to several positions and orientations in front of the camera, and capture a set of images. Detect the corners in each image, and match them to their known positions on the board. Then solve the constraints above and refine the result with the geometric error. Software packages for computer vision include routines for exactly this, and the method is usually known by the name of its author, Zhang's method.

The same idea applies when a camera is mounted on a robot. If the checkerboard is fixed to the robot's hand, the robot's kinematics give the pose of the board in the robot base frame for each image. The images then relate the camera to the robot, a problem called hand-eye calibration.

## Summary

- The extrinsic parameters are a rotation with three degrees of freedom and a translation with three. They place the camera in the world.
- The intrinsic matrix \\(K\\) has five parameters: two scales, a skew, and a principal point. The focal length and pixel sizes enter only through the scales.
- The camera matrix \\(M = K[R \mid t]\\) is \\(3 \times 4\\) and defined up to scale, so it has eleven degrees of freedom.
- The camera centre is the null vector of \\(M\\), and equals \\(-Q^{-1} b\\) when \\(M = [Q \mid b]\\).
- Direct linear calibration stacks two equations per point into \\(A\mathbf{m} = 0\\) and takes the right singular vector of \\(A\\) with the smallest singular value. It needs six points that are not all coplanar.
- The geometric error, minimized from the linear start, is the maximum-likelihood criterion under Gaussian pixel noise. Normalization improves the numerical solution.
- Multi-plane calibration uses the homographies induced by a planar target in several poses, and needs at least three views in general.

## See Also

- [Cameras, Perspective and Stereo Geometry](04-cameras-perspective-and-stereo.md)
- [Homographies and Two-View Geometry](06-homographies-and-two-view-geometry.md)
