---
title: 'What is the Birthday Paradox? Why the Probability of Shared Birthdays Exceeds 50% with 23 People'
slug: "バースデイParadoxとは"
date: 2024-04-02T01:20:50+09:00
tags: ["Mathematics", "Paradox"]
draft: false
math: true
image: "img.webp"
categories: ["math-cryptography-quantum"]
description: 'If 23 people gather, is the probability of someone having the same birthday over 50%!? We explain the counterintuitive and fascinating phenomenon known as the ''Birthday Paradox'' in an easy-to-understand way, using mathematical reasons and formulas. Let''s experience the wonder of probability.'
---

## Do you know the Birthday Paradox?

Let me tell you a slightly mysterious story.
How many people do you think need to gather for the "probability of people having the same birthday" to become high?

For example, a year has 365 days, so when you're told "if 23 people gather, the probability of someone sharing a birthday is over 50%"... it feels somewhat counterintuitive, right?

But this is **actually over 50%.**


Read the full derivation: [Birthday paradox: full explanation](/en/p/birthday-paradox/)
---

## Why does this happen?

This phenomenon is called the "Birthday Paradox".
Its name contains "paradox", but there is a proper mathematical reason for it.

When the number of people is "n", the **probability that no one shares a birthday** can be calculated with the following formula:

This calculation assumes independent birthdays, each equally likely on any of 365 days, and ignores leap day. Real birth dates are not perfectly uniform across the calendar.

1 ≤ n ≤ 365:

```text
P(No one shares) = 365/365 × 364/365 × 363/365 × ... × (365 - n + 1)/365
```

For n > 365, the probability of a match is 1.

By subtracting that from 1, you get the "probability of sharing a birthday with someone".

---

## Looking at the results...

| Number of People | Probability of people having the same birthday |
| --- | ------------------ |
| 10 people | Approx. 11.7% |
| 20 people | Approx. 41.1% |
| 23 people | **Approx. 50.7% (Focus here!)** |
| 30 people | Approx. 70.6% |
| 70 people | **A whopping approx. 99.9%!** |

In other words, with just **23 people**, there is a more than half chance that someone will share a birthday.
It seems like this could apply quite often in a school class or a workplace meeting, right?

---

The event is a match between any pair in the group, not a match with one particular person. There are 253 possible pairs among 23 people. With more than 365 people, a match is guaranteed by the pigeonhole principle.

## Conclusion: The gap between intuition and mathematics is interesting

The "Birthday Paradox" is an interesting example where our intuition and actual mathematical probabilities diverge.
Knowing this kind of story might make for lively small talk or a fun quiz!

---

## Reference Links

- [Columbia University: The birthday problem (uniform 365-day model and 23-person calculation)](https://www.cs.columbia.edu/~gtchuang/discrete/lectures/Lecture17.pdf)
- [Wolfram MathWorld: Birthday Problem (general formula and assumptions)](https://mathworld.wolfram.com/BirthdayProblem.html)
