# Logistics assistant

A dispatcher sees a failed delivery and an unconfirmed receiving appointment. Who should they contact first? This project fine-tunes Qwen2.5-7B-Instruct to read a shipment or inventory record, apply its business rule, and explain a decision.

**On 100 held-out synthetic cases, fine-tuning increased fully correct answers from 33 to 65.** Each case requires two fields, such as the contact and escalation priority, or the reorder decision and quantity.

## Try the demo

[Open the demo in Colab](https://colab.research.google.com/github/ajstyle920/Generative-AI-Vision-Internship-IIITH/blob/main/Assignments/Assignment-02/Logistics_Domain_LoRA_Fine_Tuning.ipynb#scrollTo=logistics-demo) · [Download the offline demo (.zip)](https://github.com/ajstyle920/Generative-AI-Vision-Internship-IIITH/raw/refs/heads/main/Assignments/Assignment-02/demo/Logistics-Demo.zip)

Unzip **Logistics-Demo.zip** and double-click **Logistics-Demo.html**. Pick any of the 100 saved cases to compare the original and fine-tuned answers to the same question. Once downloaded, the demo works offline without a GPU.

In Colab, run the final cell once to browse the saved cases. To ask a new question, use a GPU session with the trained model loaded.

## What changed after fine-tuning?

| Held-out task | Original | Fine-tuned |
|---|---:|---:|
| Choose whom to contact and when to escalate | 3/10 | 10/10 |
| Explain a shipment delay | 5/10 | 9/10 |
| Decide whether and how much to reorder | 0/10 | 5/10 |
| Estimate the arrival time | 0/10 | 2/10 |
| **All ten tasks** | **33/100** | **65/100** |

In the investigation case shown in the demo, both models chose the receiver and escalated. The receiver's appointment was unresolved, and the 24 hours since the last update had reached the escalation threshold. Both answers earned full field credit.

Arithmetic remained a weakness. In one ETA case, the tuned model correctly added 255 minutes of driving and 30 minutes of dwell time. Starting at 17:15, it predicted **21:15**. The correct arrival was **22:00**. That answer earned one of two fields. The grader checks decision fields automatically. Explanations need separate review.

[All task scores](results/accuracy_by_task.csv) · [Results chart](results/accuracy_by_task.png) · [All 200 model responses](results/predictions.jsonl)

## How the experiment ran

1. Generated 2,000 fictional logistics cases with reference answers derived from their records. Split them into 1,800 training, 100 validation and 100 test cases. Test questions use held-out wording.
2. Recorded the untuned model's answers, then trained a 4-bit QLoRA adapter for one epoch. Training updated 40.4 million parameters over 225 steps on a Tesla T4 and took 25.6 minutes.
3. Selected the adapter using validation loss and tested it on the same 100 questions with the same decoding settings. The tuned model got 65 fully correct, 15 partly correct and 20 wrong.

To reproduce the run, open the notebook in Colab, select a T4 GPU, and run the experiment from the top. It builds the dataset, trains the adapter, evaluates both models and exports the results.

[Training notebook](Logistics_Domain_LoRA_Fine_Tuning.ipynb) · [Run configuration](results/run.json) · [Training log](results/training_log.json)
