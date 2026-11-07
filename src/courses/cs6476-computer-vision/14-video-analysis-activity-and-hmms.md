# Video Analysis, Activity and Hidden Markov Models

A video is a three-dimensional signal, two spatial axes and time, and many of the tools of image analysis extend to it directly. This chapter covers the basic tasks of video analysis: separating moving things from a static background, using motion to recover depth, and describing simple actions by how pixels change. It then turns to sequence models. Hidden Markov models describe time series whose states cannot be observed, and they supply the classic method for recognizing gestures and other actions from trajectories.

## Video as a Volume

A grey-level video is a function \\(I(x, y, t)\\) of two spatial coordinates and time. Stacking the frames gives a volume, and many two-dimensional operators, such as smoothing or differencing, can be applied along the time axis as well. The central goal of video analysis is to find the independently moving entities, objects or people, so that their activity can be labelled. The first step is to separate what moves from what does not.

## Background Subtraction

### The Basic Method

The simplest case is a static camera. If nothing in the scene changes, nothing moves, and the moving objects can be found by comparing each frame with a model of the background. The basic algorithm has three steps. Estimate a background image \\(B(x, y, t)\\). Compute the absolute difference \\(\lvert I(x, y, t) - B(x, y, t) \rvert\\). Threshold the difference, so that pixels above a threshold form the foreground mask. The absolute value is needed because a moving object may be brighter or darker than the background it covers.

Typical uses include traffic counting, action recognition and human-computer interaction. For a moving camera, the image can first be warped to a stationary view, and then the same procedure applies.

### Frame Differencing

The simplest background is the previous frame, so the foreground is \\(\lvert I(x, y, t) - I(x, y, t-1) \rvert\\) above a threshold. This is not really background subtraction, and its results depend heavily on how objects move. On a street scene with a car and a white van moving forward, thresholds of 25, 50 and 100 were compared, and a threshold between 50 and 100 gave the cleanest result for that illumination.

The method has a characteristic failure. A large region of constant intensity, such as the white roof of the van, does not change as it moves, so the middle of the van appears as a hole in the mask. Frame differencing is therefore sometimes good and usually not.

### Running Mean and Median

A better background is an average over the last \\(n\\) frames, \\(B(x, y, t) = \frac{1}{n} \sum\_{k=1}^{n} I(x, y, t-k)\\). The average can be updated without re-summing: when a new frame arrives, the sum gains \\(I\_t\\) and loses the oldest frame, so \\(B\_t = B\_{t-1} + (I\_t - I\_{t-n})/n\\). The mean is sensitive to outliers, however. A passing vehicle pulls the average toward its own brightness, and a longer window does not solve the problem. With \\(n = 10\\), the white van blends into the background and the mask shows smeared extensions of the cars.

The underlying model is that the background is a nearly constant value with small variation, plus occasional spikes. The remedy for spikes is the median. For each pixel, the background is the median of its last \\(n\\) values. The median is the \\(\tfrac{n+1}{2}\\)-th smallest value, so it stays at the background value as long as fewer than half of the window's frames are outliers. Precisely, with \\(n\\) odd, the median is unchanged while the number of outlier frames is at most \\((n-1)/2\\).

**Example (median of a passing car).** A road pixel has values near 57. A white car passing over it produces 112, 119 and 194 in three consecutive frames. The figure below shows a sequence of this kind over twenty frames, with a nine-frame window. At frame 14 the window holds \\(58, 56, 57, 55, 58, 57, 112, 119, 194\\). Sorted, these are \\(55, 56, 57, 57, 58, 58, 112, 119, 194\\), and the fifth value, the median, is 58. The mean of the same window is \\(766/9 \approx 85.1\\), which is pulled far from the road.

![Pixel values with running mean and running median over a nine-frame window](figures/cv14-median-vs-mean.png)

*Figure: the grey points are the pixel values of an illustrative sequence, with a three-frame car passage shaded. The orange curve is the mean of the last nine frames, which rises when the car enters the window and stays high for nine frames after it leaves. The blue curve is the median, which stays at the road value throughout because the spikes are fewer than half the window.*

The median costs more than the mean. An unbounded running mean needs one value per pixel and a count, since \\(\bar I\_t = \frac{t-1}{t} \bar I\_{t-1} + \frac{1}{t} I\_t\\). A median needs all \\(n\\) values of every pixel and a sort. The window length must also be long enough that the background dominates it: a stationary background needs enough frames to be seen, and a short window keeps part of the car in the background estimate.

In a campus sequence, the median background removes walking people, while people who stay in one place for the whole sequence remain in the background. A parked car thus becomes background once it stays still, which is often the desired behaviour, because it need not be tracked as a moving object.

Background subtraction is easy to implement and fast enough for real time, and the background adapts to change. Its disadvantages are that frame differencing depends strongly on motion, that a median background needs much memory, and that thresholds must be set by hand.

### Multi-Modal Backgrounds

Some background pixels take several values. Water is usually dark but shows bright specular glints. A door may look bright when lit by the hall light and dark when open. Foliage shows leaves of different colours. Such a pixel flickers between values, and no single average or median describes it.

The remedy is an **adaptive mixture of Gaussians** for each pixel. The density of the pixel value is
\\[
p(I) = \sum\_{k=1}^{K} w\_k\\, \mathcal{N}(I;\\, \mu\_k, \sigma\_k^2),\\]
with weights \\(w\_k\\) that sum to one. A new value that matches one of the high-weight components, typically one lying within about 2.5 standard deviations of its mean, is background. A value that matches none is treated as a new object, and it may be held for a while to see whether it becomes background. The parameters are updated online as frames arrive, so the model follows slow changes in the scene.

### Background from Depth

Cameras such as the Microsoft Kinect return a depth channel \\(D\\) as well as colour. The geometry of a fixed background does not change, although lights and shadows do. Background subtraction on \\(D\\) is therefore robust to lighting changes, and it is a powerful way to separate people from furniture and walls.

## Parallax and Epipolar Plane Images

### Motion Parallax

Suppose the camera moves sideways while it views a static scene. Objects at different depths then move at different rates across the image. This is motion parallax, and it encodes depth. The derivation is short. Take a pinhole camera with focal length \\(f\\) that moves along the \\(X\\) axis with speed \\(v\\). A static point at lateral position \\(X\\) and depth \\(Z\\) appears at image coordinate
\\[
x(t) = \frac{f(X - vt)}{Z}.\\]
Differentiating gives the image velocity
\\[
\frac{dx}{dt} = -\frac{f v}{Z}.\\]
The image speed is inversely proportional to depth. Nearby points sweep quickly across the image, distant points barely move, and a point at infinity does not move at all.

### Constructing Epipolar Plane Images

An **epipolar plane image** (EPI) makes this visible. Capture a sequence while the camera moves sideways, and stack the frames in time to form the volume \\((x, y, t)\\). Fix one row \\(y\\) and display the slice with \\(x\\) horizontal and \\(t\\) vertical. Each scene point traces a straight streak through this slice, with slope \\(dx/dt = -fv/Z\\). The streaks therefore carry depth: a shallow streak belongs to a near object, a steep streak to a far one, and a vertical streak to a point at infinity. Streaks of different slope are easy to separate, and the objects they belong to can be pulled out by grouping streaks of similar slope.

![Synthetic epipolar plane image with streaks of different slope, and streak speed against depth](figures/cv14-epi-slice.png)

*Figure: left, an epipolar plane image with time running downward. Each streak is one scene point, and its slope sets its depth: the near point is the flattest streak, and the far points are nearly vertical. Right, the streak speed \\(fv/Z\\) as a function of depth, with the four streaks marked. Speed falls off as \\(1/Z\\), so the nearest object moves most in the image.*

A static camera gives a different slice of the same kind. Consider people walking past a fixed camera, and take an \\((x, t)\\) slice at a fixed height. The top of the image does not change, so its pixel values are constant over time and form vertical lines. A slice at head height shows diagonal lines, because the head moves steadily through the slice. A slice at foot height shows a braided pattern, produced by the alternating motion of the legs. The braid pattern has been used to recognize individual walkers from a small set of samples. The study that introduced the braid pattern is not identified here, so no citation is given.

## Motion Energy and Motion History

### Templates for Simple Actions

Simple actions can be described without tracking the body, by summarizing where and when motion happens. Two images do this. The **motion energy image** (MEI) marks every pixel that moved within a time window. The **motion history image** (MHI) records how recently each pixel moved, so that brightness fades with age.

Let \\(\tau\\) be the length of the window in frames, and let a moving pixel be one whose value changes between frames, detected by frame differencing or background subtraction. The MHI obeys a recursion that needs only the previous MHI:

1. For each new frame, decide which pixels are moving.
2. If a pixel is moving, set \\(H\_\tau(x, y, t) = \tau\\).
3. Otherwise, set \\(H\_\tau(x, y, t) = \max\big(H\_\tau(x, y, t-1) - 1,\ 0\big)\big)\\).

Old frames do not need to be stored. The MEI is the binary image \\(E\_\tau = 1\\) wherever \\(H\_\tau > 0\\), and zero elsewhere. The recursion assumes a static camera. A moving camera must have its motion compensated first.

The recursion has a simple consequence. If a pixel last moved \\(k\\) frames ago, with \\(k < \tau\\), its MHI value is \\(\tau - k\\), and once \\(k \ge \tau\\) it is zero. Brightness therefore decreases linearly with age. With \\(\tau = 30\\), a pixel that moved 15 frames ago has value 15, and a pixel that just moved has value 30. With \\(\tau = 15\\) the same pixel would be zero, and it would drop out of the motion window.

The choice of \\(\tau\\) sets the time scale. At 30 frames per second, \\(\tau = 30\\) covers one second, which suits a slow sit-down that takes about a second. A quick gesture lasting a third of a second needs \\(\tau\\) near 10.

### Several Windows from One

A shorter window can be obtained from a longer one without recomputation. For \\(\tau' < \tau\\),
\\[
H\_{\tau'}(x, y, t) = \max\big(H\_\tau(x, y, t) - (\tau - \tau'),\ 0\big).\\]
To see why, let the last motion be \\(k\\) frames ago. If \\(k < \tau\\), then \\(H\_\tau = \tau - k\\), and the right-hand side is \\(\max(\tau' - k, 0)\\), which is the value of a window of length \\(\tau'\\). If \\(k \ge \tau\\), then \\(H\_\tau = 0\\), and \\(\tau' - k < 0\\), so both sides are zero. For example, subtracting 10 from a \\(\tau = 30\\) MHI and clipping at zero gives the \\(\tau = 20\\) MHI. Only the longest window needs to be kept.

![Motion history and motion energy for a bar moving right, with the values of one pixel for three windows](figures/cv14-motion-history.png)

*Figure: panel (a) is the MHI of a one-dimensional bar moving right, with \\(\tau = 30\\), after 40 frames. Brighter pixels moved more recently, so the bright end is the bar's most recent position and the grey tail is its wake. Panel (b) is the MEI, a binary band covering everything swept in the last 30 frames. Panel (c) shows one pixel's value against the frames since it last moved, for \\(\tau = 30\\), \\(\tau = 15\\) and the derived \\(\tau' = 20\\). Panel (d) shows the MEI of the same pixel, which is one until the window expires.*

### Why Both Templates

The MEI covers the whole moving region, and it is not redundant with the MHI, because the MHI weights recent motion more heavily. The two can disambiguate actions with similar silhouettes. Two binary MEIs of raised arms can look nearly identical, but their MHIs differ. In one, the arms move upward and the recent motion is at the top of the body. In the other, recent motion appears at both the top and the bottom. The exact direction of motion in the second case cannot be recovered from the description, but the difference between the two MHIs is what separates the actions.

Together the MEI and the MHI are called a **temporal template** for the action. A template is computed for each training sequence, and a new sequence is classified by matching its template against the stored ones.

## Image Moments and Hu Invariants

A template is a grey image, and its shape has to be summarized by a fixed number of features before a classifier can use it. Image moments do this. For an image \\(I(x, y)\\), the moment of order \\((i, j)\\) is
\\[
M\_{ij} = \sum\_x \sum\_y x^{i} y^{j}\\, I(x, y).\\]
Only nonzero pixels contribute. For a binary image, \\(M\_{00}\\) is the area. For a grey image, each pixel is weighted by its intensity, as mass is weighted in a moment of inertia. The centroid is \\(\bar{x} = M\_{10}/M\_{00}\\) and \\(\bar{y} = M\_{01}/M\_{00}\\).

Raw moments depend on position, so the moments about the centroid are used instead:
\\[
\mu\_{pq} = \sum\_x \sum\_y (x - \bar{x})^{p} (y - \bar{y})^{q}\\, I(x, y).\\]
These are translation invariant. If the image is shifted by \\((a, b)\\), the centroid shifts by the same amount, and every term \\(x - \bar{x}\\) is unchanged, so every \\(\mu\_{pq}\\) is unchanged.

Scale is handled by normalization. Scaling the coordinates of a shape by \\(s\\) multiplies \\(\mu\_{pq}\\) by \\(s^{p+q+2}\\), and it multiplies \\(\mu\_{00}\\) by \\(s^{2}\\). The normalized central moments
\\[
\eta\_{pq} = \frac{\mu\_{pq}}{\mu\_{00}^{(p+q+2)/2}}\\]
therefore do not change under scaling. Scale matters here because a performer can stand closer to or farther from the camera. Rotation is not needed in this application, since people do not perform the exercises at an angle.

Hu constructed seven combinations of these moments that are invariant to translation, scale and rotation. The first two are
\\[
h\_1 = \eta\_{20} + \eta\_{02}, \qquad h\_2 = (\eta\_{20} - \eta\_{02})^{2} + 4\\,\eta\_{11}^{2}.\\]
An unnormalized version, \\(\mu\_{20} + \mu\_{02}\\), is translation invariant but not scale invariant, so the normalized \\(\eta\\) form is used here. The remaining five invariants are longer polynomials in the \\(\eta\\), and they are normally computed by a library rather than by hand. Applied to the MEI, which is binary, and to the MHI, which is grey, the seven features give a 14-number description of each action.

## Classifying Actions

### A Generative Model per Action

Recognition from these 14-number vectors can be generative. For each action class, fit one Gaussian with a diagonal covariance matrix. The diagonal form needs far fewer examples than a full covariance, which matters when examples are scarce. The likelihood of a new vector \\(x\\) under class \\(\omega\\) is
\\[
p(x \mid \omega) = \prod\_{d=1}^{14} \frac{1}{\sqrt{2\pi\sigma\_{\omega d}^{2}}} \exp\Big(-\frac{(x\_d - \mu\_{\omega d})^{2}}{2\sigma\_{\omega d}^{2}}\Big).\\]
The class is chosen by Bayes rule, \\(\hat\omega = \arg\max\_\omega P(\omega)\\, p(x \mid \omega)\\). Without priors, the maximum-likelihood class is chosen. With too few examples to estimate densities, nearest neighbour is used instead.

The algorithm is short. For each training action, compute the MEI and the MHI and their seven Hu moments. Fit a diagonal Gaussian per class. For a new sequence, compute its 14-number vector, evaluate the likelihood under each class, and report the class with the largest prior-weighted likelihood.

The generative choice was made for two reasons. Discriminative methods were less common at the time. A generative model can also accept a new category by building only that category's model, without retraining the others. Discriminative methods would likely improve accuracy, but they would need to be retrained as categories are added.

The method has a limitation. The global descriptor needs the whole action, so recognition happens only after the action ends. Online recognition during the action is harder, and most early work did not address it.

### Applications

One application was an aerobics system. It led a user through a routine, watched the user's movements, and recognized which move was being performed. The accompanying music was driven by MIDI, so its tempo could be set slightly faster than the user was moving, to encourage the pace.

A second was an interactive play space for children, in which virtual characters taught four moves and followed the child's own moves when the music changed. The system used temporal templates together with other methods, and training on two people generalized to other children. A design lesson stood out. The character spoke only when the system was confident, but it acted all the time. Users attribute intentions to characters, so a wrong spoken comment, such as praising a spin when the child was flapping, makes the character look foolish.

## Activities and Their Levels

The vocabulary of activity recognition is not standard, so it helps to fix terms. An **event** is a single moment, such as a door closing or a sudden change in the image. A **movement**, also called an **action**, is an atomic pattern such as sitting down or waving, which can be treated as a trajectory in some feature space, either of body joints or of appearance. An **activity** is a composition of actions, or several actions at once, usually involving a group of people.
Two families of method exist. In a **model-based** approach, a low-level process detects actions from the pose or appearance of the body, probabilistically and with noise. A structural model says how the actions relate, and the activity is recognized by comparing the detected actions with that structure. In a **whole-pattern** approach, the activity is treated as one space-time pattern. No bodies are tracked, and a classifier is trained on the overall motion. Low-level actions are easy to collect examples of, so ordinary classifiers suffice for them. Whole activities are harder to gather in quantity, and large datasets are changing this.

The central difficulty is uncertainty. Low-level detections are noisy, descriptions vary between people, and tracking who is who among several people is hard under occlusion. Recognition is easy when training and test data come from the same camera and place, and much harder when they do not.

A still photograph of a person holding a flute can be labelled "playing the flute", but that is recognition of a pose in context together with recognition of the object, not activity recognition in the video sense. The extension of bag-of-words to space-time interest points applies the same pipeline as in the previous chapter, with spatio-temporal patches as the local features, and [the chapter on bags of visual words](13-discriminative-classifiers-and-visual-words.md) describes the pipeline. This chapter moves instead to representations that treat motion as a sequence.

## Hidden Markov Models

### Time Series and Their Questions

A time series is a sequence of measurements in time. An audio spectrogram, a stock index or the trajectory of a hand are all time series. Four questions are commonly asked of one. Which class does this series belong to? This is classification. What will come next? This is prediction. Does this series look normal? This is outlier detection. What are the phases inside it? This is segmentation. For a video of a hand, the question is usually which gesture or action is happening.

Learning means building a model from many example sequences. Inference means deciding, from a set of models, which one most likely generated an observed sequence. Hidden Markov models support both.

### Markov Chains

A Markov chain is a sequence of states \\(q\_1, q\_2, \dots\\) taking values in a finite set \\(S\_1, \dots, S\_N\\). Its defining property is that the next state depends only on the current one:
\\[
P(q\_{t+1} = S\_j \mid q\_t = S\_i, q\_{t-1}, \dots) = P(q\_{t+1} = S\_j \mid q\_t = S\_i) = a\_{ij}.\\]
A first-order chain is specified by the transition matrix \\(A = (a\_{ij})\\) and an initial distribution \\(\pi\_i = P(q\_1 = S\_i)\\).

As a running example, take a weather model with three states, sunny, rainy and snowy. Each row below gives tomorrow's probabilities given today's state.

| Today | Sunny | Rainy | Snowy |
|---|---|---|---|
| Sunny | 0.80 | 0.15 | 0.05 |
| Rainy | 0.38 | 0.60 | 0.02 |
| Snowy | 0.75 | 0.05 | 0.20 |

The initial distribution is sunny 0.70, rainy 0.25 and snowy 0.05. Each row sums to one, as it must. The probability of a particular state sequence is the initial probability times the transition probabilities along the path:
\\[
P(Q) = \pi\_{q\_1}\\, a\_{q\_1 q\_2}\\, a\_{q\_2 q\_3} \cdots a\_{q\_{T-1} q\_T}.\\]
For the sequence sunny, rainy, rainy, rainy, snowy, snowy, the transitions are sunny to rainy (0.15), rainy to rainy (0.60) twice, rainy to snowy (0.02) and snowy to snowy (0.20). The probability is
\\[
P = 0.70 \times 0.15 \times 0.60 \times 0.60 \times 0.02 \times 0.20 = 0.0001512.\\]
Products of many probabilities become very small, so implementations usually work with logarithms, turning products into sums.

### Hidden States and Emissions

In a hidden Markov model the state is not observed. What is observed is an output, or emission, whose distribution depends only on the current hidden state. In the weather example, the observations might be the clothing a person wears on a given day: coat, umbrella or bathing suit. The model is then the triple \\(\lambda = (A, B, \pi)\\), where \\(B\\) holds the emission probabilities \\(b\_j(k) = P(\text{observe } v\_k \mid q\_t = S\_j)\\). For a continuous observation, \\(B\\) is a density for each state, such as one Gaussian per state.

Because the states are hidden, the question changes. The probability of a state sequence is no longer what is needed. Instead, we need the probability of the observation sequence \\(O = (o\_1, \dots, o\_T)\\), summed over all hidden paths:
\\[
P(O \mid \lambda) = \sum\_{Q} P(O \mid Q, \lambda)\\, P(Q \mid \lambda).\\]
Given the states, the observations are independent, so \\(P(O \mid Q, \lambda) = \prod\_{t} b\_{q\_t}(o\_t)\\).

This is what makes the model useful for classification. Some pairs of classes can be told apart from single observations. Others, such as two cities with similar clothing statistics, need the sequence, because the pattern of one observation following another carries the class information. Each class gets its own model, and a new sequence is assigned to the model with the highest likelihood.

### The Three Problems

Given a model, three computational problems arise. The **evaluation** problem asks for \\(P(O \mid \lambda)\\), which is the quantity used to choose among models at run time. The **decoding** problem asks for the single most likely state sequence, which matters when the states have meaning, as in genomic applications. The standard algorithm is the Viterbi algorithm. The **learning** problem asks for the parameters \\(\lambda\\) that maximize the likelihood of training sequences. The standard solution is the Baum-Welch algorithm, an instance of expectation maximization.

### Evaluation and the Forward Algorithm

The naive evaluation sums over all state sequences. With \\(N\\) states and \\(T\\) time steps there are \\(N^{T}\\) paths, and each costs about \\(T\\) multiplications. The total cost of about \\(T N^{T}\\) is hopeless for any realistic sequence length.

The forward algorithm exploits the Markov property. Define the **forward variable** \\(\alpha\_t(i) = P(o\_1, \dots, o\_t, q\_t = S\_i \mid \lambda)\\). It is computed by the recursion
\\[
\alpha\_1(i) = \pi\_i\\, b\_i(o\_1), \qquad \alpha\_{t+1}(j) = \Big[\sum\_{i=1}^{N} \alpha\_t(i)\\, a\_{ij}\Big]\\, b\_j(o\_{t+1}),\\]
and the likelihood is \\(P(O \mid \lambda) = \sum\_{i=1}^{N} \alpha\_T(i)\\). The justification of the recursion is that all paths entering state \\(j\\) at time \\(t+1\\) come from mutually exclusive previous states, so their probabilities add. The paths can therefore share their work. The cost is about \\(N^{2} T\\) operations, against \\(T N^{T}\\) for the naive sum. Once the parameters of a trained model are known, the forward algorithm alone gives the likelihood of a new sequence, so the best-matching model can be chosen.

**Worked example.** The emission values of the original weather example could not be fully recovered, so the numbers below are illustrative values chosen for this example. Let the observation alphabet be coat, umbrella and bathing suit, with
\\[
b\_{\text{sunny}} = (0.1,\ 0.1,\ 0.8), \qquad b\_{\text{rainy}} = (0.2,\ 0.7,\ 0.1), \qquad b\_{\text{snowy}} = (0.7,\ 0.2,\ 0.1),\\]
and let the observed sequence be coat, umbrella, bathing suit. Using the initial distribution and transition matrix above, the forward recursion gives the following values.

At \\(t = 1\\), the coat observation gives \\(\alpha\_1 = (0.7 \times 0.1,\ 0.25 \times 0.2,\ 0.05 \times 0.7) = (0.070,\ 0.050,\ 0.035)\\).

At \\(t = 2\\), the umbrella observation gives the sums \\(0.07 \times 0.80 + 0.05 \times 0.38 + 0.035 \times 0.75 = 0.10125\\) for sunny, \\(0.07 \times 0.15 + 0.05 \times 0.60 + 0.035 \times 0.05 = 0.04225\\) for rainy, and \\(0.07 \times 0.05 + 0.05 \times 0.02 + 0.035 \times 0.20 = 0.0115\\) for snowy. Multiplying by the emission probabilities of umbrella, 0.1, 0.7 and 0.2, gives \\(\alpha\_2 = (0.010125,\ 0.029575,\ 0.0023)\\).

At \\(t = 3\\), the bathing suit observation gives the sums \\(0.010125 \times 0.80 + 0.029575 \times 0.38 + 0.0023 \times 0.75 = 0.0210635\\) for sunny, \\(0.01937875\\) for rainy and \\(0.00155775\\) for snowy. Multiplying by the emissions 0.8, 0.1 and 0.1 gives \\(\alpha\_3 = (0.0168508,\ 0.0019379,\ 0.00015578)\\).

Summing the last row gives \\(P(O \mid \lambda) = 0.0168508 + 0.0019379 + 0.0001558 = 0.0189445\\). The same value follows from summing the joint probability over all \\(3^{3} = 27\\) hidden paths, which confirms the recursion. The figure shows the trellis.

![Forward variables for the three-day weather example with illustrative emissions](figures/cv14-hmm-trellis.png)

*Figure: the forward trellis, with one column per day and one row per hidden state. Each circle holds \\(\alpha\_t(i)\\), the probability of the first \\(t\\) observations and of being in state \\(i\\) at time \\(t\\). The grey lines are all the transitions. Each value in a column is built from the three values in the column before it, and the three values in the last column sum to the likelihood of the sequence.*

For the all-sunny path, the joint probability has a closed form: \\(P(O, \text{all sunny} \mid \lambda) = \pi\_{\text{sunny}}\\, a\_{\text{sunny,sunny}}^{2} \prod\_{t=1}^{3} b\_{\text{sunny}}(o\_t) = 0.7 \times 0.8^{2} \times 0.1 \times 0.1 \times 0.8 = 0.003584\\). This is one of the 27 terms summed in the evaluation, and it is small because a sunny state rarely produces an umbrella or a coat.

### The Backward Algorithm and Posterior Probabilities

The **backward variable** \\(\beta\_t(i)\\) is the probability of the observations after time \\(t\\), given that the state at time \\(t\\) is \\(S\_i\\). It starts at \\(\beta\_T(i) = 1\\) and is computed backward by \\(\beta\_t(i) = \sum\_j a\_{ij}\\, b\_j(o\_{t+1})\\, \beta\_{t+1}(j)\\). The posterior probability of being in state \\(i\\) at time \\(t\\) is
\\[
\gamma\_t(i) = P(q\_t = S\_i \mid O, \lambda) = \frac{\alpha\_t(i)\\, \beta\_t(i)}{P(O \mid \lambda)},\\]
and the posterior probability of the transition from \\(i\\) at time \\(t\\) to \\(j\\) at time \\(t+1\\) is
\\[
\xi\_t(i, j) = \frac{\alpha\_t(i)\\, a\_{ij}\\, b\_j(o\_{t+1})\\, \beta\_{t+1}(j)}{P(O \mid \lambda)}.\\]
These two quantities are what learning needs.

### Decoding with Viterbi

For decoding, replace the sum over previous states with a maximum. Define \\(\delta\_t(j)\\) as the largest probability of any single path that ends in state \\(j\\) at time \\(t\\) and explains the first \\(t\\) observations. Then \\(\delta\_1(i) = \pi\_i b\_i(o\_1)\\) and \\(\delta\_{t+1}(j) = \max\_i \delta\_t(i)\\, a\_{ij}\\, b\_j(o\_{t+1})\\). Keeping track of the maximizing predecessor at each step allows the best path to be traced back from the largest value at time \\(T\\).

### Learning with Baum-Welch

Learning adjusts \\(A\\), \\(B\\) and \\(\pi\\) to increase the likelihood of the training sequences. The Baum-Welch algorithm is expectation maximization applied to this problem, and it alternates two steps.

In the **E step**, run the forward and backward recursions with the current parameters to compute \\(\gamma\_t(i)\\) and \\(\xi\_t(i, j)\\). These are the expected numbers of times each state is visited and each transition is used.

In the **M step**, re-estimate the parameters from these expected counts:
\\[
a\_{ij} = \frac{\sum\_{t=1}^{T-1} \xi\_t(i, j)}{\sum\_{t=1}^{T-1} \gamma\_t(i)}, \qquad
b\_j(k) = \frac{\sum\_{t:\\, o\_t = v\_k} \gamma\_t(j)}{\sum\_{t=1}^{T} \gamma\_t(j)}.\\]
The denominators are the expected number of times the state is visited, and the numerators are the expected number of transitions or of emissions of the symbol. The update is the familiar maximum-likelihood estimate, a frequency, computed with soft counts. If ten draws give seven black items and three red, the estimated probability of black is \\(0.7\\). The same logic, with expected counts, gives the transition probabilities. The E and M steps repeat until the likelihood converges, to a local maximum in general.

### HMMs in Practice

HMMs are generative models of time series with hidden states, and the forward-backward recursions both evaluate and train them. Their great success was in speech recognition, where low-level acoustic features were mapped to phonemes and then to words. They remain a common choice when the question is which of several classes produced an observed series. More complicated graphical models, such as conditional random fields, do better for segmenting long sequences, and that is a more specialized problem.

## Gesture Recognition with HMMs

### The Basic Scheme

Hidden Markov models were a common approach to gesture recognition from the mid-1990s. The usual scheme collects examples of each gesture, trains one model per gesture, and at run time computes the likelihood of the observed trajectory under each model. A gesture is reported when its likelihood exceeds a threshold. Interest declined when fixed sets of individual gestures stopped seeming like the real problem. It returned with human-robot interaction, where speech is hard to use in a noisy room and gestures can be used at a distance. A 2014 study is sometimes cited for this renewed interest, but its authors and details could not be identified reliably, so no citation is given here.

### A Worked Pipeline

One gesture study used a data glove that reports finger flexion together with the hand's global motion. It covered a fixed vocabulary of verbs and nouns, such as putting an object down, bringing it, or discarding it. Three kinds of input were used: hand configuration, palm orientation, and the trajectory of the hand over time. HMMs were chosen because they give a likelihood for a trajectory under each gesture, and such likelihoods combine naturally with other probabilistic sources. Discriminative methods are harder to combine in this way.

The trajectory was processed in three steps. The raw path in three dimensions was projected onto the plane in which the gesture lies best, found for example by principal component analysis, since most gestures are roughly planar. The projected contour was then converted to a **chain code**, a sequence of steps, each one of eight compass directions: north, northeast, east, southeast, south, southwest, west and northwest. The contour became a sequence of symbols.

Each gesture was modelled by a **left-to-right** hidden Markov model. In such a model, the states are visited in order and cannot be skipped, and each state can loop back to itself, so the gesture may linger in a state. A state for the step north-northeast emits north or northeast with high probability, and essentially never south. Gestures in the vocabulary were recognized with high accuracy, with one or two lower. The evaluation reported hits and misses on more than 100 examples of each gesture. It is good practice to report a confusion matrix as well, because some categories can be much more confusable than others, and a single overall rate hides that structure.

### Strengths and Limits

The strength of the approach is that it is a learning paradigm. Features are defined, annotated examples are collected, and the model is trained from the data. Training is somewhat slow, but recognition is fast, because the forward recursion is cheap. The method needs a reasonable amount of data, and it can need less than some discriminative methods.

Its weakness is that newer methods segment and label sequences better. If the training data include the true hidden states, the model is no longer hidden and reduces to a plain Markov chain with observed states. The method also captures regularities well only when they are clear. Harder problems need more careful feature selection and tuning, such as the number of states. When a problem is easy, most classifiers do well, and differences between methods show up only on hard problems. HMMs remain a sensible first approach to activity recognition and time series.

## Summary

- Background subtraction compares each frame with a model of the background. Frame differencing is simple but fragile, a running mean is pulled by outliers, and a running median resists spikes while the background dominates the window.
- A mixture of Gaussians per pixel models backgrounds with several stable values, such as water, doors and foliage.
- Under sideways camera motion, image velocity is \\(-fv/Z\\), so parallax encodes depth. In an epipolar plane image, the slope of each streak gives depth.
- The motion history image stores recency with a recursion over one previous image. Shorter windows follow from a longer one by subtracting a constant and clipping at zero.
- Hu invariants built from normalized central moments are translation, scale and rotation invariant. They summarize an MEI and an MHI as a 14-number vector.
- A diagonal Gaussian per action class, combined with Bayes rule, classifies these vectors. It needs the whole action, so it is not online.
- A Markov chain depends only on its current state. A hidden Markov model adds emissions that depend only on the hidden state.
- The forward algorithm computes the likelihood of a sequence in about \\(N^{2} T\\) operations, against \\(T N^{T}\\) for the naive sum over paths.
- Baum-Welch re-estimates the parameters from expected counts, by expectation maximization, and Viterbi finds the single most likely path.
- Gesture recognition trains one left-to-right HMM per gesture on chain-code symbols, and classifies a new trajectory by likelihood.

## See Also

- [Motion, Optical Flow and Feature Tracking](10-motion-optical-flow-and-feature-tracking.md): the motion fields and tracking methods that underlie the frame-to-frame changes used here.
- [Tracking as Inference: Kalman and Particle Filters](11-tracking-kalman-and-particle-filters.md): the sequential estimators that also model hidden states evolving through time.
- [Generative Classifiers, PCA and Appearance Models](12-generative-classifiers-pca-and-appearance.md): the generative classifiers that the Gaussian action models and the HMM likelihoods build on.
- [Discriminative Classifiers and Visual Words](13-discriminative-classifiers-and-visual-words.md): the bag-of-words pipeline that is extended to space-time features for video.
