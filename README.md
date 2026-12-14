# 🛡️ Threat-Detecting AI Moderation Engine

🟢 **Live Web App:** [Play with the live BERT model here!](https://huggingface.co/spaces/CPU2516/threat-detecting-ai)


## 🧠 Model Architecture & Performance
* **Base Model:** BERT (Bidirectional Encoder Representations from Transformers)
* **Frameworks:** PyTorch, Hugging Face Transformers
* **Training:** bert-base-uncased fine-tuned for 5 epochs on a deduplicated, stratified 3,000-comment sample of the Jigsaw toxic-comment set (2,400 train / 600 dev), with Hugging Face Trainer on a GPU and runs tracked in Weights & Biases
* **Results on the held-out dev set:** F1 0.79, precision 0.83, recall 0.75, accuracy 0.96 (the epoch-2 checkpoint, chosen by lowest validation loss; later epochs reached F1 0.81 but validation loss was rising)
* **Why not lead with accuracy:** only about 10% of Jigsaw comments are toxic, so always answering "not toxic" already scores about 90%
* **Full write-up:** [case study](https://abhyaung.github.io/#/projects/threat-identifier)

## ⚠️ Known Limitations & Edge Cases
During rigorous red-team testing, the following edge cases were identified in the model's current iteration:
1. **Implicit Toxicity (False Negatives):** The model excels at detecting explicit profanity and threats, but occasionally struggles with highly professional, passive-aggressive insults that lack standard toxic vocabulary.
2. **Reclaimed Slang (False Positives):** The model occasionally flags aggressive compliments (e.g., "You completely killed that presentation!") as toxic due to the heavy negative weighting of violent verbs in the Jigsaw training dataset. 

## 🐳 Running Locally with Docker
1. Clone this repository.
2. Download the pre-trained model weights from the Hugging Face Space and place them inside the `bert-toxic-model/` directory.
3. Build the image: `docker build -t threat-analyzer .`
4. Run the container: `docker run -p 8501:8501 threat-analyzer`
