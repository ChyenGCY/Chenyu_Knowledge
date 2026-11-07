# Tracking as Inference: Kalman and Particle Filters

Tracking follows a target through a sequence of images by predicting where it will be and then correcting that prediction with what the camera sees. This chapter treats tracking as Bayesian inference over a hidden state, in which a prediction step carries the belief forward in time and a correction step folds in each new measurement. With linear dynamics and Gaussian noise the belief stays Gaussian, and the recursion becomes the Kalman filter; when those assumptions fail, particle filters represent the belief with weighted samples. The chapter derives both, works the numbers through, and then applies them to contour, region and color trackers.

## Detection Versus Tracking

A detector asks "where is the target in this frame?" and searches the whole image. A tracker asks "where is the target now, given where it was?" It uses an estimate of the target's dynamics, such as its velocity, to predict the new location and searches near that prediction. The search region shrinks, which saves computation and removes false matches, and the combined estimate beats either the prediction or a raw detection, because noisy detections are weighed against a model of motion.

The approach assumes smooth motion, so that the dynamics do not surprise the tracker from one frame to the next. When a target changes direction abruptly, the prediction fails, and the tracker must rely on its measurements or recognize that it has lost the target. Much of a tracker's design is a decision about how much to trust the motion model against the data.

## The Tracking Problem as Hidden-State Inference

The **state** \\(x\_t\\) is what we care about, such as the position of the target. It is hidden. The **measurement** \\(z\_t\\) is what the sensor returns, and it depends on the state only indirectly and with noise.

**Definition (state).** The state is the smallest set of quantities that determines the distribution of the next measurement and the evolution of the target. It need not be physical; it can be anything that influences a measurement we want to know.

**Example (a pendulum).** A rod of length \\(l\\) hangs from a known pivot \\((x\_p, y\_p)\\), and a weight of radius \\(r\\) carries a marker at distance \\(L = l + r\\) from the pivot. If \\(\theta\\) is the angle between the rod and the vertical, the marker's image position is

\\[
z\_t = \left( x\_p + L \sin\theta,\\; y\_p - L \cos\theta \right) + \text{noise}.\\]

The measurement has two numbers, but the system has one degree of freedom, so the state can be the single number \\(\theta\\). The real degrees of freedom matter more than the coordinates in which the system happens to be measured.

A single state value is not enough in three common situations. First, the state and the measurement can differ in kind, and the mapping between them is ambiguous. If three identical balls are juggled, the detector returns three centers per frame with no label linking a ball across frames. Adding velocity to the state lets the tracker predict where each ball will be and assign detections to balls. Second, detections are noisy, so each measurement is a distribution around the true value. Third, observations can be missing: if a person walks behind a pillar, the best the tracker can do is keep a belief that widens over time. In all three cases the object of interest is the distribution of the state given all measurements so far.

**Definition (Markov assumptions).** The model makes two conditional-independence assumptions. The **dynamics model** says that the state depends only on the previous state,

\\[
p(x\_t \mid x\_0, \dots, x\_{t-1}) = p(x\_t \mid x\_{t-1}),\\]

and the **observation model** says that the measurement depends only on the current state, \\(p(z\_t \mid x\_t, \text{all other variables}) = p(z\_t \mid x\_t)\\). A model with both properties is a hidden Markov model.

The dynamics assumption is satisfied by choosing the state well. Knowing a person's positions on Monday and Tuesday predicts Wednesday because it reveals velocity; if the state at Tuesday includes position and velocity, Monday adds nothing. The observation assumption is more demanding: a measurement must be conditionally independent of earlier measurements once the state is known. If sensor noise were correlated over time, the correlation would need its own state variable.

## Prediction and Correction

Write \\(z\_{0:t}\\) for the measurements \\(z\_0, \dots, z\_t\\). The belief after the measurement at time \\(t\\) is \\(p(x\_t \mid z\_{0:t})\\), and before that measurement arrives it is the prediction \\(p(x\_t \mid z\_{0:t-1})\\).

**Prediction.** Start from the joint density of \\(x\_t\\) and \\(x\_{t-1}\\), both conditioned on the past measurements, and marginalize over \\(x\_{t-1}\\). Factor the integrand with \\(p(a, b \mid c) = p(a \mid b, c)\\, p(b \mid c)\\):

\\[
p(x\_t \mid z\_{0:t-1}) = \int p(x\_t \mid x\_{t-1}, z\_{0:t-1})\\, p(x\_{t-1} \mid z\_{0:t-1})\\, dx\_{t-1}.\\]

By the dynamics assumption the first factor is the dynamics model \\(p(x\_t \mid x\_{t-1})\\). The prediction is the previous belief pushed through the motion model and summed over every place the target could have come from.

**Correction.** When \\(z\_t\\) arrives, Bayes' rule gives the posterior:

\\[
p(x\_t \mid z\_{0:t}) = \frac{p(z\_t \mid x\_t, z\_{0:t-1})\\; p(x\_t \mid z\_{0:t-1})}{p(z\_t \mid z\_{0:t-1})}.\\]

The observation assumption replaces the first factor in the numerator by the likelihood \\(p(z\_t \mid x\_t)\\). The denominator does not depend on \\(x\_t\\) once integrated, so it is a normalizing constant:

\\[
p(z\_t \mid z\_{0:t-1}) = \int p(z\_t \mid x\_t)\\, p(x\_t \mid z\_{0:t-1})\\, dx\_t.\\]

Correction multiplies the prediction, which serves as the prior, by the likelihood, and renormalizes. The two steps form an induction: given the belief at time \\(t-1\\), they produce the belief at time \\(t\\). The recursion needs a starting belief \\(p(x\_0)\\), which may be very broad.

## The Bayes Filter

With a known input \\(u\_t\\), the recursion is the **Bayes filter**. Its inputs are the prior \\(p(x\_0)\\), an action model \\(p(x\_t \mid x\_{t-1}, u\_t)\\), a sensor model \\(p(z\_t \mid x\_t)\\), and the stream of measurements and inputs. With \\(\mathrm{Bel}(x\_t)\\) denoting the belief,

\\[
\mathrm{Bel}(x\_t) = \eta\\, p(z\_t \mid x\_t) \int p(x\_t \mid x\_{t-1}, u\_t)\\, \mathrm{Bel}(x\_{t-1})\\, dx\_{t-1},\\]

where \\(\eta\\) is the normalizer. The known inputs are the perturbations we can model explicitly. A robot on rough terrain may know its own commanded motion and its camera's pan and tilt, so those enter \\(u\_t\\). Terrain bumps and wind cannot be modeled explicitly, so they belong to the noise of the action and sensor models.

The likelihood \\(p(z\_t \mid x\_t)\\) is not a distribution over where the target is. As a function of \\(x\_t\\), it asks how probable the measurement would be if the target were at \\(x\_t\\). It is not normalized in \\(x\_t\\), and the location of the target follows only after it is combined with the prior. A star sensor that reports "bright star" has a likelihood that is high over regions containing bright stars, but the robot does not know where it points until that likelihood is combined with the prior over pointing directions.

**Worked example (a corridor with a door).** Let the corridor have sixteen cells, numbered 1 to 16, arranged as a closed loop so that cell 17 means cell 1. Cells 3, 4 and 5 form a doorway, and a side probe reports "hole" or "wall". For the arithmetic we use a simplified sensor with \\(p(\text{hole} \mid x) = 0.8\\) in the doorway and \\(0.2\\) elsewhere. The prior is uniform, \\(1/16\\) per cell.

*Step 1: the first reading is "hole".* The unnormalized values are \\(0.8/16 = 0.05\\) in each doorway cell and \\(0.2/16 = 0.0125\\) elsewhere. They sum to \\(3 \times 0.05 + 13 \times 0.0125 = 0.3125\\), so the posterior is \\(0.16\\) in each doorway cell and \\(0.04\\) in each other cell. The check is \\(3 \times 0.16 + 13 \times 0.04 = 1\\).

*Step 2: the robot moves two cells to the right, with noise.* Suppose it advances one, two or three cells with probabilities \\(0.1\\), \\(0.8\\) and \\(0.1\\). The prediction is

\\[
\overline{\mathrm{Bel}}(x) = 0.1\\, \mathrm{Bel}(x-1) + 0.8\\, \mathrm{Bel}(x-2) + 0.1\\, \mathrm{Bel}(x-3),\\]

with indices modulo 16. For cell 4 this gives \\(0.1 \times 0.16 + 0.8 \times 0.04 + 0.1 \times 0.04 = 0.052\\). For cell 5 it gives \\(0.1 \times 0.16 + 0.8 \times 0.16 + 0.1 \times 0.04 = 0.148\\), and for cell 6 it gives \\(0.1 \times 0.16 + 0.8 \times 0.16 + 0.1 \times 0.16 = 0.160\\). The full prediction is \\(0.040\\) in cells 1 to 3, \\(0.052\\) in cell 4, \\(0.148\\) in cell 5, \\(0.160\\) in cell 6, \\(0.148\\) in cell 7, \\(0.052\\) in cell 8, and \\(0.040\\) in cells 9 to 16. It still sums to 1, because the three shifts account for all of the probability. The bump has moved toward cell 6 and spread over five cells.

*Step 3: the second reading is "hole".* The unnormalized values are \\(0.8 \times 0.040 = 0.032\\) in cell 3, \\(0.8 \times 0.052 = 0.0416\\) in cell 4, \\(0.8 \times 0.148 = 0.1184\\) in cell 5, \\(0.2 \times 0.160 = 0.032\\) in cell 6, \\(0.2 \times 0.148 = 0.0296\\) in cell 7, \\(0.2 \times 0.052 = 0.0104\\) in cell 8, and \\(0.2 \times 0.040 = 0.008\\) in each of cells 1, 2 and 9 to 16. These sum to \\(0.344\\). Dividing by that sum gives \\(0.0930\\) in cells 3 and 6, \\(0.1209\\) in cell 4, \\(0.3442\\) in cell 5, \\(0.0860\\) in cell 7, \\(0.0302\\) in cell 8, and \\(0.0233\\) in each other cell.

| Cell | After first reading | After motion | After second reading |
|---|---|---|---|
| 1 and 2 (each) | 0.0400 | 0.0400 | 0.0233 |
| 3 | 0.1600 | 0.0400 | 0.0930 |
| 4 | 0.1600 | 0.0520 | 0.1209 |
| 5 | 0.1600 | 0.1480 | 0.3442 |
| 6 | 0.0400 | 0.1600 | 0.0930 |
| 7 | 0.0400 | 0.1480 | 0.0860 |
| 8 | 0.0400 | 0.0520 | 0.0302 |
| 9 to 16 (each) | 0.0400 | 0.0400 | 0.0233 |

The second reading favors the doorway. Cell 5 receives the largest share because it is a doorway cell with high predicted probability, whereas cell 6 has the highest prediction but lies outside the doorway. The sensor is weak, so the posterior is not sharply peaked, but the filter has moved the belief and reduced its spread. The figure below shows the three steps.

![Three bar charts of the belief over sixteen corridor cells, after the first reading, after the move, and after the second reading](figures/ch11_ring_bayes.png)

*Figure: the discrete Bayes filter on the sixteen-cell corridor. Each panel is a probability distribution over cells, with the doorway cells 3 to 5 in orange. Panel (a) is the belief after the first "hole" reading, panel (b) after the noisy move, and panel (c) after a second "hole" reading. The belief moves right with the motion, spreads, and then gathers again on the doorway.*

## Linear-Gaussian Models

The Kalman filter applies when both the dynamics and the measurement are linear in the state with Gaussian noise:

\\[
x\_t = D\_t\\, x\_{t-1} + w\_t, \qquad w\_t \sim \mathcal{N}(0, \Sigma\_p), \qquad z\_t = M\_t\\, x\_t + v\_t, \qquad v\_t \sim \mathcal{N}(0, \Sigma\_m).\\]

Equivalently, \\(p(x\_t \mid x\_{t-1}) = \mathcal{N}(x\_t; D\_t x\_{t-1}, \Sigma\_p)\\) and \\(p(z\_t \mid x\_t) = \mathcal{N}(z\_t; M\_t x\_t, \Sigma\_m)\\). The matrices may vary with time, but they must be known at every step.

**Example (constant velocity).** Let \\(x = (p, v)\\). Over an interval \\(\Delta t\\) the position advances by the velocity times \\(\Delta t\\), and the velocity changes by an unpredictable amount, so

\\[
\begin{bmatrix} p\_t \\\\ v\_t \end{bmatrix} =
\begin{bmatrix} 1 & \Delta t \\\\ 0 & 1 \end{bmatrix}
\begin{bmatrix} p\_{t-1} \\\\ v\_{t-1} \end{bmatrix} + w\_t.\\]

A position-only sensor has \\(M = \begin{bmatrix} 1 & 0 \end{bmatrix}\\).

**Example (constant acceleration).** With \\(x = (p, v, a)\\), the kinematic equations over \\(\Delta t\\) are \\(p\_t = p\_{t-1} + \Delta t\\, v\_{t-1} + \tfrac{1}{2}\Delta t^2 a\_{t-1}\\), \\(v\_t = v\_{t-1} + \Delta t\\, a\_{t-1}\\) and \\(a\_t = a\_{t-1}\\), so

\\[
D = \begin{bmatrix} 1 & \Delta t & \tfrac{1}{2}\Delta t^2 \\\\ 0 & 1 & \Delta t \\\\ 0 & 0 & 1 \end{bmatrix}.\\]

Noise placed only in the acceleration says that position and velocity follow the stated kinematics and that only acceleration changes unpredictably. It is a modeling statement, not a promise that the estimates will be exact.

## The One-Dimensional Kalman Filter

Take the scalar model \\(x\_t = d\\, x\_{t-1} + w\_t\\) with \\(w\_t \sim \mathcal{N}(0, Q)\\), and \\(z\_t = m\\, x\_t + v\_t\\) with \\(v\_t \sim \mathcal{N}(0, R)\\). Let the predicted belief be \\(\mathcal{N}(\mu\_t^-, P\_t^-)\\) and the corrected belief \\(\mathcal{N}(\mu\_t^+, P\_t^+)\\).

**Prediction.** If the corrected belief at time \\(t-1\\) is \\(\mathcal{N}(\mu\_{t-1}^+, P\_{t-1}^+)\\), multiplying a Gaussian variable by \\(d\\) scales its mean by \\(d\\) and its variance by \\(d^2\\). Adding independent Gaussian noise adds its variance. So

\\[
\mu\_t^- = d\\, \mu\_{t-1}^+, \qquad P\_t^- = d^2 P\_{t-1}^+ + Q.\\]

Even when \\(d = 1\\), the variance grows by \\(Q\\): an unknown motion makes the prediction less certain.

**Correction.** The likelihood, as a function of the state \\(x\\), is proportional to \\(\exp\\!\left( -(z\_t - m x)^2 / (2R) \right)\\). Multiplying it by the predicted Gaussian and writing \\(\mu\\) and \\(P\\) for the predicted mean and variance, the exponent of the product is

\\[
\text{exponent} = -\frac{(x - \mu)^2}{2P} - \frac{(z\_t - m x)^2}{2R}.\\]

The coefficient of \\(-x^2/2\\) is \\(1/P + m^2/R\\), so the posterior precision is the sum of the prior and measurement precisions, \\(1/P\_t^+ = 1/P\_t^- + m^2/R\\). Completing the square gives the mean. The result is

\\[
K\_t = \frac{m\\, P\_t^-}{m^2 P\_t^- + R}, \qquad \mu\_t^+ = \mu\_t^- + K\_t \left( z\_t - m\\, \mu\_t^- \right), \qquad P\_t^+ = (1 - m K\_t)\\, P\_t^-.\\]

To check the mean, note that \\(\mu\_t^+ = P\_t^+ (\mu\_t^-/P\_t^- + m z\_t / R)\\). Substituting \\(P\_t^+ = P\_t^- R / (m^2 P\_t^- + R)\\) gives \\((R \mu\_t^- + m P\_t^- z\_t) / (m^2 P\_t^- + R)\\), which equals \\(\mu\_t^- + K\_t (z\_t - m \mu\_t^-)\\).

The mean moves from the prediction toward the value \\(z\_t/m\\) that the measurement implies. Each source is weighted by the variance of the other, so the more certain source counts for more, and the corrected variance is smaller than either input.

**Worked example.** Let the corrected belief be \\(\mathcal{N}(10, 4)\\), with \\(d = 1\\) and \\(Q = 1\\), and let \\(z = 13\\) with \\(m = 1\\) and \\(R = 1\\). The prediction is \\(\mu^- = 10\\) and \\(P^- = 5\\). The gain is \\(K = 5/6\\), the mean is \\(10 + (5/6)(3) = 12.5\\), and the variance is \\((1 - 5/6) \times 5 = 5/6 \approx 0.83\\). The posterior sits closer to the measurement, which is the more certain source, and is narrower than both inputs.

The filter depends on the measurement only through \\(z/m\\) and \\(R/m^2\\). Take \\(m = 2\\), \\(z = 26\\) and \\(R = 4\\), which describes the same sensor reporting twice the value with four times the variance. Then \\(K = 10/24 = 5/12\\), the mean is \\(10 + (5/12)(6) = 12.5\\), and the variance is \\(5/6\\). The answer is unchanged.

![Four curves over the state: the prior, the predicted belief, the likelihood of the measurement and the posterior, for one scalar Kalman step](figures/ch11_predict_correct.png)

*Figure: one scalar Kalman step. The blue prior is centered at 10. The green prediction has the same center but is wider, because process noise was added. The dashed orange curve is the likelihood of the measurement \\(y = 13\\), drawn as a function of the state. The purple posterior lies between the prediction and the measurement and is narrower than both. Read it as expand, measure, correct, shrink.*

**How the gain behaves.** If \\(P^- \to 0\\), the gain goes to zero and the prediction is trusted. If \\(R \to 0\\), the gain goes to \\(1/m\\) and the measurement replaces the prediction. Process noise must not be set too small. Take a static target with \\(d = 1\\), \\(Q = 0\\), \\(m = 1\\), \\(R = 1\\) and prior variance 1. Each correction gives \\(P^+ = P^-/(P^- + 1)\\), so after \\(n\\) corrections the variance is \\(1/(n+1)\\) and the next gain is \\(1/(n+2)\\). After 100 measurements the gain is about \\(0.0098\\), and the filter ignores the next measurement. Overestimating \\(Q\\) is the safer error.

## The Kalman Filter in Several Dimensions

For vector states, with \\(\mu\\) for means and \\(\Sigma\\) for covariances, the filter is

\\[
\mu\_t^- = D\\, \mu\_{t-1}^+, \qquad \Sigma\_t^- = D\\, \Sigma\_{t-1}^+ D^\top + \Sigma\_p,\\]

\\[
K\_t = \Sigma\_t^- M^\top \left( M \Sigma\_t^- M^\top + \Sigma\_m \right)^{-1}, \qquad \mu\_t^+ = \mu\_t^- + K\_t \left( z\_t - M \mu\_t^- \right), \qquad \Sigma\_t^+ = (I - K\_t M)\\, \Sigma\_t^-.\\]

The gain can be derived from the precision form of the correction, \\((\Sigma^-)^{-1} + M^\top \Sigma\_m^{-1} M\\). Write \\(A = \Sigma^-\\) and \\(R = \Sigma\_m\\). The needed identity is

\\[
\left( A^{-1} + M^\top R^{-1} M \right)^{-1} M^\top R^{-1} = A M^\top (M A M^\top + R)^{-1}.\\]

Multiply both sides on the right by \\(M A M^\top + R\\). The left side becomes \\((A^{-1} + M^\top R^{-1} M)^{-1} (M^\top R^{-1} M A M^\top + M^\top)\\), and since \\(M^\top R^{-1} M A M^\top + M^\top = (M^\top R^{-1} M + A^{-1}) A M^\top\\), the product collapses to \\(A M^\top\\). The matrix form therefore has the same behavior as the scalar one.

**Worked example (two-dimensional constant velocity).** Let \\(\Delta t = 1\\), \\(D = \begin{bmatrix} 1 & 1 \\\\ 0 & 1 \end{bmatrix}\\), \\(\Sigma\_p = \operatorname{diag}(0.01, 0.1)\\), \\(M = \begin{bmatrix} 1 & 0 \end{bmatrix}\\) and \\(\Sigma\_m = 1\\). Let the corrected belief at time \\(t-1\\) have mean \\((0, 1)\\) and covariance \\(I\\). The prediction is

\\[
\mu^- = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}, \qquad \Sigma^- = \begin{bmatrix} 2.01 & 1 \\\\ 1 & 1.1 \end{bmatrix}.\\]

The entry 2.01 is the position variance after the move. The first row of \\(D\\) combines position and velocity, each with variance 1, to give \\(2\\), and the process noise adds \\(0.01\\). The off-diagonal 1 records that position and velocity are now correlated.

Let \\(z = 1.6\\). The innovation variance is \\(2.01 + 1 = 3.01\\), so the gain is \\(K = (2.01, 1)^\top / 3.01 = (0.6678, 0.3322)^\top\\). The residual is \\(1.6 - 1 = 0.6\\), which gives the corrected mean \\((1.4007, 1.1993)\\). The corrected covariance is

\\[
\Sigma^+ = \begin{bmatrix} 0.6678 & 0.3322 \\\\ 0.3322 & 0.7678 \end{bmatrix}.\\]

The position variance fell from 2.01 to 0.668. The velocity was never measured, yet its variance fell from 1.10 to 0.768, because the correlation carried information from the position measurement into the velocity estimate. This is why a position-only sensor can track a constant-velocity target.

![Simulated tracking run with position measurements and the Kalman estimate, with the estimated velocity below](figures/ch11_tracking_run.png)

*Figure: a simulated run of the constant-velocity filter with a position-only sensor whose noise has standard deviation 2. The top panel shows the true path (black), the noisy measurements (grey), the Kalman estimate (blue) and a band of two standard deviations. The bottom panel shows the true velocity and its estimate, which the filter never observes. Over this run the root-mean-square position error is about 1.7, against about 2.2 for the raw measurements.*

## Model Dependence and Limits

The Kalman correction is linear in the residual, and it does not ask whether the residual is plausible. Take a prior \\(\mathcal{N}(0, 1)\\) and a measurement \\(z = 5\\) with \\(m = 1\\) and \\(R = 1\\). The posterior mean is \\(2.5\\), halfway between prior and measurement, with variance 0.5. But the residual's variance is \\(S = P^- + R = 2\\), so its normalized square is \\(5^2/2 = 12.5\\). If the model were right, that value would be exceptionally rare, with probability about \\(0.0004\\) under a chi-squared distribution with one degree of freedom. Such a residual signals that the target has jumped, the sensor has failed, or the measurement belongs to another object. Practical trackers gate measurements by this normalized residual and ignore or reconsider those that fail the test.

The filter has further structural limits. Its belief is a single Gaussian, so it is unimodal and cannot hold two competing hypotheses. Its model is linear; the extended Kalman filter linearizes about the current estimate with Jacobian matrices, but it still carries one Gaussian. And its noise is Gaussian, which fails for targets that move smoothly and then jump. Particle filters address all three points.

## Particle Filters

A particle filter represents the belief with weighted samples:

\\[
p(x \mid z\_{0:t}) \approx \sum\_{i=1}^{N} w^{(i)}\\, \delta\\!\left(x - x^{(i)}\right),\\]

where \\(\delta\\) is a point mass and the weights are non-negative and sum to one. Nothing in this form requires a Gaussian, so a particle set can represent several clusters, asymmetric densities or heavy tails. As \\(N\\) grows, the approximation approaches the true density.

**The particle filter step.** Given the particle set at time \\(t-1\\), each step has three operations.

1. **Resample.** Draw \\(N\\) particles from the previous set with probability equal to their weights. Heavy particles are copied, light ones are dropped, and all weights become equal.
2. **Move.** Sample each particle's new state from the action model, \\(x\_t^{(i)} \sim p(x\_t \mid x\_{t-1}^{(i)}, u\_t)\\). This applies the deterministic motion and the diffusion noise.
3. **Weight.** Set \\(w\_t^{(i)} = p(z\_t \mid x\_t^{(i)})\\) and normalize the weights to sum to one.

These steps implement the Bayes filter by sampling. Drawing particles in proportion to their weights draws from \\(\mathrm{Bel}(x\_{t-1})\\). Moving each particle through the action model produces samples from the integral \\(\int p(x\_t \mid x\_{t-1}, u\_t)\\, \mathrm{Bel}(x\_{t-1})\\, dx\_{t-1}\\). Weighting by the likelihood applies the correction, and normalizing applies \\(\eta\\). The particle set after one step therefore approximates the posterior.

**Worked example (five particles).** Compare the particle approximation with the exact corridor belief. Suppose five particles, fixed by hand so that the arithmetic can be checked, lie at cells 2, 5, 6, 9 and 13. Two lie where the moved belief is concentrated, and three lie in its thin tails. The "hole" reading gives likelihoods \\(0.2, 0.8, 0.2, 0.2, 0.2\\). Their sum is \\(1.6\\), so the normalized weights are \\(0.125, 0.5, 0.125, 0.125, 0.125\\). The particle at cell 5 now carries half the weight, against 0.34 in the exact posterior. The gap is sampling error from having only five particles, and it shrinks as \\(N\\) grows.

The effective sample size \\(N\_{\text{eff}} = 1/\sum\_i (w^{(i)})^2\\) measures how unevenly the weights are spread. Here \\(\sum\_i (w^{(i)})^2 = 4 \times 0.125^2 + 0.5^2 = 0.3125\\), so \\(N\_{\text{eff}} = 3.2\\) of five. When \\(N\_{\text{eff}}\\) falls well below \\(N\\), resampling is needed.

**Roulette wheel and systematic resampling.** The simplest resampler lays the weights end to end along a line of length one and draws \\(N\\) uniform numbers, each selecting the particle whose interval contains it. Each draw is a binary search, so the cost is of order \\(N \log N\\), and the number of copies varies from run to run more than necessary.

Systematic resampling uses one pass. With cumulative weights \\(c\_i = w^{(1)} + \dots + w^{(i)}\\), draw one offset \\(r\\) uniformly from \\([0, 1/N)\\), place the \\(N\\) points \\(u\_j = r + (j-1)/N\\), and select for each \\(u\_j\\) the particle with \\(c\_{i-1} < u\_j \le c\_i\\). The cost is linear in \\(N\\). Its copy counts are also as close to expectation as possible: an interval of length \\(w^{(i)}\\) contains either \\(\lfloor N w^{(i)} \rfloor\\) or \\(\lceil N w^{(i)} \rceil\\) of the equally spaced points, whatever \\(r\\) is. With \\(r = 0.10\\) the points are \\(0.10, 0.30, 0.50, 0.70, 0.90\\), and they select cells 2, 5, 5, 6 and 13. The particle at cell 5, with expected count 2.5, receives two copies, and the particle at cell 9, with expected count 0.625, receives none.

![Five weighted particles arranged on a wheel, with five equally spaced spokes selecting the resampled particles](figures/ch11_systematic_resampling.png)

*Figure: systematic resampling of five particles. The wheel is the cumulative distribution of the weights wrapped around a circle, so each particle occupies an arc proportional to its weight. The spokes start from a random offset of 0.10 of a turn and are spaced one fifth of a turn apart. Each spoke selects the particle whose arc it falls in. The table lists the copies.*

**Practical considerations.** Resampling every step is unnecessary when the weights stay nearly uniform. A common rule is to resample only when \\(N\_{\text{eff}}\\) drops below a fraction of \\(N\\). A very peaked likelihood eliminates most candidates, so the sensor model should allow some noise. The general rule is to overestimate noise and let the measurements narrow the estimate. If a target disappears and reappears somewhere unexpected, no particle may lie near it, so a small fraction of random particles is scattered over the state space at each step to allow recovery.

## Particle Filters for Localization

Localization estimates a robot's pose \\((x, y, \theta)\\) in a known map. The map is given, so the work lies in the sensor model. For a range sensor, the likelihood has two parts. Near the true range, readings scatter roughly Gaussianly about the predicted distance, with more spread for sonar than for a laser. A separate part covers the failure to return an echo: specular surfaces such as Sheetrock or glass reflect the beam away, and the sensor reports maximum range with a probability roughly the same at every true distance. One way to write this is

\\[
p(z \mid x) = (1 - \rho)\\, \mathcal{N}\\!\left(z; d(x), \sigma^2\right) + \rho\\, \delta\_{\max}(z),\\]

where \\(d(x)\\) is the distance the map predicts from pose \\(x\\), \\(\rho\\) is the no-return probability, and \\(\delta\_{\max}\\) is a spike at maximum range. Without the spike, one missing echo would count as strong evidence against the true pose.

Each particle is a full pose. Its predicted rays are cast into the map and compared with the measured ranges. In a symmetric hallway with identical doors on both sides, the particles form two clumps and the robot cannot yet tell which is correct. When it enters a room containing an object absent from the other room, the particles in the wrong place lose weight and disappear. A single Gaussian cannot hold both hypotheses at once.

The same method works with a camera. A robot with an upward-looking camera measures the brightness of the ceiling, and a map gives the positions of the lights. Odometry serves as the dynamics model, but on its own it drifts through walls, so the vision measurement corrects it at each step. When the robot stays in a dark area with no informative lights, its uncertainty grows, as it should.

## Contour, Hand and Region Trackers

Particle filters apply to shapes. A head contour is commonly moved by an affine transformation. A two-dimensional affine map has six parameters: two for translation and four for the \\(2 \times 2\\) linear part, which can be read as rotation, scale and shear. Each particle is then a six-dimensional vector.

The dimension has a cost. If 100 particles give a density of about 10 per axis in two dimensions, the same spacing in three dimensions needs \\(10^3 = 1000\\) particles, and in six dimensions \\(10^6\\). Practical systems therefore reduce the state, learn a low-dimensional model, or track against an easy background.

The contour measurement asks whether the edges predicted by a particle's contour appear in the image. A common form decreases with the distance \\(d\\) from each predicted point to the nearest strong edge, \\(p(z \mid x) \propto \exp(-d^2 / (2\sigma^2))\\). The scale \\(\sigma\\) is not fixed by the method and must be chosen for the application.

Occlusion shows what the model needs. When a head passes behind a cabinet and only its top half is visible, particles whose contours match the visible edges still gain weight. But with a "velocity zero" model, a fully occluded head leaves the particles near their last position, and when the head reappears elsewhere the filter does not follow it. A velocity term would predict the head's motion through the occlusion.

A hand adds shape. The state can combine two translation parameters, a rotation, and the coefficients of a low-dimensional shape model learned by principal component analysis (the next chapter develops this). One example reaches twelve degrees of freedom, and each added dimension makes the particle set harder to populate.

For regions, the state includes location and the measurement is the color distribution inside the region. Position alone is not enough, because the same place can contain different objects. The filter compares the candidate region's color distribution with the reference from the first frame. Finally, the simplest tracker follows a patch. Its state is the patch location, its dynamics are a random walk with no velocity, and its sensor compares the reference patch with the candidate patch by mean squared difference or normalized correlation, through a decreasing function of the error. It needs only a template, and it drifts because each match is imperfect.

## Mean Shift and Color Histograms

A Kalman filter represents one hypothesis and a particle filter many. Mean shift is a deterministic method that climbs to a peak of a density. Applied to tracking, it climbs the similarity between the target's color distribution and each candidate region's.

### Mean shift as gradient ascent

Let the samples \\(x\_i\\) have weights \\(w\_i\\), and let the density estimate with Gaussian kernel width \\(h\\) be \\(f(x) = \sum\_i w\_i g\_i(x)\\), where \\(g\_i(x) = \exp(-\lVert x - x\_i \rVert^2 / (2h^2))\\). Define \\(W(x) = \sum\_i w\_i g\_i(x)\\) and the kernel-weighted mean \\(m(x) = \sum\_i w\_i g\_i(x)\\, x\_i / W(x)\\). Since \\(\nabla g\_i(x) = (x\_i - x)\\, g\_i(x) / h^2\\),

\\[
\nabla f(x) = \frac{1}{h^2} \sum\_i w\_i\\, g\_i(x)\\, (x\_i - x) = \frac{W(x)}{h^2} \left( m(x) - x \right).\\]

So the **mean-shift vector** is \\(m(x) - x = h^2 \nabla f(x) / W(x)\\). It is the density gradient scaled by a positive factor. It points uphill and vanishes at a mode, so iterating \\(x \leftarrow m(x)\\) climbs to a local maximum, with steps that shrink near the peak.

**Example (mean shift in one dimension).** Take samples at 1, 2, 3 and 8 with equal weights, and a flat window of radius 2 started at 2.5. The window contains 1, 2 and 3, and its mean is 2. The shift is \\(2 - 2.5 = -0.5\\). Recentering at 2 gives the same set and zero shift, so the window has converged. The outlier at 8 never enters the window.

### Color histograms and Bhattacharyya similarity

The feature space is color. The RGB cube is divided into bins, and a region's appearance is its normalized histogram, whose bins sum to one. Four bins per channel give \\(4 \times 4 \times 4 = 64\\) bins. The original mean-shift tracker used \\(16 \times 16 \times 16\\) bins.

Let \\(q\\) be the target histogram from the first frame and \\(p(y)\\) the histogram of a candidate region centered at \\(y\\). The similarity is the **Bhattacharyya coefficient**

\\[
\rho(y) = \sum\_{u=1}^{m} \sqrt{p\_u(y)\\, q\_u}.\\]

The vectors of square roots of the bins each have length one, because the squares of their entries sum to one. So \\(\rho\\) is the cosine of the angle between them, and it equals one exactly when the histograms match. Since \\(\lVert \sqrt{p} - \sqrt{q} \rVert^2 = 2 - 2\rho\\), the quantity \\(d(y) = \sqrt{1 - \rho(y)}\\) is a distance.

**Worked example.** Let \\(q = (0.4, 0.3, 0.2, 0.1)\\) and \\(p = (0.1, 0.2, 0.3, 0.4)\\). The products \\(p\_u q\_u\\) are \\(0.04, 0.06, 0.06, 0.04\\), so \\(\rho = 0.2 + 0.2449 + 0.2449 + 0.2 = 0.8899\\), and the distance is \\(\sqrt{0.1101} = 0.332\\).

When the region is weighted by a smooth kernel, \\(\rho(y)\\) is differentiable in \\(y\\), so the tracker can climb its gradient to a local maximum instead of searching every location. The original work reports about four mean-shift iterations per frame. The tracker can also search over scale.

Mean shift tracks a single peak. If a region with a similar color distribution lies nearby, it can jump there: a child's face is tracked onto a brown cardboard box of similar color. A particle filter that uses the same color similarity as its sensor keeps several hypotheses, so the true target stays among them and regains weight when the distractor leaves. Any similarity function can serve as the sensor model \\(p(z \mid x)\\) of a particle filter.

## Tracking Issues in Practice

**Initialization.** A tracker needs a starting state. Background subtraction can isolate moving objects, or a detector can fire on a clear, fully visible target and hand it to the tracker.

**Model sources.** The dynamics model is hard to learn, because learning it requires knowing the motion the tracker is trying to estimate. It can come from clean recordings, from domain knowledge, or from tuning. The observation model is usually generative: it is built by collecting measurements at a known true state, such as readings at a known distance from a wall.

**Prediction versus correction.** Process noise that is too large makes the filter follow the noise. Measurement noise that is too large makes it ignore the detections. The balance is found from the data.

**Data association.** Each measurement must be assigned to a track, to clutter, or to a new track. The nearest-measurement rule fails when clutter lies near the target. Multiple hypothesis tracking keeps all plausible assignments until the evidence favors one, and particle filters can implement it, since each particle holds one complete hypothesis.

**Drift.** Keeping the target model fixed fails when the appearance changes. Updating it at each step lets the model absorb the background. A box tracked on a skater that updates its color each frame can end up mostly on the rink markings. The design question is how fast the model should change and how much of the old model to keep.

## Summary

- Tracking estimates a hidden state from noisy measurements by alternating a prediction, which pushes the belief through the dynamics model, with a correction, which multiplies by the likelihood and normalizes.
- The Markov assumptions make the recursion work. The state must be chosen so that the next state depends only on the current one, and each measurement only on the current state.
- With linear dynamics and Gaussian noise, the Kalman filter propagates a mean and covariance. Its gain is a precision-weighted blend of prediction and measurement.
- The gain is small when the prediction is certain and large when the measurement is precise. Zero process noise makes the filter stop listening, and a measurement far in the tail of the prediction signals a model failure.
- Particle filters represent arbitrary densities with weighted samples, using resampling, motion through the action model and likelihood weighting. Systematic resampling does this in linear time.
- Particles represent several hypotheses, which is the basis of robot localization and of contour and region trackers.
- Mean shift climbs a density toward the local mean of its samples. With color histograms and the Bhattacharyya coefficient it tracks a region's appearance, but it follows a single peak.
- Every tracker must address initialization, the origin of its models, the balance of prediction and correction, data association and drift.

## See Also

- [Motion, Optical Flow and Feature Tracking](10-motion-optical-flow-and-feature-tracking.md): the local motion estimates and feature trackers that supply the measurements and motion models used here.
- [Generative Classifiers, PCA and Appearance Models](12-generative-classifiers-pca-and-appearance.md): the principal component basis used by appearance trackers and the shape models behind hand and contour trackers.
- [Color, Segmentation and Binary Morphology](15-color-segmentation-and-morphology.md): color spaces and mean-shift segmentation, which use the same histogram and density-climbing ideas.
