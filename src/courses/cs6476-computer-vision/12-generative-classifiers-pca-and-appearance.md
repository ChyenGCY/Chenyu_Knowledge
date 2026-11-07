# Generative Classifiers, PCA and Appearance Models

Recognition attaches labels that people would recognize to what a camera sees. A generative classifier models the distribution of each category and assigns a new input to the category that explains it best. Principal component analysis gives these models a compact coordinate system: a few directions capture the variation within a class, and the error of reconstructing an image from them tests whether it belongs to the class at all. The chapter closes by applying the same ideas to tracking, where a subspace of appearance is updated as the target changes.

## What Recognition Asks

Recognition covers several tasks. Verification asks whether an object of a given class is present ("is this a lamp?"). Detection asks where instances occur without being told where to look. Identification asks which particular instance it is, such as a particular face. Categorization labels the objects in a scene, and scene labeling assigns a label to the whole image. This chapter concentrates on generic categorization: given training images of a category, recognize new instances of it that were not in the training set.

**Basic-level categories.** One object has many valid labels. A particular dog can be called by its name, a German shepherd, a dog, a mammal, an animal or a living thing. Research in cognitive psychology since the 1970s identifies a basic level, the level at which members share a similar perceived shape. Asked to imagine a dog, people produce a dog; asked for an animal, they produce a specific animal such as a deer. People confirm "is it a dog?" faster than "is it an animal?", children learn "dog" before "animal", and the actions one performs with dogs form a coherent set. A recognition system that must label things therefore has to choose its categories, and the basic level is usually the one whose members look alike enough to model.

Other categories are defined by function, such as chairs, which share a purpose but little visual form, or by context, such as "things in an office". Context also biases recognition: in an office a stapler is more likely than a horsewhip. Estimates of the number of visual categories that people can distinguish run to the tens of thousands.

**Why recognition is hard.** Appearance changes with illumination, pose, viewpoint, background clutter and occlusion, and individuals within one class differ from each other. Objects rarely appear alone: pedestrians and vehicles overlap in street scenes. The same small patch of intensities can be a cellphone in one picture and a shoe in another, so context from the rest of the scene decides the label. An image has millions of pixels, and the pose of a person has many degrees of freedom. Practical successes have come where variation is narrow, such as license plates in a fixed font, handwritten digits, fingerprints, and face detection.

**Uses.** A household robot that clears a dishwasher must recognize cups, notice a dropped one, and know where cups are kept. A photo service suggests names by finding faces and matching them against the tags of a user's friends. A digital field guide identifies a species from a photograph of a leaf. A shopping search finds shoes similar to a given image, which requires recognizing both the object type and its look.

## Supervised Classification and Minimum Risk

Supervised classification learns a function from features to labels using labeled training examples. Before one classifier can be called better than another, "better" has to be defined. The two ingredients are the kinds of mistakes a classifier makes and the cost of each kind of mistake.

There are two broad strategies. A **generative** classifier builds a model of each class, the density of its features, and asks which model explains a new example best. A **discriminative** classifier learns only the boundary between classes and does not model any class in full. This chapter covers generative classifiers, and discriminative ones follow in the next chapter.

**Definition (risk).** Let \\(L(a \to b)\\) be the loss incurred when a true class \\(a\\) is labeled \\(b\\), with \\(L(a \to a) = 0\\). The risk of a decision rule is the expected loss. For two classes 4 and 9,

\\[
R = P(\text{call 4 as 9})\\, L(4 \to 9) + P(\text{call 9 as 4})\\, L(9 \to 4).\\]

If a rule calls fours nines 15 percent of the time, that share multiplies \\(L(4 \to 9)\\). The number is illustrative. The goal is to minimize the risk.

Risk is an average over the feature \\(x\\), so it is minimized by choosing, at each \\(x\\), the label with the smaller conditional expected loss. Saying 4 at \\(x\\) costs \\(P(9 \mid x)\\, L(9 \to 4)\\) on average, because a true nine is labeled 4. Saying 9 costs \\(P(4 \mid x)\\, L(4 \to 9)\\). The minimum-risk rule says 4 when

\\[
P(4 \mid x)\\, L(4 \to 9) > P(9 \mid x)\\, L(9 \to 4),\\]

and 9 otherwise. The posterior probabilities are the hard part. Bayes' rule writes them with the class densities and priors, \\(P(c \mid x) = p(x \mid c) P(c) / p(x)\\). Since \\(p(x)\\) is common to both sides, the rule becomes

\\[
p(x \mid 4)\\, P(4)\\, L(4 \to 9) > p(x \mid 9)\\, P(9)\\, L(9 \to 4).\\]

**Example (two Gaussian classes).** Let \\(p(x \mid 4) = \mathcal{N}(x; -1, 1)\\) and \\(p(x \mid 9) = \mathcal{N}(x; 1, 1)\\), with equal priors. Let \\(L(9 \to 4) = 2\\) and \\(L(4 \to 9) = 1\\), so that a misread nine costs twice as much as a misread four. The rule becomes \\(p(x \mid 4) > 2\\, p(x \mid 9)\\). The log of the likelihood ratio is

\\[
\ln p(x \mid 4) - \ln p(x \mid 9) = \frac{(x - 1)^2 - (x + 1)^2}{2} = -2x,\\]

so the rule says 4 when \\(-2x > \ln 2\\), that is, when \\(x < -\tfrac{1}{2}\ln 2 \approx -0.347\\). The table below checks this at three points, with posteriors and expected losses.

| \\(x\\) | \\(P(4 \mid x)\\) | Expected loss of saying 4 | Expected loss of saying 9 | Decision |
|---|---|---|---|---|
| \\(-1\\) | 0.881 | 0.238 | 0.881 | 4 |
| \\(0\\) | 0.500 | 1.000 | 0.500 | 9 |
| \\(1\\) | 0.119 | 1.762 | 0.119 | 9 |

*Table: posteriors and expected losses for the two Gaussian classes with asymmetric losses. Each row gives the decision with the smaller expected loss. The boundary lies between \\(x = -1\\) and \\(x = 0\\).*

With symmetric losses the same algebra gives the boundary at \\(x = 0\\), where the two densities are equal. The asymmetric loss moves the boundary toward the class whose errors are more expensive, so that the rule says 4 only when it is more sure. A misread nine, which in a postal code sends mail to a different place, is the costlier error in this example. The figure shows the class densities, the regions they induce and the two expected-loss curves.

![Two panels: the weighted class densities of 4 and 9 with the decision boundary, and the expected loss of saying 4 or 9 as a function of the feature, which cross at the boundary](figures/ch12_minimum_risk.png)

*Figure: minimum-risk decisions for the two Gaussian classes. Panel (a) shows the prior-weighted densities, with the regions where the rule says 4 (orange) and 9 (blue) separated by the dashed boundary at \\(x \approx -0.35\\). Panel (b) shows the expected loss of each decision; the rule picks the lower curve, and the curves cross at the boundary. The dotted line marks the boundary for symmetric losses, at zero.*

## Class-Conditional Likelihoods and the Likelihood-Ratio Test

The generative recipe is to estimate \\(p(x \mid c)\\) for each class and the priors \\(P(c)\\) from labeled data. Skin detection shows it in practice. Each pixel is described by its hue, the color with brightness and saturation removed. Labeled images give two histograms: \\(P(\text{hue} \mid \text{skin})\\) from skin pixels and \\(P(\text{hue} \mid \text{not skin})\\) from the rest. Skin hue is nearly the same across skin tones once brightness is removed, but the two histograms overlap, since some non-skin pixels have skin-like hue and some skin appears in tattoos or under unusual lighting.

These histograms are likelihoods. The question for a new pixel is the posterior \\(P(\text{skin} \mid x)\\), which Bayes' rule supplies: \\(P(\text{skin} \mid x) \propto P(x \mid \text{skin})\\, P(\text{skin})\\). The prior is not given by the histograms. It is estimated from the labeled data and depends on the scene, since a typical photograph of a person has a small fraction of skin pixels.

**Example (which condition decides skin).** Suppose the bin containing a pixel's hue has \\(P(x \mid \text{skin}) = 0.5\\) and \\(P(x \mid \text{not skin}) = 0.1\\). Four conditions could be used to decide. (1) \\(P(x \mid \text{skin}) > P(x \mid \text{not skin})\\) compares likelihoods and ignores the prior. (2) \\(P(\text{skin} \mid x) > P(\text{not skin} \mid x)\\) compares posteriors directly. (3) \\(P(x \mid \text{skin}) P(\text{skin}) > P(x \mid \text{not skin}) P(\text{not skin})\\) is condition 2 after Bayes' rule, since \\(p(x)\\) cancels. (4) \\(P(\text{skin} \mid x) P(x) > P(\text{not skin} \mid x) P(x)\\) is valid but adds nothing.

Condition 1 can fail. With \\(P(\text{skin}) = 0.2\\), condition 3 gives \\(0.5 \times 0.2 = 0.10\\) against \\(0.1 \times 0.8 = 0.08\\), so the pixel is skin, with posterior \\(0.10/0.18 = 0.556\\). In a scene where skin is rarer, say \\(P(\text{skin}) = 0.05\\), the same likelihoods give \\(0.025\\) against \\(0.095\\). The pixel is not skin, with posterior \\(0.025/0.120 = 0.208\\), even though condition 1 still holds.

**Likelihood-ratio test.** Dividing condition 3 by the not-skin term gives the likelihood-ratio test. With equal costs, a pixel is skin when

\\[
\frac{P(x \mid \text{skin})}{P(x \mid \text{not skin})} > \frac{P(\text{not skin})}{P(\text{skin})}.\\]

For the first prior the threshold is \\(0.8/0.2 = 4\\), and the ratio \\(0.5/0.1 = 5\\) exceeds it, so the pixel is skin. For the second the threshold is \\(0.95/0.05 = 19\\), and the ratio of 5 does not exceed it. With unequal losses, the same derivation from the minimum-risk rule gives the threshold \\(P(\text{not skin})\\, L(\text{not skin} \to \text{skin}) / (P(\text{skin})\\, L(\text{skin} \to \text{not skin}))\\).

**Likelihood models.** A histogram is discrete and needs many samples in every bin. A parametric model, such as a single Gaussian or a mixture of Gaussians, is continuous and needs far fewer samples to estimate. The nonparametric alternatives, nearest-neighbor methods and Parzen windows, need data wherever the density is not negligible. For several classes, the decision is \\(c^\star = \arg\max\_c\\, p(x \mid c)\\, P(c)\\). Adding a class needs only its likelihood and its prior, and the existing classes are unaffected.

**Strengths and weaknesses.** Generative classifiers have a firm probabilistic basis. Priors encode context: a lamp is more likely in a bedroom than in a garage. Parametric models learn from little data, and each class is modeled on its own. They can also generate samples from the learned distributions. Their weakness is that modeling the complete distribution of "not skin" is wasteful. Most of the world looks nothing like skin and is easy to reject, while the hard cases are at the boundary: a rattlesnake in brush must be separated from brush and grass, but a sports car hardly needs considering. Discriminative methods concentrate their effort on the boundary, where the decisions are actually made.

## Principal Component Analysis

Generative models work best in low-dimensional spaces. Estimating a density needs data that grows rapidly with dimension, so a model in a thousand-dimensional space is poorly determined unless the data lies in a much smaller region. Principal component analysis (PCA) finds a linear subspace that captures most of the variation. It became prominent in computer vision through the eigenface method for faces.

### Directions of maximum variance

Let \\(x\_1, \dots, x\_M\\) be data points in \\(\mathbb{R}^D\\) with mean \\(\mu\\), and let \\(y\_i = x\_i - \mu\\) be the centered points. Variation is always measured about the mean, so the centering comes first. For a unit vector \\(u\\), the coordinate of \\(y\_i\\) along \\(u\\) is \\(u^\top y\_i\\), and the variance of the data along \\(u\\) is

\\[
\mathrm{var}(u) = \frac{1}{M} \sum\_{i} (u^\top y\_i)^2 = u^\top \Sigma u, \qquad \Sigma = \frac{1}{M} \sum\_i y\_i y\_i^\top.\\]

The first principal component is the unit vector that maximizes \\(u^\top \Sigma u\\). We maximize subject to \\(u^\top u = 1\\) with a Lagrange multiplier \\(\lambda\\), using the objective \\(u^\top \Sigma u + \lambda (1 - u^\top u)\\). The constraint term vanishes at any feasible \\(u\\), so it does not change the solution. Setting the gradient to zero gives \\(2\Sigma u - 2\lambda u = 0\\), so

\\[
\Sigma u = \lambda u.\\]

The stationary points are eigenvectors of \\(\Sigma\\), and at an eigenvector \\(u^\top \Sigma u = \lambda\\). To see which eigenvector wins, expand \\(u\\) in the orthonormal eigenbasis \\(e\_j\\) of the symmetric matrix \\(\Sigma\\), with eigenvalues \\(\lambda\_1 \ge \lambda\_2 \ge \dots\\). Then \\(u = \sum\_j c\_j e\_j\\) with \\(\sum\_j c\_j^2 = 1\\), and

\\[
u^\top \Sigma u = \sum\_j \lambda\_j c\_j^2 \le \lambda\_1 \sum\_j c\_j^2 = \lambda\_1.\\]

Equality holds only when \\(u\\) is the eigenvector of the largest eigenvalue. The second component is the next eigenvector, perpendicular to the first, and the eigenvalues give the variance captured by each component. The first \\(k\\) eigenvectors span the \\(k\\)-dimensional subspace that captures the largest total variance of any \\(k\\)-dimensional subspace. The fraction captured is \\(\sum\_{j \le k} \lambda\_j / \sum\_j \lambda\_j\\).

PCA has an equivalent geometric reading. For a line through the origin with unit direction \\(x\\), Pythagoras gives the squared distance from a point \\(p\_i\\) to the line as \\(\lVert p\_i \rVert^2 - (x^\top p\_i)^2\\). Summing over the points, minimizing the total squared distance is the same as maximizing \\(x^\top (\sum\_i p\_i p\_i^\top) x\\). The best line is the axis of least inertia of the cloud, and it is the first eigenvector.

**Example (a two-dimensional cloud).** Take four points, \\((2, 1)\\), \\((-2, -1)\\), \\((1, 2)\\) and \\((-1, -2)\\), and shift them all by \\((10, 20)\\). The mean is \\((10, 20)\\), and the centered covariance is

\\[
\Sigma = \begin{bmatrix} 2.5 & 2 \\\\ 2 & 2.5 \end{bmatrix}.\\]

The characteristic equation \\((2.5 - \lambda)^2 - 4 = 0\\) gives \\(\lambda\_1 = 4.5\\) and \\(\lambda\_2 = 0.5\\), with eigenvectors \\((1, 1)/\sqrt{2}\\) and \\((1, -1)/\sqrt{2}\\). Projecting the centered points onto the first eigenvector gives the values \\(\pm 2.121\\), whose squares average to \\(4.5\\). Projecting onto the second gives \\(\pm 0.707\\), whose squares average to \\(0.5\\). The first component therefore carries \\(4.5/5 = 90\\) percent of the variance, and a one-dimensional description with the mean preserves most of the structure. The figure below shows the components through the mean; they do not pass through the origin, and the shift changes nothing else.

![Four data points with their mean, the two principal directions drawn through the mean, and dotted lines from the points to the first direction](figures/ch12_pca_plane.png)

*Figure: principal components of four points. The data cloud is centered at the mean (cross), not at the origin. The green arrow is the first principal direction, and the purple arrow is the second; both are drawn with length twice the square root of their eigenvalues. The dotted segments show each point's projection onto the first direction, the coordinate kept when the data are reduced to one dimension.*

### Images as vectors: the Gram trick

An image of \\(100 \times 100\\) pixels is a vector of \\(D = 10^4\\) numbers, and a megapixel image has \\(D = 10^6\\). The covariance matrix \\(\Sigma\\) then has \\(D^2\\) entries, a hundred million for the first case and a trillion for the second. Decomposing it directly is impractical. But there are only \\(M\\) images, and the trick uses that. Let \\(A\\) be the \\(D \times M\\) matrix whose columns are the centered images \\(\phi\_i\\), so that \\(\Sigma = AA^\top / M\\). If \\(A^\top A v = \lambda v\\), then \\(AA^\top (Av) = A(A^\top A v) = \lambda (Av)\\). So \\(Av\\) is an eigenvector of \\(AA^\top\\) with the same eigenvalue, and since \\(\lVert Av \rVert^2 = v^\top A^\top A v = \lambda\\) for a unit \\(v\\), the normalized vector \\(u = Av / \sqrt{\lambda}\\) is a unit eigenvector. The work reduces to decomposing an \\(M \times M\\) matrix.

**Example (two images).** Let \\(\phi\_1 = (1, 1, -2)\\) and \\(\phi\_2 = (-1, -1, 2)\\). Centered data must sum to zero, and these do. Then \\(A^\top A = \begin{bmatrix} 6 & -6 \\\\ -6 & 6 \end{bmatrix}\\), with eigenvalues 12 and 0. For \\(\lambda = 12\\), \\(v = (1, -1)/\sqrt{2}\\) and \\(Av = (\phi\_1 - \phi\_2)/\sqrt{2} = (2, 2, -4)/\sqrt{2}\\), which has length \\(\sqrt{12}\\). The unit eigenvector is \\(u\_1 = (1, 1, -2)/\sqrt{6}\\). The eigenvalue 0 gives \\(Av = 0\\), so it contributes nothing. Two centered images therefore give one nonzero eigenvector. In general the centering constraint \\(\sum\_i \phi\_i = 0\\) removes one dimension, so there are \\(M - 1\\) useful eigenvectors, not \\(M\\).

### Faces, eigenfaces and face space

Crop and align face images to a common size and position, and treat each as a vector. Most such images lie near a low-dimensional subspace of image space, which is called face space. The principal components of the centered faces are the **eigenfaces**. A face is then described by the mean face \\(\mu\\) and \\(k\\) coefficients,

\\[
x \approx \mu + \sum\_{j=1}^{k} w\_j u\_j, \qquad w\_j = u\_j^\top (x - \mu),\\]

where \\(k\\) is typically 20 to 200 for images with \\(D\\) between \\(10^4\\) and \\(10^6\\). A 10,000-number image is thus described by about twenty numbers. Each coefficient's variance over the training set is \\(u\_j^\top \Sigma u\_j = \lambda\_j\\), so its standard deviation is \\(\sqrt{\lambda\_j}\\). Adding and subtracting three of these standard deviations times an eigenface, from the mean, shows the variation that the component captures. The first eigenface usually varies the lighting from one side of the face to the other. Other components capture further systematic differences between faces, and the later ones look increasingly ghostly.

Recognition with eigenfaces follows four steps for a new image \\(x\\). Subtract the mean. Project onto the basis to get the coefficients \\(w\_j\\). Reconstruct \\(\hat{x} = \mu + \sum\_j w\_j u\_j\\) and measure \\(\lVert x - \hat{x} \rVert\\); a large value means the image is not a face, as an image of three people on a bicycle would be. Finally, compare the coefficient vector \\((w\_1, \dots, w\_k)\\) with stored vectors for known people and choose the closest under Euclidean distance. The closeness can be read as a likelihood, since the subspace is assumed to hold most of the variation.

The method has limits. The dot product between two images is meaningful only if they are aligned in position and scale, so misaligned eyes or cluttered backgrounds degrade recognition. PCA finds the direction of greatest variance across the whole population, which is not always the direction that separates identities. When two classes are separated along a direction that is not their maximum-variance direction, projecting onto the first component mixes them. Fisher's linear discriminant chooses directions that separate classes, and it is a discriminative alternative. Finally, PCA is linear: when the data lie on a curved manifold, a line or plane misses the structure, and kernel PCA is the usual extension. The same linear decomposition appears in other settings, such as gait recognition from walking measurements and body shape models that a few control parameters can drive.

## Reconstruction as a Membership Test

A basis describes the images it was built from. An image of a face reconstructs well from eigenfaces, but an image of a bicycle or a bag of chips does not. The reconstruction error therefore measures whether an image belongs to the class the basis describes. To find faces in a larger image, one scans patches and keeps those with small reconstruction error. Better detectors exist now, but the reconstruction test was an early and influential way to find faces.

The probabilistic version makes the test explicit. Model the patch \\(z\\) as Gaussian around the mean with covariance \\(BB^\top + \epsilon I\\), where the columns of \\(B\\) span the subspace and \\(\epsilon\\) is a small noise variance. The likelihood is proportional to \\(\exp(-d^2/2)\\) with \\(d^2 = (z - \mu)^\top (BB^\top + \epsilon I)^{-1} (z - \mu)\\). To see what \\(d^2\\) measures, take the columns of \\(B\\) to be orthonormal, as for PCA eigenvectors, and write \\(B = U \Lambda^{1/2}\\) with \\(U\\) orthonormal and \\(\Lambda\\) diagonal. Then \\(BB^\top + \epsilon I = U(\Lambda + \epsilon I)U^\top + \epsilon (I - UU^\top)\\), and inverting this block form gives

\\[
\left(BB^\top + \epsilon I\right)^{-1} = U (\Lambda + \epsilon I)^{-1} U^\top + \frac{1}{\epsilon} (I - U U^\top).\\]

Let \\(v = z - \mu\\) and \\(\gamma = U^\top v\\). Then

\\[
d^2 = \sum\_j \frac{\gamma\_j^2}{\lambda\_j + \epsilon} + \frac{\lVert v - U\gamma \rVert^2}{\epsilon}.\\]

The first term measures the distance within face space, and the second measures the distance out of it, the residual that the basis cannot reconstruct. When \\(\epsilon\\) is small, the out-of-space term dominates, so the likelihood depends mainly on how far the observation lies from the subspace.

**Example.** Take one basis vector \\(u = (1, 0, 0)\\) with \\(\lambda = 1\\), and let \\(z - \mu = (3, 4, 0)\\) with \\(\epsilon = 0.1\\). The coefficient is \\(\gamma = 3\\), the reconstruction is \\((3, 0, 0)\\), and the residual is \\((0, 4, 0)\\), of length 4. The distance is \\(d^2 = 9/1.1 + 16/0.1 = 8.18 + 160 = 168.2\\). Nearly all of \\(d^2\\) comes from the residual, and the patch receives a small likelihood because it lies far from face space.

![Two test points relative to a one-dimensional subspace through the mean, with dashed residual segments drawn perpendicular to the subspace](figures/ch12_residual_membership.png)

*Figure: membership by reconstruction. The blue line is a one-dimensional subspace through the mean, and grey points are training examples lying close to it. Point A is near the subspace, and its residual (dashed, with its projection shown as a square) is short, so it is likely a member. Point B is far from the subspace, with a long residual, so it is unlikely. The axes are illustrative, not pixel coordinates.*

## Incremental Appearance Tracking

Tracking a patch with a fixed template fails when the target's appearance changes, because the template no longer matches and the tracker drifts. Updating the template at every step fails in a different way: each small error is absorbed, and the tracker gradually locks onto a nearby object. The remedy is a model that changes slowly and is built from many examples. The approach described here uses a PCA subspace as the observation model of a particle filter, and it updates the subspace as each new appearance is tracked.

The state \\(L\_t\\) is the location of the target, either a position \\((x, y)\\), a similarity transform with rotation and scale, or an affine transform with six parameters. The dynamics are Brownian motion: each parameter moves independently by a Gaussian step, so \\(p(L\_t \mid L\_{t-1}) = \prod\_k \mathcal{N}(L\_t^{(k)}; L\_{t-1}^{(k)}, \sigma\_k^2)\\). Nothing in the dynamics uses velocity, which keeps the model simple.

The observation \\(z\_t\\) is the patch at location \\(L\_t\\), normalized to a canonical view. Its likelihood is the subspace likelihood of the previous section, \\(p(z\_t \mid L\_t) \propto \exp(-d^2/2)\\), with the basis \\(B\\) and mean \\(\mu\\) of the current appearance model. A candidate patch that reconstructs well from the basis is a good example of the target, so it receives a large weight. The posterior over locations follows the Bayes filter of the previous chapter. The particle approximation draws candidate locations from the Brownian dynamics, weights each by its subspace likelihood, and keeps the most likely one as the estimate.

Updating the subspace needs care. The naive method finds the best match in a frame, adds that match to the model, and searches again. Errors then accumulate, and the model drifts onto whatever resembles the target. The refined method uses the current basis \\(B(t-1)\\) to locate the target at time \\(t-1\\), and then computes a new basis \\(B(t)\\) from the newly observed appearance, which is used to evaluate the measurements at time \\(t\\). Each change is small, so the model cannot change radically in one step, and the basis follows the object as it turns out of the image plane, which changes its appearance without changing its identity.

The incremental update avoids recomputing the full eigendecomposition by using a recursive singular value decomposition. Its effect resembles a running mean that gives recent appearances more weight. If each new patch enters with weight \\(\alpha\\), a running mean \\(\mu\_t = (1 - \alpha)\mu\_{t-1} + \alpha z\_t\\) gives the patch from \\(k\\) frames earlier the weight \\(\alpha (1 - \alpha)^k\\), which decays with age.

The tracking loop has six steps. Build an initial basis and choose the initial location. Sample candidate locations from the dynamics model around the current location. Evaluate each candidate with the subspace likelihood. Keep the most likely candidate as the location of the target. Update the basis using the patch at that location. Return to the second step for the next frame.

**Occlusion.** A subspace model treats every pixel of the patch alike, so an occluding hand that the basis cannot represent raises the residual over the whole patch and depresses the likelihood of the true location. The fix is a weight mask. After the best location is found, each pixel is checked for how well the basis reconstructs it. Pixels that reconstruct well keep weight close to one, and pixels that do not, presumably occluded ones, receive a small weight. The distance becomes \\(d^2 = \sum\_p m\_p\\, r\_p^2\\), where \\(r\_p\\) is the residual at pixel \\(p\\) and \\(m\_p\\) is its mask weight. The mask is applied in the current and next iterations, so the occluded region stops counting against the target.

In the original work, the tracker ran at about 30 frames per second on 320 by 240 video, on the hardware of the time, with 500 particles and a basis of 50 eigenvectors. It tracked a face under large lighting changes and followed a cat through large changes of orientation. It failed when the appearance moved beyond what the basis could explain, which is the expected limit of any subspace model. Modern hardware allows far more particles and larger bases.

## Summary

- A generative classifier models each class's density and chooses the class with the largest prior-weighted likelihood, which is the minimum-risk decision when losses are equal.
- With unequal losses the decision threshold shifts. The minimum-risk rule compares expected losses at each feature value, and the likelihood-ratio test expresses it as a threshold on a ratio of class densities.
- Priors encode context but are hard to estimate, and a generative model spends effort on the whole class, while the decision depends on the boundary.
- PCA finds the orthogonal directions of greatest variance. Its eigenvalues are the variances along those directions, and the top eigenvectors give the best linear subspace of a given dimension.
- The Gram trick computes eigenvectors of an image covariance from the smaller matrix formed by the images. Centering leaves \\(M - 1\\) useful eigenvectors.
- Eigenfaces represent faces by a few coefficients. Recognition compares coefficients, and reconstruction error tests whether an image is a face at all.
- The probabilistic PCA likelihood penalizes the residual outside the subspace most heavily when the noise variance is small.
- Incremental subspace tracking combines a particle filter over deformations with a subspace likelihood, and it updates the subspace slowly to follow appearance change without drifting.

## See Also

- [Descriptors, Matching and Robust Fitting](08-descriptors-matching-and-robust-fitting.md): the local descriptors and robust fitting methods that complement the global subspace models of this chapter.
- [Tracking as Inference: Kalman and Particle Filters](11-tracking-kalman-and-particle-filters.md): the Bayes filter, particle resampling and the mean-shift tracker that use the appearance models developed here.
- [Discriminative Classifiers and Visual Words](13-discriminative-classifiers-and-visual-words.md): boundary-based classifiers, boosting and bags of visual words, which the generative methods here are compared with.
- [Color, Segmentation and Binary Morphology](15-color-segmentation-and-morphology.md): color spaces and the skin and region color models that the likelihood-ratio test applies to.
