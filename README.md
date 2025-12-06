# 🧠 Emotion Classification Using LoRA Fine-Tuned DistilRoBERTa

- Author: El Brewster
- Model: distilroberta-base fine-tuned with LoRA (PEFT) on dair-ai/emotion
- Task: Multi-class emotion classification (6 labels → sadness, joy, love, anger, fear, surprise)

---

## 📊 Evaluation Metrics

| Metric            | Score      |
| ----------------- | ---------- |
| Accuracy          | **0.9155** |
| Precision (macro) | **0.8617** |
| Recall (macro)    | **0.8764** |
| F1-Score (macro)  | **0.8686** |

---

## 🏆 Primary Metric Justification — Why F1?

While accuracy is high, emotion classes are not evenly balanced in the dataset. Minority classes such as surprise have far fewer examples and are more prone to misclassification.

Using F1-score (macro) as the main evaluation metric is appropriate because:
- It balances Precision and Recall, capturing performance beyond raw accuracy.
- It penalizes models that perform poorly on minority or harder classes.
- It measures overall robustness across all emotional categories rather than majority dominance.

Therefore, F1 gives a more fair and informative measure of real performance.

---

## 🧠 Error Analysis

To better understand model weaknesses, I inspected misclassified samples from the confusion matrix and test predictions. Class-level F1 scores revealed that "surprise" (label 5) was the weakest class:

| Label        | F1-Score   |
| ------------ | ---------- |
| sadness      | 0.9533     |
| joy          | 0.9329     |
| love         | 0.8218     |
| anger        | 0.9194     |
| fear         | 0.8860     |
| **surprise** | **0.7338** |

When analyzing the confusion matrix, surprise was often mistaken for sadness or fear. To explore why, I extracted two actual error examples predicted incorrectly:

| Text         | True     | Predicted |
| ------------ | -------- | --------- |
| *(sample 1)* | surprise | sadness   |
| *(sample 2)* | surprise | fear      |


---

## 📌 Interpretation

1. Surprise → Sadness misclassification
Surprise and sadness can share emotional ambiguity depending on context. If wording is subtle or lacks explicit affect cues (e.g., no exclamation marks or emotion-specific words), the model may default toward a more frequent or semantically similar label. Since sadness has strong emotional keywords, the model may bias toward it if uncertainty is high.

2. Surprise → Fear misclassification
Surprise and fear are closely related emotions — both involve sudden events and physiological arousal. Without clearer wording that distinguishes positive surprise (“Wow!”, “unexpected gift”) from negative shock (“What just happened?”), the model may interpret surprise as anxious or alarming, leading to confusion with fear.

---

## 🔍 Why this likely happens

- Surprise examples may be underrepresented, giving fewer patterns to learn.
- Many "surprise" sentences are context-dependent and ambiguous without tone or punctuation.
- The emotional boundary between fear, sadness, and surprise can be fuzzy linguistically.

---

## 🚀 How to improve performance

| Approach                                         | Benefit                                    |
| ------------------------------------------------ | ------------------------------------------ |
| Add more surprise examples (data augmentation)   | More learnable representations             |
| Train for more epochs / lower LR                 | Reduces over-generalization                |
| Use LoRA rank r=16 or full-finetune              | Captures finer emotional nuance            |
| Apply prompt-based tuning or class-balanced loss | Helps minority/ambiguous class performance |

## Checklist Notes about what's needed from Fine-tuning LLM project:

- ☐ Model folder contains adapter_model + tokenizer files	
- ☐ Can load tokenizer & base model without errors	
- ☐ Can load LoRA weights (PeftModel.from_pretrained)	
- ☐ Can load test dataset	
- ☐ Can generate predictions from model	

|Component	                          | Value                                    | 
|-------------------------------------|------------------------------------------|
| Base model used:	                  | distilroberta-base                       |
| Dataset:	                          |  dair-ai/emotion                         |
| Labels:         	                  | 6 emotions                               |
| LoRA used:	✔ yes                   |  get_peft_model()                       |
| Saved model path:	                  | "lora-distilroberta-dairai-emotion"      |
| Trainer saved only adapter weights:	|✔ (normal for LoRA)                      |
| What you must load for evaluation:	|base model → attach LoRA adapter          |
