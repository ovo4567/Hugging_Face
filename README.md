# 🤗 Hugging Face Course — Learning Journey

My personal learning journey through the [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course).

## 📚 Notebooks

### Fundamentals
| Notebook | Description |
|----------|-------------|
| `pipeline.ipynb` | 🤗 Pipeline API — the simplest way to use pretrained models |
| `models.ipynb` | Loading, saving, and using transformer models & tokenizers |
| `handling_multiple_sequences.ipynb` | Batching, padding, and attention masks |
| `tokenizer_basics.ipynb` | Tokenizer walkthrough — padding, truncation, decoding |
| `processing_the_data.ipynb` | Data processing pipeline with datasets library |
| `chat_templates.ipynb` | Chat templates across different model families |

### Tokenizers Deep Dive
| Notebook | Description |
|----------|-------------|
| `bpe_tokenizer_from_scratch.ipynb` | Building BPE algorithm from scratch + 🤗 tokenizers library |
| `ner_qa_and_long_contexts.ipynb` | Fast tokenizers, NER, Question Answering, long context handling |
| `training_a_new_tokenizer_from_an_old_one.ipynb` | Training a code-aware tokenizer from GPT-2 |

### Working with Data
| Notebook | Description |
|----------|-------------|
| `datasets_library_guide.ipynb` | Manipulating datasets — loading, cleaning, filtering, splitting |
| `creating_your_own_dataset.ipynb` | Building custom datasets from GitHub API |
| `Big_data.ipynb` | Handling large-scale datasets & memory management |

### Fine-Tuning
| Notebook | Description |
|----------|-------------|
| `Text_classification.ipynb` | Fine-tuning DistilBERT on IMDB sentiment analysis |
| `fine_tuning_model_with_trainer_api.ipynb` | Fine-tuning BERT on GLUE MRPC with Trainer API |
| `full_training_loop.ipynb` | Custom PyTorch training loop + 🤗 Accelerate |
| `Summarization.ipynb` | Fine-tuning T5 on BillSum for text summarization |
| `fine_tuning_with_sft_tuner.ipynb` | LoRA PEFT fine-tuning with SFTTrainer |
| `masked_lm_finetuning.ipynb` | Masked LM fine-tuning, whole word masking, chunking |

### Applications
| Notebook | Description |
|----------|-------------|
| `Semantic_search_with_FAISS.ipynb` | Building a semantic search engine with embeddings & FAISS |
| `experiment_tracking_wandb.ipynb` | Tracking training metrics with Weights & Biases |

## 🚀 Getting Started

```bash
# Create and activate virtual environment
python -m venv myvenv
source myvenv/bin/activate

# Install dependencies
pip install torch transformers datasets evaluate accelerate
pip install faiss-cpu sentence-transformers  # for semantic search
pip install wandb                             # for experiment tracking
pip install scikit-learn                      # for metrics
```
