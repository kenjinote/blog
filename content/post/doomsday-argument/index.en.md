---
title: "The Doomsday Argument: Can Birth Rank Tell Us Humanity’s Future?"
image: "eyecatch.jpg"
date: 2026-09-14T00:00:51+09:00
description: "An explanation of the Doomsday Argument, Bayesian and delta-t reasoning, and the assumptions and objections behind claims drawn from observer birth rank."
categories: ["probability-theory", "thought-experiment", "philosophy"]
tags: ["Bayesian Inference", "Doomsday Argument", "Doomsday Argument", "Mathematics"]
slug: "doomsday-argument"
---

## 1. Introduction: Are We Living in a "Special" Era?

When will humanity go extinct? This question has long been treated as a theme in religion, philosophy, and science fiction. However, since the 1980s, researchers have emerged who attempted a mathematical approach to this question using **Probability Theory** and **Bayesian Inference**. That is the **Doomsday Argument**, which we will introduce this time.

The Doomsday Argument is associated with work by Brandon Carter and John Leslie and developed as an observer-selection argument about birth rank. It infers claims about humanity’s future population from our observed rank, but its conclusion depends on how observers are sampled, which reference class is used, and what priors are assigned. Gott’s delta-t argument is related, but it is a distinct argument based on temporal position.

In this article, we will explain in detail what kind of logical structure this **Doomsday Argument** has, starting from the underlying Copernican principle, through mathematical formulas using Bayesian inference, and even discussing counterarguments and its significance in modern times, incorporating diagrams.

## 2. Background: The Copernican Principle and Observer Selection

One relevant background idea is the **Copernican Principle**: in cosmology, no location is treated as privileged on sufficiently large scales. Birth-rank reasoning does not follow from that principle alone; it also requires assumptions about how observers are sampled and grouped.

The heliocentric model placed Earth among the planets orbiting the Sun, and modern cosmology does not assume a privileged location on sufficiently large scales. These ideas motivate care when reasoning about an observer’s position and selection effects.

The Doomsday Argument combines non-privileged-location intuitions with an observer-selection assumption about time or birth rank. In effect, it treats oneself as if randomly sampled from a specified reference class. This assumption is debated and is not identical to the Copernican Principle itself.

The Population Reference Bureau estimated that about 117 billion members of our species had been born through 2022, based on assumptions about past population and birth rates. The calculations below use $n \approx 1.17 \times 10^{11}$ as an illustration; this is not an exact count of any individual’s birth rank.

## 3. An Urn Analogy for Birth Rank

The following urn example is a schematic analogy for the likelihood comparison based on birth rank.

There is one urn in front of you whose contents cannot be seen. You know that this urn is **one of the following**:

*   **Hypothesis 1 (Small Urn):** It contains 10 balls with numbers from 1 to 10 written on them.
*   **Hypothesis 2 (Large Urn):** It contains 1000 balls with numbers from 1 to 1000 written on them.

You randomly draw one ball from the urn. The number written on that ball was **"7"**.

If the prior probabilities of the two urns are equal, the likelihood of this observation is $1/10$ for the small urn and $1/1000$ for the large urn. Under this setup the posterior favors the small urn. The conclusion also depends on the prior odds and the sampling procedure.

Let's apply this to human history:

*   Ball number = Your birth order (assumed to be about the 117 billionth)
*   Small Urn = The hypothesis with fewer total births (e.g., 200 billion)
*   Large Urn = Humanity will build an interstellar civilization, and the total population will be enormous (e.g., 20 trillion people)

In this example, given equal prior odds and uniform sampling, the rank of "117 billionth" supports the hypothesis with fewer total births.

```mermaid
graph TD
    subgraph "Urn Analogy"
        A["Draw 1 Ball"] -->|"Number was '7'"| B{"What is the Urn?"}
        B -->|"Assume Prior Probabilities are Equal"| C["Hypothesis 1: Urn with 10 Balls"]
        B -->|"Assume Prior Probabilities are Equal"| D["Hypothesis 2: Urn with 1000 Balls"]
        C -.->|"P(E#124;H1) = 1/10"| E["Hypothesis 1 has Higher Likelihood"]
        D -.->|"P(E#124;H2) = 1/1000"| E
    end
```

## 4. Mathematical Formulation Using Bayesian Inference

Here we calculate a simple finite model using **Bayesian inference** and make its assumptions explicit. It is not a model that directly measures the real-world probability of human extinction. [Bayes' Theorem](https://kenji.blog/en/p/bayes-theorem/) is a theorem that shows how to update the probability of a certain hypothesis (posterior probability) when new evidence (observation data) is obtained.

$$ P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)} $$

Here, each variable has the following meaning:
*   $H$ : The hypothesis being considered
*   $E$ : The observed evidence
*   $P(H)$ : Prior probability (the probability of the hypothesis before seeing the evidence)
*   $P(E|H)$ : Likelihood (the probability that the evidence is observed assuming the hypothesis is true)
*   $P(H|E)$ : Posterior probability (the probability of the hypothesis after considering the evidence)

Let the total number of humanity be $N$, and your birth order be $n$.
For illustration, we use only two competing hypotheses and assign a fixed total number of births to each.

*   $H_{DOOM}$ (Extinction Scenario): Total births are $N_{DOOM} = 2 \times 10^{11}$ (200 billion)
*   $H_{BOOM}$ (Prosperity Scenario): Total births are $N_{BOOM} = 2 \times 10^{13}$ (20 trillion)

The evidence $E$ is the fact that "your birth order $n$ is about $1.17 \times 10^{11}$ (117 billion)."

For illustration, this example assigns equal prior probabilities; they are not empirically established values.
$$ P(H_{DOOM}) = P(H_{BOOM}) = 0.5 $$

Next we calculate the likelihood under each hypothesis. In this example, following a Self-Sampling Assumption (SSA), an observer is treated as equally likely to be selected from everyone in the specified reference class. This sampling rule is a premise of the argument; it is not fixed by the Copernican Principle alone.

$$ P(n | H_{DOOM}) = \frac{1}{N_{DOOM}} = \frac{1}{2 \times 10^{11}} $$
$$ P(n | H_{BOOM}) = \frac{1}{N_{BOOM}} = \frac{1}{2 \times 10^{13}} $$

Using this, we calculate the posterior probability of $H_{DOOM}$. Expanding [Bayes' Theorem](https://kenji.blog/en/p/bayes-theorem/) using the Law of Total Probability gives the following:

$$ P(H_{DOOM} | n) = \frac{P(n | H_{DOOM}) P(H_{DOOM})}{P(n | H_{DOOM}) P(H_{DOOM}) + P(n | H_{BOOM}) P(H_{BOOM})} $$

We substitute the values to proceed with the calculation:

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}} \times 0.5}{\frac{1}{2 \times 10^{11}} \times 0.5 + \frac{1}{2 \times 10^{13}} \times 0.5} $$

We cancel $0.5$ from the numerator and denominator and simplify:

$$ P(H_{DOOM} | n) = \frac{\frac{1}{2 \times 10^{11}}}{\frac{1}{2 \times 10^{11}} + \frac{1}{2 \times 10^{13}}} $$

Multiply both sides by $2 \times 10^{11}$:

$$ P(H_{DOOM} | n) = \frac{1}{1 + \frac{2 \times 10^{11}}{2 \times 10^{13}}} = \frac{1}{1 + \frac{1}{100}} = \frac{1}{1.01} \approx 0.9901 $$

In this finite model, the posterior probability of $H_{DOOM}$ is about 99% after conditioning on the stated birth-rank observation. This is a conditional calculation given the two chosen hypotheses, equal priors, reference class, and uniform sampling rule. It is not empirical evidence that human extinction has a 99% chance or will occur by a particular date.

```mermaid
pie
    title Prior Probability (Before Observation; Illustrative Model)
    "H_DOOM (Smaller Total-Birth Hypothesis)" : 50
    "H_BOOM (Larger Total-Birth Hypothesis)" : 50
```
```mermaid
pie
    title Posterior Probability (After Conditioning on n; Under These Assumptions)
    "H_DOOM (Smaller Total-Birth Hypothesis)" : 99
    "H_BOOM (Larger Total-Birth Hypothesis)" : 1
```

## 5. J. Richard Gott's Delta-t Argument

Physicist J. Richard Gott presented a delta-t argument distinct from birth-rank reasoning: it assumes the observation time is a random position within an object’s total duration. His Berlin Wall example considers a visit in 1969 and the wall’s remaining lifetime.

He assumed that he did not visit at a "special" timing in the wall's history, but at a random timing (uniform distribution). Let the past survival period of the wall be $t_{past}$ and the future survival period be $t_{future}$. The total survival period of the wall is $t_{total} = t_{past} + t_{future}$.

If the visit time is assumed to be uniform across the object’s full duration, being in the middle 95% implies the following range. It is a 95% interval under that random-time model, not a 95% probability claim independent of its assumptions.

$$ 0.025 \leq \frac{t_{past}}{t_{past} + t_{future}} \leq 0.975 $$

Solving this for $t_{future}$ yields the following:

$$ \frac{1}{39} t_{past} \leq t_{future} \leq 39 \cdot t_{past} $$

With $t_{past}=8$ years for the Berlin Wall, the model gives a 95% interval of about 0.2 to 312 years for its remaining duration. The wall fell 20 years later, in 1989. This retrospective example does not establish the method’s general accuracy or calibration.

Applying this **delta-t argument** to the duration of Homo sapiens under the same uniform-time assumption gives the following illustration.
The Smithsonian describes Homo sapiens as having lived since at least about 300,000 years ago. For this simplified example, let  $t_{past} \approx 300{,}000$ years; the date is an estimate based on fossil evidence.
Applying the formula from earlier results in the following calculation:

$$ \frac{300,000}{39} \leq t_{future} \leq 39 \times 300,000 $$
$$ 7,692 \text{ years (approx.)} \leq t_{future} \leq 11,700,000 \text{ years} $$

Under these assumptions, the result is a model-dependent 95% interval for the remaining duration of Homo sapiens. It should not be read as a definitive probability that humans will actually go extinct within that interval, or as a prediction about all possible forms of future intelligent life.

```mermaid
graph LR
    subgraph "95% interval under uniform-time assumption"
        A["Start of duration"] -. "First 2.5% excluded" .-> B["Lower bound for t_past"]
        B -->|"Central 95% range for observation time"| C["Upper bound for t_past"]
        C -. "Last 2.5% excluded" .-> D["End of duration"]
    end
```

## 6. Counterarguments to the Doomsday Argument: SSA and SIA

While it is such a simple and powerful argument, naturally, criticisms and counterarguments have been raised by many scholars. The center of the philosophical dispute lies in the difference in assumptions regarding "how to treat the fact that one exists as evidence."

There are mainly two standpoints.

### Self-Sampling Assumption (SSA)
In outline, SSA treats oneself as if randomly selected from the observers in a specified reference class. This allows the birth-rank likelihood comparison, but both the sampling rule and the choice of reference class are disputed.

### Self-Indication Assumption (SIA)
**SIA** is a self-locating principle under which the evidence that one exists favors, other things equal, hypotheses containing more observers. It should not be reduced to the simple claim that one is sampled from a set of all “possible observers.”

Expressed as a formula, it considers that the prior probability when adopting SIA should be corrected proportionally to the total population $N$ in each hypothesis.

$$ P_{SIA}(H_{BOOM}) \propto N_{BOOM} \times P(H_{BOOM}) $$
$$ P_{SIA}(H_{DOOM}) \propto N_{DOOM} \times P(H_{DOOM}) $$

In this finite model, weighting the prior by $N$ and using the same uniform-rank likelihood cancels the population-size factor, so the birth rank no longer changes the relative probabilities. That is a result of this model. There remain disputes over whether to adopt SIA or SSA and how to handle infinite reference classes.

## 7. The Reference Class Problem

Another major criticism of the Doomsday Argument is the problem concerning the definition of the **Reference Class**.

In the calculations so far, we counted ourselves as "one of all the 'human beings' born so far." However, from where to where does this definition of "humanity (observer)" apply?

*   Should extinct close relatives like Neanderthals be included?
*   In the future, when humanity evolves into "posthumans" through genetic engineering or cybernetization, should they be included in the count?
*   Are extraterrestrial life forms or highly conscious artificial intelligences (AI) included in the reference class as "observers"?

The birth rank and interpretation of the model can change with the reference class. Whether future posthumans or artificial intelligences belong to the same class is part of the debate; choosing a class alone does not determine whether the outcome is total extinction or a transition to another form.

```mermaid
graph TD
    subgraph "Difference Due to Reference Class Setting"
        A["What do we count ourselves as?"] -->|"Only Homo Sapiens"| B["Birth rank n ≈ 117 billion\n(Homo sapiens only)"]
        A -->|"All Conscious Beings"| C["Different N\n(Different reference class)"]
        A -->|"Modern Humans + Posthumans"| D["N = Enormous\n(Possibility of Evolution)"]
    end
```

## 8. Assumptions, scope, and sources

- The roughly 99% value follows only in a finite model with two hypotheses, equal priors, and uniform birth-rank sampling. Changing the priors, reference class, or observer-selection rule can change the result. It is not a measured real-world probability of extinction.
- Gott’s delta-t argument is related to, but distinct from, the Doomsday Argument. It assumes a uniform observation time within an object’s duration; its 95% interval is conditional on that model. The Berlin Wall example is one retrospective case within the interval, not proof of calibration.
- The Population Reference Bureau’s estimate of about 117 billion births through 2022 depends on assumptions. The evidence that Homo sapiens has existed for at least about 300,000 years is based on fossils. The rounded rank and duration values here are illustrative, not exact individual ranks or forecasts.

[Nick Bostrom’s Doomsday Argument FAQ](https://anthropic-principle.com/faq/) · [J. Richard Gott, “Implications of the Copernican principle for our future prospects” (Nature, 1993)](https://doi.org/10.1038/363315a0) · [Population Reference Bureau: How Many People Have Ever Lived?](https://www.prb.org/news/how-many-people-have-ever-lived-on-earth/) · [Smithsonian: Homo sapiens](https://humanorigins.si.edu/evidence/human-fossils/species/homo-sapiens)

## 9. Conclusion: How Should We Face the Doomsday Argument?

The Doomsday Argument is a debate in probability theory and philosophy about observation selection and self-location. It does not establish a forecast of human extinction; its value is in examining the assumptions behind self-locating inference. Specific existential risks require separate, evidence-based assessment.
