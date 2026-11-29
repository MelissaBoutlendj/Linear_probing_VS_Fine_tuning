
# Lab – Large Language Models

M2 VMI – Multi-modality and Generative AI, Université Paris Cité
Author: Melissa Boutlendj

## Goal

Compare strategies to adapt a pre-trained LLM to sentiment classification of movie reviews:
inference without training, linear probing, fine-tuning (full and partial), and LoRA.

- Dataset: [Rotten Tomatoes](https://huggingface.co/datasets/cornell-movie-review-data/rotten_tomatoes)
- Model: [cardiffnlp/twitter-roberta-base-sentiment-latest](https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest)

## Results (test set)

| Strategy | Trained parameters | Test accuracy |
|---|---|---|
| Inference without training | 0% | 80.0% |
| Linear probing | 0.48% | 82.0% |
| Partial fine-tuning | 23.2% | 85.8% |
| Full fine-tuning | 100% | 87.6% |
| LoRA (r = 8) | 0.71% | 86.7% |

## How to run

```bash
pip install transformers datasets scikit-learn accelerate peft
```

Then open the notebook and run the cells in order (GPU recommended).
