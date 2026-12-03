---
name: explain-for-understanding
description: Explain complex topics or model outputs through clear text, diagrams, interactive HTML, or custom explainer videos. Use when the user needs to understand, inspect, or oversee complex work.
---

# Explain for Understanding

Create a tailored explanation that helps the user understand a topic or inspect work produced by a model. Choose the medium around what the user needs to grasp. A custom artifact can be useful even if it will be used only once.

## Choose a medium

Honor the user's requested format, language, audience, and depth. Otherwise, identify the main obstacle to understanding and choose a suitable medium:

| Understanding need | Useful medium |
| --- | --- |
| A definition, short answer, or sequence of instructions | Clear text |
| Relationships, structure, components, or a process | Diagram or image |
| Changing parameters, comparing scenarios, or exploring behavior | Interactive HTML |
| Motion, temporal change, or a staged explanation with narration | Explainer video |

These are options, not a mandatory progression. Prefer a short answer when it fully resolves the question. When a richer artifact would materially help, create it with the tools available. Do not make the user choose among formats when the task gives enough information to choose one.

## Clear writing

For English technical explanations, aim for an ASD-STE100-inspired style: roughly "80% of the way to ASD-STE100." Use short sentences, common words, active voice, one action per instruction, and consistent terms for the same concept. Define necessary technical terms. Preserve conditions, uncertainty, and causal relationships.

Apply these clarity principles in other languages without claiming ASD-STE100 compliance. Use stricter controlled English when explicitly requested; do not label an informal adaptation as compliant with the full standard.

## Diagrams and images

Use spatial organization to show the relationships that prose makes hard to follow. Label components and arrows so the reader can understand the diagram without a long accompanying explanation. Pick a diagram tool or image generator appropriate to the content and available environment. Preserve exact labels and relationships for technical diagrams.

## Interactive HTML

Build a usable page that answers the specific question. Use layout, animation, and interaction to reveal how the concept works. For example, a learning-rate explanation can let the user change the rate and see the resulting descent trajectory.

Give controls clear labels, meaningful defaults, and visible feedback. State assumptions and units for simulations. Prefer a self-contained HTML file when practical, so the user can open it locally. Deliver the working artifact with a brief explanation of what to explore.

## Explainer videos

Create a topic-specific explanation with a coherent visual sequence and narration when requested or useful. If the user asks for a 3b1b-style explanation, use mathematical visualization, progressive construction, and synchronized explanation as the design cues.

Choose animation and rendering tools available in the environment. Use ElevenLabs for narration when the user requests it and provides an authorized key. If narration access is unavailable, use a suitable local or free alternative when available; otherwise deliver the visual explanation and identify the missing narration. Do not present a storyboard or script as a rendered video.

## Preserve meaning and deliver

Ground the explanation in the supplied material. Distinguish source facts from assumptions and illustrative models. For oversight tasks, make the result, reasoning, and consequential uncertainty easy to inspect.

Deliver the actual artifact when the environment supports it. State any limitation that prevents completion and provide the closest useful deliverable. Keep the accompanying message brief and explain how to open or use the result.

Inspired by [Andrej Karpathy's post on understanding model outputs](https://x.com/karpathy/status/2105819303471976479).
