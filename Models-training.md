## *Phase 1: Initial Setup & Data Collection*

- Collected labeled phishing & legitimate email datasets from multiple sources.
- Cleaned, normalized text data, and balanced class distributions.
- Split data into training, validation, and test sets.

## *Phase 2: Infrastructure Setup*

- Since our project is computational heavy we configured our environment on three high-end NVIDIA RTX A6000 GPUs (approx. $7,000 each) helping us train our models.
- We ensured reproducible, scalable training pipelines using Docker and implementing GPU optimization.
- *We used Weights&Biases for QA*
  - Logged metrics such as F1-scores, ROC curves, and error analysis reports directly linked to model checkpoints.
  - Monitored GPU resource utilization and training run times.

## *Phase 3: Traditional ML Models*

- Extracted basic text features (TF-IDF, n-grams, keyword frequency) from the dataset of phishing and legitimate emails.
- Implemented Baseline Classical Models logistic regression, SVMs, and random forests as initial baselines. These models provided quick feedback on data quality and early indicator metrics.
- *Performance & Challenges:*
  - Achieved moderate accuracy (~80%), but struggled with nuanced language signals common in sophisticated phishing attempts.
  - Identified the need for more context-aware techniques.

## *Phase 4: Deep Learning (LSTMs, BiLSTMs)*

- Moved beyond classic models to sequence models. Integrated word embeddings (GloVe) and used LSTMs and BiLSTMs to capture sequential dependencies and context.
- Experimented with model architectures, hidden layer sizes, dropout rates, and learning rates.
- *Performance & Challenges:*
  - Improved accuracy to around ~90%. Models better understood context, but training time and complexity increased.
  - Still needed more nuanced language comprehension for subtle phishing attempts.
- *QA Side:*
  - Monitored training loss, validation accuracy, and overfitting using live dashboards.
  - Tracked different embedding initialization methods and their impact on final accuracy.
  - Compared run-to-run performance and leveraged W&B’s experiment history to decide on optimal architecture tweaks.

## *Phase 5: Transformer-Based Models (BERT, DistilBERT, RoBERTa)*

- Fine-tuned pre-trained transformer models which inherently capture more linguistic nuances.
- Adjusted learning rate schedulers, layer freezing strategies, and batch sizes to optimize fine-tuning.
- *Performance & Challenges:*
  - Achieved ~95–98% accuracy. Models understood context, subtle cues, and phishing “tone” more effectively.
  - Reduced misclassifications on complex, human-like phishing attempts.
- *QA aspect:*
  - Tracked every fine-tuning run with W&B, logging training dynamics and comparing initialization strategies
  - Utilized W&B’s hyperparameter optimization features (sweeps) to systematically test multiple configurations and select the best-performing model variants.

## *Phase 6: Large Language Models (Claude, GPT-4)*

- Integrated cutting-edge LLMs (Claude-Sonnet-3.5, GPT-4o) fine-tuned on our curated datasets.
- Explored zero-shot and few-shot prompts, prompt engineering, and final layer tuning to further refine phishing detection.
- *Performance & Challenges:*
  - Surpassed 99% accuracy, with models demonstrating near-human understanding.
  - Models adapted well to emerging phishing techniques, showing robustness and generalization.

## *Phase 7: Final Integration & Validation*

- Ran extensive A/B tests comparing finetuned versions of RoBERTa, DistilBERT, Claude, and GPT-4o.
- Validated results against hold-out sets, real-world incoming emails, and adversarial examples.
- Confirmed top model locally (distillbert finetuned) and cloud based option (fine-tuned GPT-4o) both achieving >99% accuracy and strong generalization.