---
title: "How Deep Learning Works: Learning and Representation in Neural Networks"
description: "An introduction to how neural networks learn, how major architectures differ, and how deep learning relates to computing resources—from perceptrons to Transformers."
date: 2026-10-02T02:39:59+09:00
lastmod: "2026-12-02T00:00:00+09:00"
slug: "deep-learning-neural-network-mechanism"
categories: ["technology", "ai"]
tags: ["tech", "deep-learning", "ai", "machine-learning"]
image: "eyecatch.jpg"
---

## Introduction: A Mechanistic Interpretation of Intelligence

The human brain is estimated to contain about 86 billion neurons. Although artificial neural networks borrow some names and ideas from biology, they are not simulators that reproduce the brain's electrical signals or learning process. Modern deep learning instead optimizes parameterized functions for tasks defined by data, learning useful representations that map inputs to outputs.

This article explains how neural networks learn representations from data, from the perceptron to Transformer models, and surveys their historical, mathematical, technical, and economic context.

## Chapter 1: Historical Background and the Dawn of Neural Networks

### The Birth and Limits of the Perceptron

The history of artificial neural networks dates back to the "perceptron" proposed by Frank Rosenblatt in 1957. The perceptron was a very simple linear classifier that weighted multiple inputs and fired (output became 1) only when their sum exceeded a certain threshold. This was the first mathematical model to mimic the behavior of biological neurons, and at the time, it was expected that it would "learn by itself, and eventually walk, talk, and self-reproduce."

However, a single-layer perceptron cannot represent problems that are not linearly separable, such as XOR (exclusive OR). Minsky and Papert's 1969 book *Perceptrons* mathematically analyzed limitations of this kind. Attributing the stagnation of neural-network research to this book alone is too simplistic; funding, computing capacity, and other factors also played a role.

### Breakthroughs with Backpropagation and Multi-layering

An important method for making multi-layer networks trainable is backpropagation, which uses the chain rule to calculate error gradients in reverse. Related ideas predate the 1980s, but Rumelhart, Hinton, Williams, and others demonstrated its effectiveness for learning and helped popularize it during that decade. Networks with hidden layers can represent more complex nonlinear functions than single-layer models, while practical deep learning also depended on improvements in data, computing resources, initialization, and optimization.

This allowed networks to acquire non-linear expressiveness, making complex pattern recognition possible. However, due to the computational limits of computers at the time and hurdles like the vanishing gradient problem (a phenomenon where the learning signal decays as layers get deeper), true "deep" learning had to wait several more decades and the evolution of hardware to become a reality.

## Chapter 2: The Mathematical and Physical Foundations of Deep Learning

### Activation Functions and the Introduction of Non-linearity

An important part of a neural network's ability to represent complex relationships is non-linearity. Many tasks involving images, audio, or language are difficult to classify or predict with a single linear transformation. Activation functions between layers give a network nonlinear expressive power.

In the past, sigmoid and tanh functions were mainstream, but they had the drawback of easily causing the vanishing gradient problem. In modern deep learning, ReLU (Rectified Linear Unit) and its derivatives are primarily used.

$$ f(x) = \max(0, x) $$

ReLU is computationally simple, and its gradient is preserved for positive inputs, which can help optimize deep networks compared with sigmoid-based functions. ReLU does not eliminate vanishing gradients or other training problems.

### Loss Functions and Gradient Descent: Exploring the Energy Landscape

Model learning is essentially an optimization problem of finding the parameters (weights and biases) that minimize the "Loss Function." From a physics perspective, this can be likened to a process where a ball rolls down toward the lowest valley (optimal solution) in a vast, high-dimensional "Energy Landscape."

Common approaches include gradient descent and its stochastic and mini-batch variants. Adaptive optimizers such as Adam and RMSprop are also widely used. The energy-landscape analogy is useful for intuition, but actual training is not simply a ball rolling downhill, and global optimality is generally not guaranteed.

### Data Representations and the Manifold Hypothesis

One explanation for how deep learning handles high-dimensional data such as images and language is the "manifold hypothesis." It suggests that, for at least some real-world data, observations do not spread uniformly throughout the ambient high-dimensional space but concentrate near lower-dimensional structure. It is not a theorem that applies to all data; its validity depends on the domain and dataset.

By stacking layers, a neural network transforms representations and can learn features that are useful to a later classifier. Describing this as gradually "untangling" a manifold is a useful intuition, but it does not guarantee that every layer behaves this way or that the final representation is always linearly separable.

## Chapter 3: Evolution of Architectures and How They Perceive the World

Deep learning has developed specialized architectures according to the nature of the data it handles.

### CNN (Convolutional Neural Networks): Perceiving Space

CNNs brought a revolution in image recognition. Inspired by the local receptive fields in the biological visual cortex, this model extracts features from images by repeating "Convolutional Layers" and "Pooling Layers."

```mermaid
graph TD
    A["Input Image (Pixels)"] -->|"Convolution"| B["Edge/Contour Detection (Low-level Features)"]
    B -->|"Convolution + Pooling"| C["Texture/Part Detection (Mid-level Features)"]
    C -->|"Convolution + Pooling"| D["Whole Object Recognition (High-level Features)"]
    D -->|"Fully Connected Layer"| E["Classification (e.g., Cat)"]
```

Convolution is translation-equivariant: shifting the input shifts the resulting feature map. Pooling, strides, and data augmentation can improve robustness to position changes, but CNNs are not generally guaranteed to recognize an object identically wherever it appears. AlexNet's large reduction in error at the 2012 ImageNet Large Scale Visual Recognition Challenge helped draw attention to deep CNNs.

### RNN and LSTM: Perceiving Time

RNNs (Recurrent Neural Networks) were designed to process "sequential data" where order matters, such as audio and text. They maintain past information in an internal state, but gradients or information can be difficult to preserve over long sequences. LSTM (Long Short-Term Memory) was designed to mitigate this problem. Its cell state and gates (forget, input, and output) regulate how information is retained and updated. LSTMs do not eliminate long-term dependency problems, but have been useful in machine translation, speech recognition, and other tasks.

### Transformer: Self-Attention and Contextual Relationships

Then, in 2017, the world was completely transformed by the paper "Attention Is All You Need" published by Google researchers. The Transformer model had arrived.

Transformers use self-attention to calculate relationships directly between positions in a sequence. The original encoder can compute across positions in parallel and represent long-range dependencies with short paths. An autoregressive decoder, however, masks future positions and generates tokens sequentially. Standard self-attention also requires computation and memory that grow substantially with sequence length, so long inputs require additional techniques. This does not mean that a model "fully understands" context as a human does.

Many large language models, including the GPT series, and some image-generation systems use Transformers. Not every state-of-the-art AI system is built on this architecture; other structures are also used depending on the task.

## Chapter 4: The Economic and Physical Infrastructure Supporting Deep Learning

### Scaling Laws

Scaling laws describe power-law-like relationships observed, under particular conditions and over measured ranges, between model scale, data, training compute, and loss. They do not mean that performance rises exponentially, and they are subject to constraints such as data quality, training methods, inference cost, and available compute. Later work also studied how to allocate a fixed compute budget between model size and training data. Scaling is one important research direction, not a replacement for improvements in algorithms or data.

### Computer Architecture and the Physics of Power

Deep learning has benefited from hardware suited to parallel computation, including GPUs and TPUs, as well as advances in memory, networking, and efficient numerical formats. Training and running large models can require substantial compute and electricity, making efficiency important. Quantum computers and neuromorphic chips are research areas, but they are not established as practical replacements for general-purpose deep learning, and a transition to them is not an imperative.

## Conclusion: AI and Our Future

Neural networks that began with the perceptron's simple mathematical model have developed into systems that work with language and images and are used in many fields, including scientific research. This does not show that these systems understand or create in the same sense as humans. Deep learning is a technical foundation where data, mathematics, software, computing hardware, and economic resources intersect.

Understanding how an AI system processes inputs to make predictions or generate outputs helps us assess both its capabilities and its limits. It is also a starting point for carefully considering similarities and differences between these systems and human intelligence.

## References

- Azevedo et al., [Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain](https://doi.org/10.1371/journal.pbio.1000047) (2009)
- Rumelhart, Hinton, and Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0) (1986)
- Glorot, Bordes, and Bengio, [Deep Sparse Rectifier Neural Networks](https://proceedings.mlr.press/v15/glorot11a.html) (2011)
- Bengio, Courville, and Vincent, [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) (2013)
- Hochreiter and Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) (1997)
- Krizhevsky, Sutskever, and Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html) (2012)
- Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)
- Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)
