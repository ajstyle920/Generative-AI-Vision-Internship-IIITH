# Fine-tuning Qwen for logistics operations

A shipment is three days late. Dispatch can see the promised date and the delivery date, but can it tell the customer *why* the shipment was late? If the carrier recorded a customs hold, the team can report that. If the only evidence is a late delivery scan, the cause is still unknown.

This assignment fine-tunes **Qwen2.5-7B-Instruct** to answer questions like this from a supplied logistics record. Each question includes the facts, the rule the team follows, and the decision it needs. The experiment asks whether the same model makes better decisions after seeing worked logistics examples.

**On 100 held-out synthetic cases, the original model got 33 fully correct. After fine-tuning, it got 65 fully correct, a gain of 32 percentage points.** The biggest improvement was deciding whom to contact and when to escalate. Estimating arrival times remained the weakest task.

## Try the completed project

- **Browse the results on your laptop.** Download the ZIP, unzip it, and double-click **Logistics-Demo.html**. Choose a task and a case to see the shipment facts, compare both models’ saved answers, and check them against the reference. All 100 cases work offline. [Download the offline demo (.zip)](https://github.com/ajstyle920/Generative-AI-Vision-Internship-IIITH/raw/refs/heads/main/Assignments/Assignment-02/demo/Logistics-Demo.zip)
- **Browse the results in Colab.** Run the final cell once. A CPU runtime is enough for the saved examples. For a new question, use a GPU session with the trained model loaded. [Open the demo cell in Colab](https://colab.research.google.com/github/ajstyle920/Generative-AI-Vision-Internship-IIITH/blob/main/Assignments/Assignment-02/Logistics_Domain_LoRA_Fine_Tuning.ipynb#scrollTo=logistics-demo)

## A shipment both models had to assess

In test case **TEST-ETA-009**, a truck travelling from Sharjah to Ajman passed its last checkpoint at **12:30**. It still had **195 minutes of driving** and **120 minutes of planned waiting**. Dispatch asked what arrival time to communicate. The operating rule counted both driving and waiting.

| Answer | Time remaining | Arrival time | Grade |
|---|---:|---:|---|
| Original Qwen | 195 min | 14:45 | Wrong |
| Fine-tuned Qwen | 315 min | 17:45 | Correct |
| Reference calculation | 195 + 120 = 315 min | 12:30 + 5 h 15 min = 17:45 | |

The original answer left out the wait. The tuned answer included it, giving dispatch an ETA two hours later. You can find this exact record and both responses in the demo under the ETA task.

## How the dataset was built

A Python generator creates **2,000 fictional cases across ten tasks**. For a reorder case, for example, it supplies daily demand, supplier lead time, safety stock, stock on hand, and confirmed inbound units. The reference order covers demand during lead time plus safety stock, subtracts units already available or inbound, and bottoms out at zero. This gives each example a quantity the grader can check.

| Split | Cases | Purpose |
|---|---:|---|
| Training | 1,800 | Teach the model using worked examples |
| Validation | 100 | Choose the adapter checkpoint with the lowest validation loss |
| Test | 100 | Compare both models on the same ten cases per task |

The notebook checks for repeated case IDs and record fingerprints across splits and independently checks the reference calculations. The test split reserves different question wording and selected event notes. All three splits come from the same generator, so the results describe performance on these defined tasks. Performance on real shipment records remains unmeasured.

## How fine-tuning worked

1. **Record the starting point.** The notebook loads the instruction-tuned Qwen model with Unsloth and saves its answers to all 100 test questions before adding an adapter.
2. **Train the adapter.** QLoRA keeps the original model weights frozen in 4-bit form and trains small sets of additional weights in the attention and feed-forward layers. The model sees the full conversation, but the training loss counts only the reference answer tokens.
3. **Choose a checkpoint and repeat the test.** The notebook tracks validation loss during training. It loads the best adapter and asks the same questions again with the same decoding settings. Both sets of responses are saved for inspection.

| Setting | Completed Colab run |
|---|---|
| Hardware | NVIDIA Tesla T4 |
| LoRA rank / alpha | 16 / 16 |
| Trainable parameters | 40,370,176, about 0.53% of the model |
| Training schedule | 1 epoch, 225 optimizer steps, effective batch size 8 |
| Selected checkpoint | Step 225, validation loss 0.0192 |
| Training time | 25.6 minutes for training alone |
| Peak GPU memory reserved during training | 6.414 GiB |

[Run configuration and model revision](results/run.json) · [Training and validation log](results/training_log.json)

## How answers were scored

Each task has **two required decision fields**. An ETA needs an arrival timestamp and the number of minutes remaining. An investigation needs the first contact and the escalation priority. Both fields must match the reference for full credit. One match earns partial credit. Zero matches or an unreadable JSON answer earns no credit. The written explanation is available for human review and does not contribute to the automatic score.

| Model | Fully correct | Partly correct | Wrong |
|---|---:|---:|---:|
| Original Qwen | 33 | 26 | 41 |
| Fine-tuned Qwen | 65 | 15 | 20 |

### Fully correct answers by task

| Business decision | Original | Fine-tuned |
|---|---:|---:|
| Classify a delivery as early, late, or on time | 7/10 | 10/10 |
| Score a carrier against its on-time service target | 1/10 | 4/10 |
| Reconcile a physical count with recorded inventory | 9/10 | 10/10 |
| Identify the documented cause and length of a delay | 5/10 | 9/10 |
| Estimate arrival from driving and waiting time | 0/10 | 2/10 |
| Choose the first investigation contact and escalation priority | 3/10 | 10/10 |
| Decide whether to reorder and how many units to buy | 0/10 | 5/10 |
| Select a route that meets the load and deadline | 4/10 | 5/10 |
| Calculate the shortage before the next receipt | 3/10 | 6/10 |
| Identify the warehouse station with the fastest-growing backlog | 1/10 | 4/10 |
| **All cases** | **33/100** | **65/100** |

![Fully correct answers by task, before and after fine-tuning](results/accuracy_by_task.png)

The successful ETA example above was one of only two that the tuned model solved completely. In **TEST-ETA-002**, it correctly added 255 minutes of driving and 30 minutes of waiting to get **285 minutes**. It then added those minutes to **17:15** and reported **21:15**. The correct arrival was **22:00**, so the answer earned partial credit. In practice, a dispatcher would still need to verify the timestamp before passing it on to a customer.

[Task scores (CSV)](results/accuracy_by_task.csv) · [Grade counts (CSV)](results/grade_counts.csv) · [All 200 responses, references, and field checks (JSONL)](results/predictions.jsonl)

## Reproduce the experiment

1. Open the notebook in Colab and select **Runtime → Change runtime type → T4 GPU**.
2. Run the notebook from the top. It installs Unsloth, generates and checks the dataset, records the original answers, trains the adapter, and runs the comparison.
3. Download the exported ZIP before the runtime expires. It contains the selected adapter, tokenizer, predictions, and training records. To try your own case in that session, provide its facts and the rule the model should apply.

[Open the training notebook in Colab](https://colab.research.google.com/github/ajstyle920/Generative-AI-Vision-Internship-IIITH/blob/main/Assignments/Assignment-02/Logistics_Domain_LoRA_Fine_Tuning.ipynb) · [View the notebook on GitHub](Logistics_Domain_LoRA_Fine_Tuning.ipynb)
