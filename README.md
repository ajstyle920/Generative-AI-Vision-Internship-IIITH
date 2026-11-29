# Generative AI Vision Internship — IIITH

Repository containing the projects and technical assignments completed during the **Generative AI Internship**.

The work covers practical applications of **generative image generation, ComfyUI workflows, and domain-specific LLM fine-tuning using LoRA/PEFT**.

## Projects

### Assignment 01 — ComfyUI Image Generation

Built and experimented with a node-based image generation workflow using **ComfyUI**.

The workflow covers prompt conditioning, sampling, latent processing, VAE decoding, and image generation using a diffusion-based model.

The final workflow was configured and tested with **SDXL Turbo** for higher-quality image generation.

[View Assignment 01](Assignments/Assignment-01/)

### Assignment 02 — Logistics Domain Fine-Tuning

Fine-tuned **Qwen2.5-7B-Instruct** with 4-bit QLoRA on 1,800 synthetic logistics cases. On 100 held-out cases, fully correct structured answers increased from **33 to 65**. The assignment includes the runnable notebook, paired predictions and a task-by-task breakdown.

[View Assignment 02](Assignments/Assignment-02/) · [Try the demo in Colab](https://colab.research.google.com/github/ajstyle920/Generative-AI-Vision-Internship-IIITH/blob/main/Assignments/Assignment-02/Logistics_Domain_LoRA_Fine_Tuning.ipynb#scrollTo=logistics-demo) · [Download the offline demo (.zip)](https://github.com/ajstyle920/Generative-AI-Vision-Internship-IIITH/raw/refs/heads/main/Assignments/Assignment-02/demo/Logistics-Demo.zip)

## Technical Areas

- Generative AI
- Diffusion Models
- ComfyUI
- SDXL Turbo
- Large Language Models
- LoRA / PEFT
- 4-bit Quantization
- Unsloth
- Hugging Face Transformers
- PyTorch
- Domain-specific Fine-Tuning
- LLM Inference & Evaluation

## Repository Structure

```text
Generative-AI-Vision-Internship-IIITH/
│
├── Assignments/
│   ├── Assignment-01/
│   │   ├── ComfyUI_00001_.png
│   │   ├── ComfyUI_00002_.png
│   │   ├── Screenshot_2026-08-09...
│   │   └── README.md
│   │
│   └── Assignment-02/
│       ├── Logistics_Domain_LoRA_Fine_Tuning.ipynb
│       ├── demo/
│       ├── results/
│       └── README.md
│
└── .gitignore
```

Internship Focus:-
The internship focuses on applying modern generative AI techniques through hands-on experimentation with image generation pipelines and domain-adapted language models.

