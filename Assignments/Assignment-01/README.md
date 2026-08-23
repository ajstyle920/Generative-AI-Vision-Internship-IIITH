# Assignment 01 — Local AI Image Generation with ComfyUI

## Overview

This assignment introduces a node-based workflow for local generative image synthesis using **ComfyUI**.

The objective was to understand the structure of a modern diffusion-based image-generation pipeline, configure the workflow locally, experiment with model selection and text conditioning, and generate high-quality visual outputs from natural-language prompts.

The implementation was performed locally through ComfyUI, providing direct visibility into the individual stages of the generation pipeline rather than treating image generation as a black-box operation.

---

## Objective

The assignment focused on:

- Setting up and working with ComfyUI for local inference
- Understanding node-based generative AI pipelines
- Working with diffusion-model components
- Controlling image generation through text conditioning
- Understanding latent representations and the denoising process
- Exploring model selection and its effect on generation quality
- Producing and evaluating visual outputs

---

## Technology Stack

| Component | Technology |
|---|---|
| Generation Framework | ComfyUI |
| Generative Model | Stable Diffusion XL (SDXL) |
| Text Conditioning | CLIP |
| Sampling | KSampler / Sampler |
| Latent Decoding | VAE |
| Execution | Local inference |
| Interface | ComfyUI node graph |

---

## Workflow Architecture

The generation pipeline follows the general diffusion workflow:

```text
Text Prompt
     ↓
CLIP Text Encoding
     ↓
Conditioning
     ↓
Diffusion Sampling
     ↓
Latent Representation
     ↓
VAE Decode
     ↓
Generated Image

## Model & Generation Configuration

The workflow was configured around **Stable Diffusion XL (SDXL)** for the final generation.

SDXL was selected to explore a more computationally demanding diffusion model capable of producing detailed compositions, stronger visual structure, and richer scene generation.

The workflow was modified from the initial ComfyUI example to experiment with model configuration, prompt conditioning, sampling, and the overall image-generation pipeline.

---

## Prompt Engineering

The generation was driven through a cinematic urban-scene prompt describing a futuristic city environment with:

- High-rise architecture
- Dramatic atmospheric lighting
- Neon illumination
- Wet and rainy streets
- Cinematic photographic aesthetics
- Dense urban infrastructure
- Long-exposure traffic effects

The prompt was supplied through the **CLIP Text Encode** stage of the ComfyUI workflow, allowing the text representation to condition the diffusion process.

---

## Generation Pipeline

### 1. Text Conditioning

The natural-language prompt is processed through the **CLIP text encoder**.

The text is converted into a representation that can be interpreted by the diffusion model and used to guide the generated image toward the requested semantic concepts.

### 2. Latent Initialization

The workflow begins with a latent representation that provides the starting point for the diffusion process.

Instead of directly generating pixels, the model operates within a compressed latent space, making the generation process more computationally efficient.

### 3. Diffusion Sampling

The sampler performs the iterative denoising process.

Starting from the initial latent representation, the sampler progressively removes noise while using the text conditioning to guide the image toward the desired composition.

### 4. VAE Decoding

The resulting latent representation is passed through the **VAE Decoder**.

The VAE converts the latent representation back into an image in pixel space.

### 5. Final Image

The decoded output represents the final generated image produced by the ComfyUI workflow.

---

## Results

### Generated Output 01

![Generated Output 01](./ComfyUI_00001_.png)

### Generated Output 02

![Generated Output 02](./ComfyUI_00002_.png)

The outputs demonstrate the ability of the configured workflow to generate detailed futuristic metropolitan scenes with high-rise architecture, multilane roads, traffic, atmospheric lighting, and cinematic visual characteristics.

---

## ComfyUI Workflow

The following screenshot documents the node-based workflow used during the assignment.

![ComfyUI Workflow](./Screenshot%202026-08-09%20at%2010.24.08%20PM.png)

The workflow exposes the major stages of the generation pipeline, including text conditioning, sampling, latent processing, and VAE decoding.

---

## Key Technical Concepts

### Diffusion-Based Generation

The workflow follows the diffusion paradigm, where a noisy latent representation is progressively transformed into a structured image under the guidance of textual conditioning.

### Latent Space

The generation process operates primarily within a compressed latent representation rather than directly manipulating individual pixels.

### Text Conditioning

CLIP provides the semantic representation that allows the generative model to associate the textual prompt with visual concepts during denoising.

### Sampling

The sampler controls the iterative denoising procedure that transforms the initial noisy latent representation into the final structured representation.

### VAE

The Variational Autoencoder provides the transformation between the latent representation and the final image representation.

### Node-Based AI Workflows

ComfyUI exposes the individual stages of inference as interconnected nodes, allowing the generation pipeline to be inspected, modified, and extended at a granular level.

---

## Learning Outcomes

Through this assignment, I gained practical exposure to:

- Local execution of generative AI models
- Diffusion-based image generation
- Stable Diffusion XL
- Prompt-to-image generation
- CLIP-based text conditioning
- Latent-space image synthesis
- Diffusion sampling and denoising
- VAE-based image decoding
- Node-based generative AI workflow design
- Model configuration and experimentation

---

## Assignment Status

**Completed**

This assignment established a practical foundation in local generative AI workflows and provided hands-on experience with the architecture behind modern text-to-image generation systems.
