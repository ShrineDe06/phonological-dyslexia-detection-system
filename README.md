# Phonological Dyslexia Detection System

## Overview

The Phonological Dyslexia Detection System is a computational framework designed to model and analyze cognitive patterns associated with phonological dyslexia.

The project integrates psycholinguistic feature engineering, dimensionality reduction, reaction-time simulation, grapheme–phoneme synchronization analysis, graph neural networks, and machine learning techniques to investigate reading-related impairments computationally.

Rather than serving as a clinical diagnostic tool, this system functions as a research-oriented simulation environment for studying phonological processing deficits and dyslexia-related behavioural characteristics.

---

## Research Motivation

Phonological dyslexia is characterized by difficulties in mapping written symbols (graphemes) to their corresponding sounds (phonemes), often resulting in impaired reading performance.

Traditional assessments rely heavily on behavioural observations and standardized testing. This project explores whether computational models can replicate known dyslexia-related phenomena such as:

- Delayed reaction times
- Increased reading errors
- Grapheme–phoneme desynchronization
- Lexical processing instability
- Phonological decoding difficulties

---

## Objectives

- Construct a psycholinguistically grounded lexical dataset.
- Measure orthographic complexity using lexical features.
- Simulate reading behaviour in typical and dyslexic populations.
- Model grapheme–phoneme synchronization deficits.
- Learn latent cognitive representations using Graph Neural Networks.
- Generate dyslexia-related risk indicators through machine learning methods.

---

## Dataset

### Primary Dataset

MRC Psycholinguistic Database

Features utilized include:

- Number of Letters
- Number of Phonemes
- Familiarity
- Concreteness
- Imageability
- Word Frequency
- Additional psycholinguistic attributes

### External Resources

- CMU Pronouncing Dictionary (CMUdict)
- NLTK Language Resources

---

## System Architecture

### Phase 1 – Lexical Data Preparation

- Dataset cleaning and preprocessing
- Removal of incomplete lexical entries
- Orthographic depth score generation
- Feature normalization

Output:
