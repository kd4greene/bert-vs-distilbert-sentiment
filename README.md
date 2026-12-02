# Fine-Tuning BERT vs. DistilBERT: Accuracy, Context Length & Compute

**What does it actually cost to fine-tune a transformer, and where is the accuracy?** I fine-tuned Hugging Face transformers for IMDB sentiment classification (25K reviews) and measured accuracy against compute across three levers.

## Results (validation accuracy)
| Lever | Settings → result | Training time |
|---|---|---|
| **Context length** (DistilBERT) | 128 → 256 → 512 tokens: **85.1% → 88.8% → 90.8%** | about 4.6–4.8 min each |
| **Training data** (DistilBERT) | 25% → 50% → 100%: 88.8% → 89.3% → 90.4% | 4.7 → 6.9 → 11.1 min |
| **Model size** | DistilBERT 89.3% vs. **BERT-base 90.6%** | 7.7 vs. 8.2 min |

**Takeaway:** **context length was the best investment.** Reviews are long, and truncating them throws away evidence. Doubling the data roughly doubled training time for about a 1-point gain, and the full BERT-base bought only about 1 point over DistilBERT. That's useful when deciding what to scale under a budget.

**Skills:** Hugging Face Transformers · fine-tuning · compute/accuracy trade-off analysis · progressive development workflow

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
