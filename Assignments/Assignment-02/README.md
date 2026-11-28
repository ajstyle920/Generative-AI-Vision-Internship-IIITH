# Assignment 02 — Fine-tuning a logistics assistant

Can a small adapter help Qwen interpret shipment records and inventory decisions? On the same 100 held-out synthetic cases, Qwen2.5-7B-Instruct answered both required fields correctly on **33 cases before fine-tuning and 65 after**. Of the 100 cases, 33 became fully correct and one previously correct answer regressed.

[Open the notebook in Colab](https://colab.research.google.com/github/ajstyle920/Generative-AI-Vision-Internship-IIITH/blob/main/Assignments/Assignment-02/Logistics_Domain_LoRA_Fine_Tuning.ipynb) · [Browse the notebook on GitHub](Logistics_Domain_LoRA_Fine_Tuning.ipynb) · [View the paired predictions](results/predictions.jsonl)

## Try the demo

Pick a case to see how the trained assistant answered a real test prompt from the synthetic benchmark. The questions below are shortened for readability. The model explanations and grades come from the completed run.

<details>
<summary>Shipment delay</summary>

A shipment promised on February 15 arrived on February 17. An incomplete document pack blocked filing. What caused the delay, and how late was it?

**Saved model answer** · Delivery was 2 days after promise. Missing paperwork prevented timely clearance.

**Reference** · Delivery was 2 days after promise. Missing paperwork prevented timely clearance.

**Field score** · Correct

</details>

<details>
<summary>Inventory count</summary>

The warehouse counts 1,168 units. Its system shows 1,161 at the same cutoff. What variance should the supervisor record?

**Saved model answer** · 1168 − 1161 = 7 units. The count alone cannot establish a cause.

**Reference** · 1168 − 1161 = 7 units. The count alone cannot establish a cause.

**Field score** · Correct

</details>

<details>
<summary>Delivery ETA</summary>

At 17:15 the driver has 255 minutes of driving and 30 minutes of dwell time left. When should dispatch expect delivery?

**Saved model answer** · 255 + 30 = 285 minutes after 2026-01-12 17:15, giving 2026-01-12 21:15.

**Reference** · 255 + 30 = 285 minutes after 2026-01-12 17:15, giving 2026-01-12 22:00.

**Field score** · Partly correct

</details>

[Open the interactive case explorer in Colab](https://colab.research.google.com/github/ajstyle920/Generative-AI-Vision-Internship-IIITH/blob/main/Assignments/Assignment-02/Logistics_Domain_LoRA_Fine_Tuning.ipynb#scrollTo=logistics-demo). Run only the final cell. The explorer uses saved responses and works on a CPU. For fresh model output, use the logistics question cell in a trained GPU session.

## What the assistant does

A dispatcher supplies a record and an operating rule. The assistant returns two decision fields and a short explanation. For example, a shipment promised on February 15 arrived on February 17. The exception log recorded missing documents. Both models correctly identified the paperwork issue and the two-day delay.

## Results

| Model | Fully correct | Partly correct | Wrong |
|---|---:|---:|---:|
| Original Qwen2.5-7B-Instruct | 33 | 26 | 41 |
| Same model with the trained adapter | 65 | 15 | 20 |

![Percentage of cases with both required fields correct, by task](results/accuracy_by_task.png)

Each task has ten test cases. Investigation decisions improved from 3/10 to 10/10, reorder decisions from 0/10 to 5/10, and ETA estimates from 0/10 to 2/10. The grader checks the two requested fields in a JSON object. Explanations require separate review. In one reorder case, the tuned model correctly recommended zero units but wrote that 44 × 6 + 40 equals 284. The correct intermediate value is 304. This case earned full field credit and illustrates the limits of the metric.

[Per-task scores](results/accuracy_by_task.csv) · [Grade counts](results/grade_counts.csv)

## Data and training

The notebook generates 2,000 fictional records across shipment delays, arrival variance, reorder quantity, stockout exposure, inventory discrepancies, carrier SLA performance, ETA, routing, investigations and warehouse bottlenecks. A fixed seed produces 1,800 training records, 100 validation records and 100 held-out test records. Each task reserves a question phrasing for testing. Both models receive the same test prompts and greedy decoding settings.

| Setting | Completed run |
|---|---|
| Model | Qwen2.5-7B-Instruct, 4-bit |
| Trainable weights | 40,370,176 adapter parameters across attention and MLP projections |
| LoRA rank / alpha | 16 / 16 |
| Objective | Supervised fine-tuning on assistant responses |
| Training | One epoch, 225 updates, effective batch 8 |
| Hardware and time | One Tesla T4, 25.6 minutes for training |
| Peak reserved training memory | 6.414 GiB |
| Selected checkpoint | Step 225, validation loss 0.01924 |

[Run metadata and exact model revision](results/run.json) · [Training and validation log](results/training_log.json)

## Reproduce the experiment

Open the Colab link above, select a T4 GPU and run the 12 experiment cells. The notebook generates and checks the data, scores the untuned model, trains the adapter, evaluates both models and exports a ZIP. The final archive includes the adapter weights, tokenizer, environment versions, predictions and chart. The results above are from the completed run on the recorded model revision.
