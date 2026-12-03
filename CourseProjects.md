# Project case studies

## 01 | PetGuard AI

**ITAI 1378 | Team final | Fixed camera proof of concept**

**Problem:** A pet detection alone cannot establish whether the animal entered a restricted area.

**Approach:** Video input, YOLOv8s dog and cat detection, user-defined polygon, bottom-center or 20% bounding box overlap rule, five consecutive positive frames for scene-level confirmation, annotated video and event CSV. Gradio provides the interface.

**Results:** On 50 COCO images, recall improved from 73.77% (YOLOv8n) to 83.61% (YOLOv8s). On 100 Oxford images it improved from 51% to 62%. Neither reached the 85% target. One mixed zone run reported 41 true negatives, 7 true positives, 2 false negatives and no false positives, giving 96% agreement and 77.78% violation recall.

**Key finding:** Detection quality and zone decision quality are separate problems. Labels are provisional, frames are correlated, and single-class runs cannot establish both false violation rate and violation recall. The system does not track individual pets or support moving cameras.

**Tools:** YOLOv8s, Python, OpenCV, Gradio, CSV, FFmpeg.

**Run:** Follow the source README; open the final notebook in Colab or install requirements and run `python -m src.app` locally.

[Source and team credits](https://github.com/iamhuongthn/PetGuard-AI) | [Final notebook](https://github.com/iamhuongthn/PetGuard-AI/blob/master/notebooks/PetGuard_AI_Final.ipynb) | [Model evaluation](https://github.com/iamhuongthn/PetGuard-AI/blob/master/notebooks/PetGuard_Model_Evaluation.ipynb) | [Results](https://github.com/iamhuongthn/PetGuard-AI/tree/master/results)

## 02 | NewsBot Intelligence System

**ITAI 2373 | Individual midterm currently published**

**Problem:** Unstructured news articles are difficult to organize and analyze consistently.

**Approach:** Eight NLP modules combine preprocessing, TF-IDF, POS and syntax analysis, VADER, NRC emotion associations, classification and named entity recognition. Compare Naive Bayes, logistic regression and SVM using a stratified split and five-fold cross-validation.

**Results:** The published README documents 1,440 articles after removing 50 duplicates from 1,490 records. Selected Naive Bayes achieved 94.44% held-out accuracy, 94.03% held-out macro F1 and 97.01% cross-validation macro F1. Selection used training cross-validation rather than the test set.

**Key finding:** A strong classifier is not a complete intelligence system. Entity co-occurrence is not proof of a relationship; lexical emotion associations are not verified emotions or bias. Two external examples cannot establish external accuracy.

**Tools:** Python, NLTK, spaCy, scikit-learn, VADER, NRCLex.

**Run:** Open the notebook in Colab and follow the dataset and setup instructions in the source README.

[Source](https://github.com/iamhuongthn/ITAI2373-NewsBot-Midterm) | [Midterm notebook](https://github.com/iamhuongthn/ITAI2373-NewsBot-Midterm/blob/master/notebooks/Midterm_NewsBot_Intelligence_System.ipynb) | [Dataset source](https://www.kaggle.com/c/learn-ai-bbc/data)

**Publication status:** NewsBot 2.0 final artifacts are not verified in the current repository. Replace this section with final evidence only after publishing the final implementation.

## 03 | BizAssist AI

**ITAI 2377 | Individual final (Group 6)**

**Problem:** A business assistant must answer from the correct source without inventing financial figures.

**Approach:** Route questions among 2023 real coffee shop transactions, 2026 simulated POS orders and a knowledge base. Use retrieval for definitions and deterministic rules for financial calculations. Colab uses sentence embeddings; local startup uses TF-IDF by default.

**Results:** The source README reports 30 passing fixed manual cases and nine passing automated tests. The real dataset has 149,116 input rows. It lacks verified refunds, discounts and completed order status, so verified real net sales are not supported.

**Key finding:** Not every question needs an LLM. Source selection and calculation correctness are more important than fluent output. Fixed generated cases are not an independent benchmark, and same-day revenue estimation is not future forecasting.

**Tools:** Python, Pandas, sentence embeddings, TF-IDF, Gradio, pytest.

**Run:** Open the final Colab notebook or follow the local installation instructions and run `python run_unified.py`.

[Source](https://github.com/iamhuongthn/BizAssist-AI) | [Final notebook](https://github.com/iamhuongthn/BizAssist-AI/blob/master/notebooks/BizAssist_AI_Final_Group6.ipynb) | [Colab](https://colab.research.google.com/github/iamhuongthn/BizAssist-AI/blob/master/notebooks/BizAssist_AI_Final_Group6.ipynb) | [Dataset source](https://www.kaggle.com/datasets/keremkarayaz/coffee-shop-sales)

## Evidence policy

The project repositories are the source of truth. No model results have been regenerated for this portfolio. Project-specific dependencies, dataset instructions, saved outputs and attribution belong in those repositories. PetGuard is team work; the other published implementations identify individual contributions.
