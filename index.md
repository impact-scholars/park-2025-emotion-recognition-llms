---
title: "Toward Advancing Emotion Recognition in LLMs: A Comparative Study of Prompt Strategies, Few-Shot Learning, and Model Ensembling"
abstract: |
  Emotion recognition plays a critical role in enhancing human–computer interactions. This study benchmarks the performance of commercial (GPT-4o, Claude–3.5 Sonnet) and open-source (Llama 3.1, Qwen 2.5, Mistral, Gemma 3) large language models (LLMs) on the ISEAR dataset using five prompt strategies: no persona, baseline persona, zero-shot, few-shot, and retrieval-augmented generation (RAG). Structured prompting consistently improved classification accuracy, particularly for smaller open-source models, while commercial models remained robust even under minimal prompt settings. Challenging emotions such as guilt, shame, and disgust exhibited lower classification performance across models. Model ensembling further enhanced results, with the Qwen 2.5 14B ensemble achieving the highest macro-F1 score of 78.4%. These results highlight the effectiveness of structured prompt design and model aggregation in optimizing emotion recognition. Future directions include integrating dimensional emotion frameworks and multimodal signals to build more context-sensitive and resilient systems.
acknowledgements: |
  This work was supported by Neuromatch Academy through the Impact Scholars Program. A special thanks to Dr. Arasu Narayan for his essential guidance and assistance during this journey. His mentoring has played a crucial role in shaping our comprehension and progress, and his ongoing support has been a significant source of inspiration. We are genuinely thankful for the chance to gain knowledge from such a motivating mentor.
---

:::{important} Reconstructed paper
This is a reconstruction of a paper originally published on Zenodo. It was converted to this platform without the authors' direct input, and its layout differs from the original. The version of record is at <https://zenodo.org/records/15126322>.
:::

+++ {"part": "summary"}

![A six-panel comic. A cartoon researcher at a computer showing an F1 score of 62%: "Wow, you predict emotions without being trained?" Talking to a sad-looking colleague: "With real examples, model's really feeling now." In a suit, with the score at 73.2%: "The model's getting better with increasing size and information." "I'm satisfied now." The colleague: "Why do prediction scores differ by emotion?" A skeptical character beside GPT-4o, Claude 3.5 and Qwen 2.5 14B: "Combining these? That's smart... too smart." A glowing brain: "Ensemble + RAG, 78.4% F1. The final form." Caption: "Prompts aren't just instructions, they're emotional codes. Feed your model persona, definitions, few-shots and context."](ISP2025-Emotion-Recognition-LLMs-summary-public.png)

+++

# Introduction

Emotion recognition is essential for advancing human–computer interactions in fields such as virtual assistants, mental health tracking, and social robotics [@lefter2024]. Earlier approaches used manually engineered features and classical classifiers, which often failed to generalize across diverse texts [@asghar2017; @berka2020; @hung2023]. The advent of LLMs, such as GPT [@openai2024] and LLaMa [@touvron2023], has transformed the field by leveraging comprehensive pretraining on vast text corpora, enabling these models to capture subtle emotional nuances [@annepaka2025].

A key advancement is the emergence of zero-shot and few-shot emotion classification, where models use textual entailment to map text to established emotion labels without additional task-specific fine-tuning [@yin2019]. While zero-shot classification cuts compute, it hinges on sophisticated prompt engineering to optimize performance across models and datasets [@basile2021; @plazadelarco2022].

This study compares two commercial models (GPT-4o and Claude–3.5 Sonnet) with various open-source models (Llama 3.1, Qwen 2.5, Mistral, and Gemma 3) using the ISEAR dataset. We aim to assess each model's ability to classify text into one of seven emotional categories and evaluate the effectiveness of various prompt-based strategies, including not only zero-shot and few-shot classification but also more advanced approaches such as persona-based prompting and retrieval-augmented generation. Additionally, we explore model ensembling techniques to combine the strengths of individual models and further enhance performance.

# Methods

## Dataset

The ISEAR dataset [@scherer1994], derived from psychological research, contains self-reported emotional experiences from diverse cultural backgrounds. Each entry includes a brief narrative paired with one of seven emotion labels: joy, fear, anger, sadness, shame, guilt, and disgust. Its diverse, rich emotional expressions provide a realistic benchmark for evaluating LLMs in emotion classification. After filtering irrelevant and duplicate entries (see Supplementary Section 2), 7,328 ISEAR samples remained.

## Models

- Open-Source: Llama 3.1 (8B) [@grattafiori2024], Qwen 2.5 [@yang2024], Mistral (7B), Gemma 3
- Commercial: GPT-4o, Claude–3.5 Sonnet.

## Parameters

All experiments used a fixed seed (42) and temperature (0.1); full settings in Supplementary Section 3. Experiments were conducted without any additional task-specific fine-tuning.

## Prompt Engineering

All prompt strategies followed a shared structure with an instruction and output formatting, differing mainly in the inclusion of persona settings, emotion definitions, and few-shot examples as additional context. Detailed components and templates are provided in Supplementary Section 5 and 6.

## Experimental Setups

We conducted four experiments to investigate how prompt engineering, model size, emotion specificity, and ensembling affect LLM-based emotion recognition. All prompt strategies shared a core template (Instruction and Output format) and gradually added.

### Prompt Strategies

Three open-source LLMs of similar size (Llama 3.1, Qwen 2.5, Mistral; ≈ 7B parameters) were each run under five prompting setups (No Persona, Persona Baseline, Zero-Shot, Few-Shot, RAG) on ISEAR dataset, measuring macro precision, recall, and F1- score. This experiment was designed to assess how prompt structure impacts model performance.

### Model Size Effects

Prompt strategies were repeated at three different model sizes of Gemma 3 (1B, 4B, 12B) and Qwen 2.5 (1.5B, 7B, 14B) to assess how performance gains vary with model scale, including comparisons against large commercial models such as GPT-4o and Claude–3.5 Sonnet. This provided insights into how model size influences the effectiveness of prompt strategies.

### Emotion-Specific Analysis

Class-wise metrics with error bars and confusion matrices were analyzed to identify specific emotion challenges. The unknown ratio (invalid rate) measures instances where the LLM-generated output did not conform to the specified structured format, such as the designated emotion classes.

### Ensembling

We employed a prompt-level Mixture of Agents (MoA) technique to combine model outputs.

a) Proposer Phase:\
Two models (Model A and Model B) independently generated responses to the same input prompt.

b) Aggregator Phase:\
A third model (Model C) received a combined prompt containing the original user query, the raw outputs from Models A and B, and an additional instruction (e.g., "Synthesize the best elements from both responses").\
The final output was generated by Model C through prompt-guided synthesis of the provided responses.

See Supplementary Section 6.6 for details.

## Evaluation Metric

Precision, recall, and F1 score were computed for each emotion class. Final comparisons were based on the macro-averaged F1 score, treating all classes equally.

# Results

We evaluated the performance of multiple leading large language models—Llama 3.2, GPT–4o, Claude–3.5 Sonnet, Gemma 3, Mistral and Qwen 2.5—using the ISEAR dataset for categorical emotion classification. Additionally, five prompt strategies —No Persona, Persona Baseline, Zero-Shot, Few-Shot, and RAG—were tested. ([](#fig-results))

## Prompt Strategy Variation

Across all three 7B open-source LLMs, performance improved steadily as more contextual information was incorporated into the prompts. Removing Persona instructions ("No Persona") resulted in the lowest macro-F1 scores, while RAG retrieval consistently produced the highest gains, surpassing the 60% baseline. This demonstrates the significant impact of contextual information on emotion classification ([Figure 1b](#fig-results)).

## Model Size Effects

Larger models exhibited smaller returns from advanced prompt strategies. The relative improvements from Few-Shot and RAG decreased with increasing model size—an effect most notable in commercial LLMs—although absolute performance remained high. This suggests that larger models already capture emotional nuances well through extensive pretraining, reducing the need for additional prompt guidance ([Figure 1c](#fig-results)).

## Specific Emotion Performance

Subtle emotions such as disgust, shame, and guilt showed unique prediction patterns, with the lowest F1 scores and highest invalid prediction rates. For instance, in the Gemma 3 12B model, these three emotions showed notably lower performance scores as represented in the blue bar graph ([Figure 1d](#fig-results), center), where scatter dots represent different prompting conditions with error bars denoting standard error (STDE). These emotions were also frequently misclassified, as evident from the confusion matrices and associated red bar graphs representing unknown ratio ([Figure 1d](#fig-results), right). The error rates notably exhibited inverse patterns relative to correct predictions, highlighting systematic difficulties in distinguishing these particular emotional states. These emotions often overlap or are confused with one another, and their nuances may be difficult to capture through text alone. Complete results for all models are available in [Supplementary Figures 1a and 1b](#fig-supp-class-level).

## Ensemble Improvements

To identify the highest-performing models, we conducted a detailed review of results across emotion classes and averaged metrics. Two model-prompt combinations demonstrated superior performance: GPT-4o with RAG (achieving F1 scores of 96.1 for joy, 71.6 for anger, 74.6 for disgust, and 67.5 for shame, with a macro-average F1 of 78.0) and Claude 3.5 Sonnet (achieving F1 scores of 78.2 for sadness and 75.9 for guilt, with a macro-average F1 of 78.2) as shown in [Figure 1f](#fig-results) and detailed in [Supplementary Figure 1c](#fig-supp-class-level).

We tested whether open-source models benefit from commercial outputs by including top model predictions in their prompts during ensemble experiments.

Combining GPT-4o and Claude-3.5 achieved a >6% absolute gain in macro-F1, with the Qwen 2.5 14B as an aggregator reaching the highest macro-F1 of 78.4%, demonstrating the effectiveness of model ensembling. The ensemble approach was able to leverage the strengths of each model, combining them in complementary ways to enhance overall performance ([Figs. 1e–f](#fig-results)).

:::{figure} figures/figure-1.png
:label: fig-results
:alt: Six panels. (a) The five prompt configurations as coloured blocks: Instruction, Persona, Definition, Context or RAG examples, Output format. (b) Bar charts of precision, recall and F1 for Llama 3.1 8B, Qwen 2.5 7B and Mistral 7B under the five prompts. (c) The same bar charts for Gemma3 1B, 4B and 12B, Qwen 2.5 1.5B, 7B and 14B, GPT-4o and Claude 3.5 Sonnet. (d) For Gemma3 12B, a normalized confusion matrix, per-emotion precision, recall and F1 bars, and unknown-ratio bars per emotion and prompt. (e) Flow diagram: GPT-4o and Claude-3.5 outputs feed an ensembling prompt whose result Gemma-3 or Qwen-2.5 turns into the final prediction. (f) Table of per-emotion and macro F1 for six model and prompt conditions, best values in green and worst in red.

Comparative emotion-classification experiments across prompt strategies, model sizes, and ensemble methods.
**(a) Prompt configurations.** Five prompt strategies were mainly experimented. They share a core Instruction + Output template. Added components are Personas, Definitions, few-shot examples, and RAG-retrieved examples. **(b) 7B-model performance.** Macro-averaged precision, recall, and F1 for Llama3.1, Qwen2.5, and Mistral under No-Persona, Baseline, Zero-Shot, Few-Shot, and RAG prompts. Light-blue = No Persona; blue = Baseline/Zero-Shot/Few-Shot; purple = RAG. Red dotted line = 60% baseline. **(c) Model-size effects.** Relative gains from the same five prompts, shown for Gemma3 and Qwen2.5 at 7B, 12B, and larger scales. Larger models show reduced incremental benefit, though RAG still gives the biggest absolute lift. **(d) Class-level analysis (Gemma3 12B).** (Left) Normalized confusion matrix. (Center) Precision, recall, and F1 by emotion (error bars = SE; scatter dots = prompt variants). (Right) Unknown-prediction rate by emotion and prompt. **(e) Ensemble pipeline.** GPT-4o and Claude-3.5 outputs feed into an ensembling prompt (pairwise comparisons + confidence weighting), yielding a JSON response that Gemma3 12B or Qwen2.5 14B converts into the final label. **(f) Detailed F1 results.** Class-wise and macro-F1 for six conditions: GPT-4o (RAG), Claude-3.5 (RAG), Qwen2.5 14B (RAG), Gemma3 12B (RAG), and their respective ensembles. Best scores are **green**, worst are **red**.
:::

# Discussion and Conclusion

This study highlights the effectiveness of structured prompt engineering in enhancing LLM-based emotion recognition. Open-source models steadily improved as components such as Persona instructions, Emotion Definitions, and RAG-retrieved examples were incorporated, whereas commercial models demonstrated robust performance even with simpler prompts, reflecting the advantages of extensive pretraining and fine-tuning.

Guilt, shame, and disgust remain the hardest classes, likely due to their overlap and contextual nuances, further complicating the model's ability to learn consistent patterns.

Although large commercial models consistently outperformed open-source counterparts in absolute terms, the combination of structured prompt design and model ensembling proved highly effective in narrowing the performance gap. Ensemble methods further enhanced classification accuracy, with the Qwen 2.5 14B ensemble achieving the highest macro-F1 score of 78.4%, demonstrating the benefits of combining model strengths.

# Future Works

Hybrid Strategies: Combine prompt engineering with PEFT (LoRA/Adapters) for targeted adaptation.

Reasoning-Augmented Prompting: Explore reasoning-augmented prompting (CoT, ReACT) for nuanced emotions.

Diverse Dataset Evaluation:Evaluate on diverse, multimodal datasets (e.g., GoEmotions, audio/video).

Dimensional Emotion Modeling: Moving beyond categorical classification toward dimensional emotion modeling—such as the Arousal–Valence frameworks—can offer a richer understanding of emotional expressions, enabling models to capture the continuous nature of human emotions more accurately.

Multimodal Integration: Developing multimodal approaches that combine text, voice, and image data for emotion recognition would enable more comprehensive and accurate emotional analysis.
