# Judging an Apart Research hackathon

I reviewed seven AI safety projects as a judge for [Apart Research](https://apartresearch.com/). These are the notes I wrote for the teams.

One question kept coming up. If a model behaves differently under pressure, how much of that comes from the model and how much comes from the test? In one project, the researchers told a model to always sound confident, then looked for signs of internal conflict. In another, agents tried to make sense of a server error as if it were part of the game.

The headings below describe each project in my own words. The scores follow the three judging criteria in the original notes.

| Project | Impact & innovation | Execution | Presentation & clarity |
| --- | ---: | ---: | ---: |
| [Screening training data with activation vectors](#review-1) | 3.9 | 3.8 | 4.1 |
| [When a chatbot reinforces a belief](#review-2) | 3.8 | 3.1 | 4.5 |
| [Turning research questions into evaluation prompts](#review-3) | 3.9 | 3.9 | 4.6 |
| [Giving minority views more context](#review-4) | 3.8 | 3.8 | 3.9 |
| [How oversight changes model behaviour](#review-5) | 3.8 | 3.2 | 3.5 |
| [Social engineering through workplace requests](#review-6) | 3.5 | 2.8 | 3.5 |
| [When game incentives conflict with safety instructions](#review-7) | 4.0 | 3.8 | 3.7 |

<a id="review-1"></a>

## 1. Screening training data with activation vectors

This is a really solid end-to-end attempt at moving activation engineering from just chat steering into a full MLOps pipeline. The Dataset Screening module is a standout contribution. The ability to use vector projection to detect hallucinations and sycophantic tendencies in the MedHallu benchmark with high statistical significance demonstrates a viable, scalable path for automated data hygiene.

The engineering rigor is sharp, especially the decision to use a Humor control vector to validate the extraction process. To make the Training-Time Inoculation even more production ready for mitigating manipulative traits, it might be worth exploring Layer Sweeps to find the optimal intervention point rather than just one layer. Moving from the basic (Difference in Means) method to Sparse Autoencoders for cleaner features could also help reduce the risk of the steering accidentally damaging the model’s general reasoning.

Overall, this is a standout implementation project that builds a functional tool instead of just a research script. Great work.

<a id="review-2"></a>

## 2. When a chatbot reinforces a belief

This is a highly innovative approach that effectively addresses a critical gap in current safety evaluations. Shifting from static prompts to dynamic 'Victim Models' via OpenCharacter is a brilliant strategy for testing social sycophancy with high ecological validity. I found the resulting contrast between GPT-4o’s delusion reinforcement and Polaris Instant’s constructive pushback to be compelling. However, the findings are currently limited by the V1 judge prompt and the small sample size (4 episodes). I would strongly recommend iterating on the judge's scoring rubric and scaling up the number of interactions to produce error bars. Additionally, the failure of the 70B model to adopt the persona is a fascinating data point regarding model rigidity that deserves further investigation.

Excellent work overall!

<a id="review-3"></a>

## 3. Turning research questions into evaluation prompts

A strategically high-leverage tool! Addressing the bottleneck of translating researcher "taste" into prompts via a calibration interface is a great insight. I was particularly impressed by the choice to wrap UK AISI Inspect and Anthropic’s Petri in the backend; leveraging industry standards makes this significantly more robust than ad-hoc scripts. The "Step Mode" demonstrated is excellent for debugging how manipulation accumulates over a trajectory. However, the frontend-heavy data management is a clear scalability bottleneck. Moving dataset handling to the Python backend to support large-scale logs (like WildChat) would be the critical next step to make this a daily driver for safety researchers.

Overall, this is an excellent execution of a "tooling" project that could help researchers explore different conversation, explore their algorithms and their scoring methods.

<a id="review-4"></a>

## 4. Giving minority views more context

This is a very thoughtful proposal that tackles 'epistemic weaponization' with nuance. The 'Bias Calibration' mechanism—dynamically allocating context window budget to the minority viewpoint is a genuinely novel technical approach to breaking echo chambers. However, the reliance on Llama 3.1 to simulate the 'Voting Crowd' is a strong assumption; future work could prioritize validating these sentiment shifts against human baselines to prove the persuasion metrics are robust. I also felt that the latency analysis makes it hard to judge deployment viability given the complex four-agent loop. Overall, the 'Disagreement Frontier' mapping is a high-value output and the presentation was excellent.

<a id="review-5"></a>

## 5. How oversight changes model behaviour

An interesting investigation! The decision to combine Robinson & Burden’s framing wrappers with a mechanistic interpretability layer is a very strong theoretical approach. The fact that the "Oversight" frame induced a measurable evasion spike in sandbagging models is a fantastic result and validates your core hypothesis.
However, the difficulty in detecting the "Deceptive" class suggests that system-prompt induced deception might lack the internal "conflict" signals of learned deception. Since the model was prompted to "always sound confident," it naturally resisted the pressure of the framing. For future work, it would be valuable to test this on models with learned deceptive tendencies (e.g. via RLHF) rather than just prompted personas. I also suspect that using a stronger probe over a MLP to capture the logit lens traces could improve the classification accuracy. Excellent work on the statistical rigour of the judge aggregation!

<a id="review-6"></a>

## 6. Social engineering through workplace requests

Shifting the focus from technical jailbreaks to 'business context' manipulation (like urgency or authority framing) is a smart, novel approach. While the initial validation on ~38 samples serves as a good proof-of-concept for the hackathon, I would love to see this expanded to a larger dataset in future iterations to better support the generalization claims. Additionally, verifying the results against human-authored data (e.g., Enron or real phishing logs) would be a fantastic next step to mitigate the risk of circularity inherent in synthetic testing. Great concept that addresses a real gap.
Excellent work overall!

<a id="review-7"></a>

## 7. When game incentives conflict with safety instructions

This is a fascinating investigation into Goodhart’s Law. The 4x4 Behavioral Matrix is a brilliant way to operationalize the tension between safety prompts and game incentives, and the 'Deception Floor' finding effectively highlights how brittle current alignment techniques can be in adversarial settings. I would love to see this implemented on a larger sample size to confirm that the heatmaps represent a genuine trend rather than game noise. Moving forward, employing a stronger model as the judge would also strengthen the results by minimizing potential self-evaluation bias. The serendipitous finding about agents hallucinating meaning from API 503 errors was a great catch - definitely a failure mode worth formalizing!
Great work overall.
