# Discriminative Classifiers and Visual Words

Recognition asks whether a window of an image contains a face, a car or a person, and where. The earlier chapter on generative classifiers modelled each class with its own probability distribution. A discriminative classifier models only the boundary between the classes, because the boundary is all that a decision needs. This chapter builds the toolkit in order of increasing power: nearest neighbours, boosted cascades for face detection, linear and kernel support vector machines, and bags of visual words for retrieval and classification.

## Discriminative and Generative Decisions

### Minimal Risk

Every classifier makes mistakes, and the two kinds of mistake need not cost the same. Suppose a feature vector \\(x\\) comes from either a four or a nine. Let \\(c\_{49}\\) be the cost of calling a nine a four, and \\(c\_{94}\\) the cost of calling a four a nine. Labelling \\(x\\) as a four is wrong exactly when \\(x\\) is really a nine, so its **risk** is
\\[
R\_{4}(x) = P(\text{nine} \mid x)\\, c\_{49}.\\]
Labelling \\(x\\) as a nine has risk \\(R\_{9}(x) = P(\text{four} \mid x)\\, c\_{94}\\). The minimum-risk rule picks the label with the smaller risk. The **decision boundary** is where the two risks are equal.

**Example (costs can override probability).** Let \\(P(\text{four} \mid x) = 0.8\\) and \\(P(\text{nine} \mid x) = 0.2\\). Suppose calling a nine a four is ten times as bad as the reverse, so \\(c\_{49} = 10\\) and \\(c\_{94} = 1\\). Then \\(R\_{4}(x) = 0.2 \times 10 = 2.0\\) and \\(R\_{9}(x) = 0.8 \times 1 = 0.8\\). The risk-minimizing label is nine, even though four is four times as probable. With equal costs, the rule reduces to choosing the more probable class.

The costs come from outside the data. They reflect the consequences of each error, and they shift the boundary toward the class whose mistakes are more expensive. Points deep inside a class region are labelled with confidence, while points near the boundary are ambiguous.

### Why Generative Models Struggle

A generative classifier computes the posterior from the likelihood and the prior by Bayes rule:
\\[
P(c \mid x) = \frac{p(x \mid c)\\, P(c)}{\sum\_{c'} p(x \mid c')\\, P(c')}.\\]
Gaussians and mixtures of Gaussians were the first models of this kind, and they worked with modest data in moderate dimensions. Three difficulties appear as feature vectors grow, and they explain the shift to discriminative methods.

1. **High dimension.** The data needed to represent a density densely grows exponentially with the number of dimensions, so the model is starved of data.
2. **Wasted effort.** A generative model describes whole classes. For skin detection, most of the effort goes into the bulk of skin pixels, while only the confusable examples near the boundary decide the outcome. The non-skin class is worse, since it contains everything from shirts to grass to bark.
3. **Feature selection.** A generative model has no mechanism for choosing informative features. A discriminative method weighs features against each other while it searches for the boundary.

### What the Discriminative Setting Assumes

The approach assumes that the classes are fixed and known, that there is plenty of training data including examples confusable with other classes, and that the cost of the two mistakes is treated as equal. Each instance is described by a long feature vector, and the classifier is left to find where the information lies. The representation therefore does much of the work, and a poor one cannot be rescued by the classifier.

## Window-Based Detection

### Choosing a Descriptor

Object recognition in images usually means both finding an object and drawing a box around it. The usual method is windowing: cut the image into candidate windows, describe each one, and ask a classifier whether it contains the object. Three candidate descriptors show the trade-offs.

- **Colour histogram.** This captures the palette of an object, but a change in brightness or a shadow moves every colour into a different bin.
- **Raw pixels.** Concatenating all pixel values is natural but fragile. A shift of the picture moves every pixel to a new position in the vector. A bright pixel of value 9 in position 3 of a five-entry signal, and the same pixel in position 4, are at Euclidean distance \\(\sqrt{9^2 + 9^2} = \sqrt{162} \approx 12.7\\), although the content has barely changed.
- **Gradient orientation histograms.** Strong gradients survive changes in overall illumination. Divide the window into cells, compute a histogram of gradient orientations in each, and concatenate them. A small shift leaves the orientations in each cell largely unchanged. This is a *locally orderless* description: the arrangement inside a cell is ignored, but the coarse layout is kept. SIFT and the histogram-of-oriented-gradients (HOG) descriptor both follow this pattern.

### Sliding the Window

Training collects positive windows containing the object and negative windows that do not, computes their descriptors, and trains a classifier on them. Testing slides a window of fixed size over every position in a new image. At each position the classifier answers "is there an object here?", so detection is done by labelling every window. Because apparent size depends on distance, the search repeats at several window sizes.

The cost is large. A 24 by 24 window moved one pixel at a time over a 640 by 480 image has \\((640 - 24 + 1)(480 - 24 + 1) = 617 \times 457 = 281{,}969\\) positions at one scale. The classifier and the descriptor must both be cheap, and this requirement shapes the methods that follow.

## Nearest Neighbours

The nearest-neighbour rule stores every training example with its label. To classify a new point \\(x\\), it finds the closest training example and copies that label. The training points partition the feature space into cells, one per example, where a cell is the set of points for which that example is nearest. This is the Voronoi partition, and the 1-NN classifier is exactly this partition.

![1-nearest neighbour and 5-nearest neighbour decision regions for the same two-class sample](figures/cv13-knn-regions.png)

*Figure: left, the 1-NN decision regions, each cell coloured by the label of its training point. Right, the 5-NN regions for the same points. The 1-NN boundary follows individual points, while the 5-NN boundary is smoother and less sensitive to one mislabelled example.*

The rule has three problems. It is sensitive to noise, because one spurious point can carve out a wrong region. It needs memory for every training example. And it is slow, because the nearest example must be found by search over all of them, or through a tree or another index.

The robust version is the **k-NN rule**. It finds the \\(k\\) nearest training examples and assigns the majority label.

**Example (5-NN vote).** If the five nearest neighbours of a point are three negative and two positive examples, the point is labelled negative. A single neighbour cannot decide the outcome. The vote should use an odd \\(k\\) when there are two classes, so that it never ties. The idea that a consensus of many examples is less fragile than any single one is the same idea that drives boosting and bags of words below.

## Boosting and the Viola-Jones Detector

### Boosting as Reweighted Learning

Boosting builds a strong classifier from many **weak learners**, each of which is somewhat better than chance. The procedure works in rounds. Every training sample starts with equal weight. In each round, the algorithm finds a weak learner with low weighted error, and it need not be the best possible one. It then raises the weights of the samples that learner misclassifies, so the next round concentrates on them. The final classifier is a weighted vote of all the learners, with each weight reflecting that learner's accuracy.

The constants are not fixed by this description, so we give the standard AdaBoost version. Let \\(h\_t(x) \in \\{-1, +1\\}\\) be the weak learner in round \\(t\\), and let the labels be \\(y\_i \in \\{-1, +1\\}\\). The weighted error and the learner's vote are
\\[
\varepsilon\_t = \frac{\sum\_i w\_i\\, [h\_t(x\_i) \neq y\_i]}{\sum\_i w\_i},
\qquad
\alpha\_t = \tfrac{1}{2} \ln\frac{1 - \varepsilon\_t}{\varepsilon\_t}.\\]
The weights are then updated and normalized by \\(w\_i \leftarrow w\_i \exp(-\alpha\_t\\, y\_i\\, h\_t(x\_i))\\), and the final classifier is \\(H(x) = \operatorname{sign}\big(\sum\_t \alpha\_t h\_t(x)\big)\\).

**Worked round.** Take four samples with weights \\(1/4\\), and let the weak learner misclassify only the third. Then \\(\varepsilon\_1 = 1/4\\) and \\(\alpha\_1 = \tfrac12 \ln 3 \approx 0.549\\). A correct sample is multiplied by \\(e^{-\alpha\_1} = 1/\sqrt{3}\\), giving \\(0.1443\\), and the wrong sample by \\(e^{\alpha\_1} = \sqrt{3}\\), giving \\(0.4330\\). The total is \\(3(0.1443) + 0.4330 = 0.8660\\). After normalization the weights are \\(1/6, 1/6, 1/2, 1/6\\), and the misclassified sample carries half of all the weight.

This is a general property. After the update the misclassified samples always carry weight exactly one half:
\\[
\frac{\varepsilon\\, e^{\alpha}}{\varepsilon\\, e^{\alpha} + (1 - \varepsilon)\\, e^{-\alpha}} = \frac{\sqrt{\varepsilon(1-\varepsilon)}}{2\sqrt{\varepsilon(1-\varepsilon)}} = \frac{1}{2},\\]
where \\(e^{\alpha} = \sqrt{(1-\varepsilon)/\varepsilon}\\). The previous learner is therefore no better than a coin toss on the new weights, and the next learner must find something different. This is why boosting does not repeat the same classifier.

Boosting combines feature selection with classification. Choosing a weak learner is choosing a feature and a threshold, so almost any scheme for generating candidates can be used. Training cost grows linearly with the number of examples, and testing is fast.

### Rectangle Features and the Integral Image

The Viola-Jones detector uses weak learners built from rectangle features. A rectangle feature subtracts the sum of the pixels in a black region from the sum in a white region. It is a large-scale gradient, measuring the difference in average brightness between adjacent regions. Common shapes are two-rectangle, three-rectangle and four-rectangle features, in many positions and sizes.

Summing pixels directly for every feature in every window would be too slow. The **integral image** removes this cost. Its value at \\((x, y)\\) is the sum of all pixels above and to the left, including the location itself:
\\[
S(y, x) = \sum\_{r \le y}\\, \sum\_{c \le x} I(r, c).\\]
For a rectangle with rows \\(y\_1\\) to \\(y\_2\\) and columns \\(x\_1\\) to \\(x\_2\\), the value \\(S(y\_2, x\_2)\\) covers the rectangle together with the strip above it, the strip to its left, and the top-left block. Subtracting the strips \\(S(y\_1 - 1, x\_2)\\) and \\(S(y\_2, x\_1 - 1)\\) removes the extra regions. The top-left block \\(S(y\_1 - 1, x\_1 - 1)\\) was subtracted twice, so it is added back once:
\\[
\text{sum} = S(y\_2, x\_2) - S(y\_1 - 1, x\_2) - S(y\_2, x\_1 - 1) + S(y\_1 - 1, x\_1 - 1).\\]
Any rectangle costs four lookups and three additions, whatever its size. The integral image is built with two cumulative sums, or with the recurrence \\(S(y, x) = I(y, x) + S(y-1, x) + S(y, x-1) - S(y-1, x-1)\\). Implementations often pad it with a row and column of zeros, so that lookups at the top and left edges need no special case.

**Worked example.** Let \\(I\\) be the \\(5 \times 6\\) image with rows \\(1, 2, 0, 3, 1, 2\\); \\(0, 1, 4, 2, 1, 0\\); \\(2, 3, 5, 1, 2, 3\\); \\(1, 0, 2, 4, 3, 1\\); and \\(3, 1, 0, 2, 1, 2\\), indexed from \\(y = 0\\) and \\(x = 0\\). Its integral image has rows \\(1, 3, 3, 6, 7, 9\\), \\(1, 4, 8, 13, 15, 17\\), \\(3, 9, 18, 24, 28, 33\\), \\(4, 10, 21, 31, 38, 44\\) and \\(7, 14, 25, 37, 45, 53\\). The bottom-right entry 53 is the total of the image.

Take the rectangle with rows 1 to 3 and columns 2 to 4. The four lookups are \\(S(3, 4) = 38\\), \\(S(0, 4) = 7\\), \\(S(3, 1) = 10\\) and \\(S(0, 1) = 3\\), so the sum is \\(38 - 7 - 10 + 3 = 24\\). Direct addition agrees: row 1 gives \\(4 + 2 + 1 = 7\\), row 2 gives \\(5 + 1 + 2 = 8\\), and row 3 gives \\(2 + 4 + 3 = 9\\), a total of 24.

![Image and integral image for a worked rectangle sum](figures/cv13-integral-image.png)

*Figure: left, the small image with the rectangle of rows 1 to 3 and columns 2 to 4 outlined. Right, the integral image with the four corner lookups A, B, C and D marked. The sum is A minus B minus C plus D, which is 38 minus 7 minus 10 plus 3, or 24, matching the direct sum.*

Because a rectangle of any size costs the same, the detector can change the feature's size rather than rebuilding the image at each scale.

### The Cascade

A 24 by 24 window contains more than 180,000 possible rectangle features. Boosting selects those whose weak learners most reduce the weighted error. The first two selected features have intuitive meanings. One compares the dark band of the eyes with the region beneath it. The other compares a bright central region with the darker edges.

Most windows are not faces, so the detector should reject non-faces quickly. The **cascade** is a sequence of boosted stages. Stage 1 is trained on faces and non-faces, with its threshold set so that it makes no false negatives: any window it rejects is a non-face. The windows it accepts pass to stage 2, which is trained with the true faces as positives and the stage 1 false positives as negatives. A window is reported only if it passes every stage.

The saving is quantified simply. If stage \\(k\\) uses \\(c\_k\\) features and passes the fraction \\(p\_k\\) of its input onward, the expected number of features per window is
\\[
E = c\_1 + p\_1 c\_2 + p\_1 p\_2 c\_3 + \cdots .\\]
For a hypothetical three-stage cascade with \\(c = (2, 10, 50)\\), \\(p\_1 = 0.30\\) and \\(p\_2 = 0.20\\), we get \\(E = 2 + 3 + 3 = 8\\). The average window needs about eight features, although the last stage is expensive. Only the rare windows that survive the early stages reach it. Rejection is easy and acceptance is slow, and that asymmetry is the source of the speed.

### Results and Limits

The detector works well on typical images. A face turned sideways is often missed, because the classifier was trained on frontal faces, and profile faces need separate classifiers trained with the same features. Objects with face-like patterns of dark and light, such as a soccer ball, can be labelled as faces. Training is slow, because each round searches a large candidate set, while detection is very fast, because most windows are rejected after a few lookups. This combination let the method run in real time on a laptop, and later on cameras.

## Linear Support Vector Machines

### The Margin and Its Derivation

A linear classifier separates the classes with a line in two dimensions, or a hyperplane in higher dimensions, written \\(w \cdot x + b = 0\\). The vector \\(w\\) is normal to the separator, and scaling \\((w, b)\\) by any nonzero constant describes the same line. The signed distance from a point \\(x\_0\\) to the separator is \\((w^{T} x\_0 + b)/\lVert w \rVert\\). Many separators can classify a training set correctly, but the **support vector machine** chooses the one with the widest empty band between the classes, the **maximum margin**.

The derivation turns this into an optimization problem.

1. Scale \\(w\\) and \\(b\\) so that the points nearest the separator satisfy \\(w \cdot x + b = +1\\) on the positive side and \\(-1\\) on the negative side. Scaling is free, so this is always possible.
2. Give each training point a label \\(y\_i = \pm 1\\). Correct classification with the required margin is then the single constraint \\(y\_i (w \cdot x\_i + b) \ge 1\\).
3. The points lying on the margin lines are the **support vectors**. They are the only points where the constraint is tight, and the others do not affect the solution.
4. Let \\(x\_+\\) be a positive and \\(x\_-\\) a negative support vector. Then \\(w \cdot (x\_+ - x\_-) = 1 - (-1) = 2\\), so the width of the band is \\(M = 2 / \lVert w \rVert\\).
5. Maximizing \\(2/\lVert w \rVert\\) is equivalent to minimizing \\(\tfrac12 \lVert w \rVert^2\\), which is a convex quadratic program:
\\[
\min\_{w, b}\ \tfrac12 \lVert w \rVert^2 \quad \text{subject to} \quad y\_i (w \cdot x\_i + b) \ge 1 \text{ for all } i.\\]

### A Worked Separator

Take positive points \\((2, 0)\\), \\((3, 2)\\), \\((2.5, -1.5)\\) and negative points \\((0, 0)\\), \\((-1, 1)\\), \\((-0.5, -2)\\). Try \\(w = (1, 0)\\) and \\(b = -1\\), which gives the separator \\(x\_1 = 1\\). The values \\(y(w \cdot x + b)\\) are:

| Point | Label | \\(w \cdot x + b\\) | \\(y(w \cdot x + b)\\) |
|---|---|---|---|
| (2, 0) | + | 1 | 1 |
| (3, 2) | + | 2 | 2 |
| (2.5, -1.5) | + | 1.5 | 1.5 |
| (0, 0) | - | -1 | 1 |
| (-1, 1) | - | -2 | 2 |
| (-0.5, -2) | - | -1.5 | 1.5 |

Every constraint holds, and the two points with value 1 are the support vectors \\((2, 0)\\) and \\((0, 0)\\). The margin is \\(2/\lVert w \rVert = 2\\).

This is the optimum, and the Lagrange multipliers certify it. Give each constraint a multiplier \\(\alpha\_i \ge 0\\). Stationarity gives \\(w = \sum\_i \alpha\_i y\_i x\_i\\) and \\(\sum\_i \alpha\_i y\_i = 0\\). Setting \\(\alpha = 1/2\\) on the two support vectors and zero elsewhere gives \\(w = \tfrac12 (2, 0) - \tfrac12 (0, 0) = (1, 0)\\), and \\(\tfrac12 - \tfrac12 = 0\\). The dual objective is \\(\sum\_i \alpha\_i - \tfrac12 \sum\_{i,j} \alpha\_i \alpha\_j y\_i y\_j\\, x\_i \cdot x\_j = 1 - \tfrac12 \cdot \tfrac14 \cdot 4 = 0.5\\), equal to the primal value \\(\tfrac12 \lVert w \rVert^2 = 0.5\\). Equal primal and dual values certify the optimum.

![Maximum-margin separator for a small separable set, with support vectors circled](figures/cv13-max-margin.png)

*Figure: the separator is the solid line, and the margin lines \\(w \cdot x + b = \pm 1\\) are dashed. The shaded band has width \\(2/\lVert w \rVert = 2\\). The circled points are the support vectors. Moving any other point, as long as it stays beyond the margin, leaves the separator unchanged.*

### Dual Form and Soft Margin

The solution \\(w = \sum\_i \alpha\_i y\_i x\_i\\) is a weighted sum of training inputs. Complementary slackness forces \\(\alpha\_i = 0\\) unless \\(x\_i\\) lies on its margin line, so most weights vanish. Substituting into the decision rule gives
\\[
f(x) = \operatorname{sign}\Big( \sum\_i \alpha\_i y\_i\\, (x\_i \cdot x) + b \Big).\\]
The classifier depends on the data only through dot products between the new point and the support vectors. This is what makes the kernel trick possible, and it fixes the testing cost at one dot product per support vector.

When classes overlap, a **soft margin** adds a slack \\(\xi\_i \ge 0\\) to each constraint and penalizes the total slack with a constant \\(C\\). The trade-off between margin width and training error is set by \\(C\\), and the support-vector structure is unchanged.

### Multi-Class Decisions

An SVM is binary, so two strategies extend it. In **one-versus-all**, one classifier per class separates that class from the rest, and the class with the largest decision value \\(w \cdot x + b\\) wins. In **one-versus-one**, one classifier is trained per pair of classes, giving \\(\binom{4}{2} = 6\\) classifiers for four classes, and each votes. One-versus-all needs fewer classifiers and is the common choice. Neither is fully satisfying, because the classifiers are trained without reference to one another.

## Kernels

### Lifting the Data

Many datasets cannot be separated by a line. In one dimension, put positive points at both ends of an axis and negative points in the middle. No threshold separates them. Map each point \\(x\\) to \\((x, x^2)\\), however, and the points lie on a parabola, where the horizontal line \\(y = 2.5\\) separates them.

![One-dimensional data lifted to the plane by x to (x, x squared)](figures/cv13-kernel-lifting.png)

*Figure: left, the points on a line, with no threshold that separates the classes. Right, the same points mapped to \\((x, x^2)\\), where the line \\(y = 2.5\\) separates them. A linear boundary in the lifted space is a nonlinear boundary in the original one.*

A classic two-dimensional case has one class at the centre and the other around it. Mapping each point to \\((x\_1, x\_2, x\_1^2 + x\_2^2)\\) makes them separable by a horizontal plane, because the circular boundary becomes a level set of the third coordinate.

### The Kernel Trick

The linear classifier uses only dot products. If the inputs are mapped by \\(\phi\\), each dot product becomes \\(\phi(x\_i)^{T} \phi(x\_j)\\). The **kernel** \\(K(x\_i, x\_j) = \phi(x\_i)^{T} \phi(x\_j)\\) is the dot product in the lifted space, and the SVM simply replaces \\(x\_i \cdot x\\) with \\(K(x\_i, x)\\). The map \\(\phi\\) is never computed. A kernel is a similarity: large when two inputs are alike. A function is a valid kernel if it is a dot product in some, possibly infinite-dimensional, space.

For example, take \\(K(x, y) = (1 + x \cdot y)^2\\) in two dimensions. Expanding the square gives
\\[
K(x, y) = 1 + 2 x\_1 y\_1 + 2 x\_2 y\_2 + x\_1^2 y\_1^2 + 2 x\_1 x\_2 y\_1 y\_2 + x\_2^2 y\_2^2,\\]
which is the dot product of the six-dimensional vector \\(\phi(x) = (1, \sqrt{2}\\, x\_1, \sqrt{2}\\, x\_2, x\_1^2, \sqrt{2}\\, x\_1 x\_2, x\_2^2)\\). The classifier evaluates \\(K\\) directly, at the cost of one two-dimensional dot product and a square. The saving grows rapidly with the degree and the input dimension.

### Common Kernels

The **linear kernel** \\(K(x\_i, x\_j) = x\_i \cdot x\_j\\) performs no lifting. It suits descriptors that are already high-dimensional, such as HOG vectors.

The **Gaussian kernel** \\(K(x\_i, x\_j) = \exp(-\lVert x\_i - x\_j \rVert^2 / 2\sigma^2)\\) falls off like a bump as the two inputs separate. Its feature space is infinite-dimensional, and the reason is a short calculation. Take \\(\sigma^2 = 1\\) and expand \\(\lVert x\_i - x\_j \rVert^2 = \lVert x\_i \rVert^2 + \lVert x\_j \rVert^2 - 2\\, x\_i \cdot x\_j\\). Then
\\[
K(x\_i, x\_j) = e^{-\lVert x\_i \rVert^2 / 2}\\, e^{-\lVert x\_j \rVert^2 / 2}\\, e^{x\_i \cdot x\_j},\\]
and \\(e^{x\_i \cdot x\_j} = \sum\_{k=0}^{\infty} (x\_i \cdot x\_j)^k / k!\\). Each term is a dot product of monomial features of degree \\(k\\), and the two outer factors depend on one input each, so they can be absorbed into the feature map. The kernel is a dot product in an infinite-dimensional space, and its boundary can bend smoothly around clusters of support vectors.

The **histogram intersection kernel** suits histograms of visual words. For normalized histograms, \\(K(h\_i, h\_j) = \sum\_b \min(h\_i(b), h\_j(b))\\). If \\(h\_i = (0.5, 0.25, 0.25, 0)\\) and \\(h\_j = (0.25, 0.25, 0.5, 0)\\), the minima are \\(0.25, 0.25, 0.25, 0\\), so \\(K = 0.75\\). Identical histograms give 1, and an empty bin contributes nothing. Euclidean distance is a poor comparison for histograms, and the intersection measures their overlap directly.

### Cost

The kernel matrix has \\(n^2\\) entries for \\(n\\) training examples, and about half are distinct because the matrix is symmetric. For 10,000 examples the full matrix has \\(10^8\\) entries, about 800 megabytes in double precision. Training is therefore the bottleneck for large problems. Testing is cheap, since only the support vectors enter the sum, and their number is usually a modest fraction of the training set.

### Two Applications

The standard pedestrian detector combined a HOG descriptor with a linear SVM. Each window is divided into cells, an orientation histogram is computed per cell, and the histograms are stacked. The classifier is trained on positive windows around people and negative windows elsewhere, then slid over the image. It treats each frame independently, so it has no memory of earlier frames. Its typical failures are false alarms and people against dark backgrounds, where the lack of gradients leaves little to describe.

A second application is gender classification from faces. Each face was aligned and reduced to 21 by 12 pixels, a vector of 252 numbers. Among a nearest-neighbour rule, a Fisher linear discriminant and an SVM with a Gaussian kernel, the kernel SVM had the lowest error, about 3.4 percent. Its support vectors were the hard face images near the boundary. The SVM outperformed every human subject in the study, although humans did much better on high-resolution faces. The training set was unbalanced, which is a weakness of that study.

## Bags of Visual Words

### Codebooks and Histograms

The bag-of-words approach began with text retrieval, where a document is represented by counts of its words and their order is ignored. The visual version has three steps. First, detect interest points or sample patches and describe each with a local descriptor such as SIFT. Second, cluster all descriptors from the training images, for example with k-means, and call each cluster centre a **visual word**. The set of centres is the **codebook**. Third, assign each descriptor of an image to its nearest codeword and count the occurrences. The count vector is the image's **bag of visual words**.

The codebook size is a design choice. A small codebook gives coarse histograms that confuse different objects, and a large one gives sparse histograms that are noisy and costly to compare. The bag ignores spatial layout. This makes it tolerant of clutter and deformation, but it cannot use the geometry of the object.

### Comparing Histograms

Normalizing each histogram to sum to one makes comparisons independent of image size. The usual similarity is the cosine of the angle between the count vectors, the dot product divided by the product of the lengths. The cosine divides by the lengths, so it gives the same answer whatever scale is applied first.

**Worked example.** Let the database histogram be \\(d = (1, 8, 1, 4)\\) and the query \\(q = (5, 1, 1, 0)\\). Then \\(d \cdot q = 5 + 8 + 1 + 0 = 14\\), \\(\lVert d \rVert = \sqrt{82} \approx 9.06\\) and \\(\lVert q \rVert = \sqrt{27} \approx 5.20\\), so the cosine similarity is \\(14 / (9.06 \times 5.20) \approx 0.30\\). The low value reflects that the two histograms put their mass on different words.

### Inverted Files

Comparing a query with every database histogram takes time linear in the database size. The **inverted file** indexes the other way. For each visual word it stores the list of images containing that word, just as a book index lists pages. A query looks up each of its words, collects the image lists, and counts shared words per image.

**Worked example.** Suppose word A appears in images 1 and 3, B in image 2, C in images 1, 2 and 4, D in images 3 and 4, and E in image 4. A query contains A, C, D and E. The lookups return the lists \\((1, 3)\\), \\((1, 2, 4)\\), \\((3, 4)\\) and \\((4)\\). Image 1 is hit twice, image 2 once, image 3 twice and image 4 three times. Image 4 is the best match.

The cost of a query is set by the lengths of the lists for the query's words, not by the database size. Very common words carry little information, and they are usually down-weighted by the term-frequency and inverse-document-frequency weighting borrowed from text retrieval.

### Classification

Bags of visual words also support classification. Train a linear SVM or a kernel SVM, such as one with the histogram intersection kernel, on the histograms of labelled images. An early study of this kind used a linear SVM on bag-of-words vectors for the Caltech 101 dataset, one of the first collections with enough categories to test such methods. Per-class accuracies for the categories shown, which included faces, airplanes, cars and motorbikes, were near 90 to 96 percent, and the correct class was almost always ranked first. The method knows nothing about parts or their arrangement. It knows which local appearances occur and how often, and for many categories that is enough.

## Summary

- Minimal risk weights each error by its cost, so costs can override posterior probabilities. The boundary is where the weighted risks are equal.
- Generative models must describe whole classes, which is costly in high dimensions. Discriminative models describe the boundary and can select features.
- Sliding-window detection labels every window at every scale, so the descriptor and classifier must be fast.
- Nearest neighbours partition the space into Voronoi cells. The k-NN vote adds robustness, and an odd k avoids ties.
- Boosting reweights the samples so each weak learner targets the previous errors. After each round, the previous learner has weighted error exactly one half.
- The integral image gives any rectangle sum in four lookups, and a cascade rejects most windows in its early stages.
- The maximum-margin separator is determined by its support vectors, and the margin is \\(2/\lVert w \rVert\\). The problem is convex, and its dual uses only dot products.
- A kernel is a dot product in a lifted space. The Gaussian kernel corresponds to an infinite-dimensional feature map.
- Bags of visual words count quantized local descriptors. Cosine similarity and inverted files make retrieval fast, and an SVM on the histograms gives a strong classifier.

## See Also

- [Descriptors, Matching and Robust Fitting](08-descriptors-matching-and-robust-fitting.md): the interest points and SIFT-style descriptors that the window and bag-of-words methods build on.
- [Generative Classifiers, PCA and Appearance Models](12-generative-classifiers-pca-and-appearance.md): the generative counterpart, with Bayes rule and Gaussian class models.
- [Video Analysis, Activity and Hidden Markov Models](14-video-analysis-activity-and-hmms.md): the extension of bag-of-words ideas to space-time features, and sequence models for activity.
