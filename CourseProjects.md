# Project case studies

## 01 | PetGuard AI

**ITAI 1378 | Individual final | Fixed-camera proof of concept**

**My contribution:** I completed the PetGuard AI proof of concept individually, including model comparison, application integration, restricted-zone logic, evaluation, and documentation. The source repository README still lists a team and needs a separate correction to reflect individual ownership.

**Problem:** A pet detection alone cannot establish whether the animal entered a restricted area.

**Approach:** Video input, YOLOv8s dog and cat detection, user-defined polygon, bottom-center or 20% bounding box overlap rule, five consecutive positive frames for scene-level confirmation, annotated video and event CSV. Gradio provides the interface.

**Results:** On 50 COCO images, recall improved from 73.77% (YOLOv8n) to 83.61% (YOLOv8s). On 100 Oxford images it improved from 51% to 62%. Neither reached the 85% target. One mixed zone run reported 41 true negatives, 7 true positives, 2 false negatives and no false positives, giving 96% agreement and 77.78% violation recall.

**Key finding:** Detection quality and zone decision quality are separate problems. Labels are provisional, frames are correlated, and single-class runs cannot establish both false violation rate and violation recall. The system does not track individual pets or support moving cameras.

**Tools:** YOLOv8s, Python, OpenCV, Gradio, CSV, FFmpeg.

**Run:** Follow the source README; open the final notebook in Colab or install requirements and run `python -m src.app` locally.

[Source code](https://github.com/iamhuongthn/PetGuard-AI) | [Final notebook](https://github.com/iamhuongthn/PetGuard-AI/blob/master/notebooks/PetGuard_AI_Final.ipynb) | [Model evaluation](https://github.com/iamhuongthn/PetGuard-AI/blob/master/notebooks/PetGuard_Model_Evaluation.ipynb) | [Results](https://github.com/iamhuongthn/PetGuard-AI/tree/master/results)

## 02 | NewsBot Intelligence System 2.0

**ITAI 2373 | Individual final | Academic NLP prototype**

**Problem:** News articles contain several layers of information that simple category classification cannot capture. Reliable news intelligence needs to separate what a source says from what a statistical model infers.

**Approach:** The final system extends the midterm pipeline with LDA and NMF topic modeling, sentence-embedding retrieval, pretrained summarization, English/Vietnamese translation, deterministic conversational follow-ups, and an optional Flask interface. The classifier, retrieval system and language components are evaluated separately, with limitations noted for AI-assisted judgments.

**Recorded results:** On 1,440 unique BBC articles, the final classifier reports 96.53% held-out accuracy and 96.26% held-out macro F1 on 288 held-out articles. In a topic-modeling comparison, NMF achieved mean NPMI 0.3147 versus 0.1843 for LDA. Baseline semantic retrieval scored Precision@5 of 86.67% and judged-pool Recall@5 of 48.81% on nine queries with positive judgments. The extension evaluation found that query expansion reduced average Precision@5 to 80.00%, so baseline retrieval remains the default.

**Key findings:** More sophisticated retrieval does not automatically produce better results. Precision and recall depend on the judgment pool, and an AI-assisted relevance label is not independent ground truth. Translation execution is not evidence of translation quality; the small bilingual paraphrase corpus cannot establish real-world cultural fairness. The final classifier uses a different configuration from the midterm, so their headline metrics are not a controlled improvement comparison.

**Tools:** Python, scikit-learn, NLTK, spaCy, VADER, topic modeling, sentence embeddings, transformer models, Flask and Jupyter/Colab.

**Run:** Use the project Quickstart and Advanced Evaluation notebooks in Google Colab, or follow the local setup and evaluation commands in its README. The optional Flask web interface is not a production deployment.

**My contribution:** Individual implementation of the final NLP system, integrating the core and advanced analysis pipelines, evaluation, and documentation, with AI assistance disclosed in the project repository.

[Final source](https://github.com/iamhuongthn/ITAI2373-NewsBot-Final/tree/master) | [Quickstart notebook](https://github.com/iamhuongthn/ITAI2373-NewsBot-Final/blob/master/notebooks/NewsBot2_Quickstart.ipynb) | [Advanced evaluation notebook](https://github.com/iamhuongthn/ITAI2373-NewsBot-Final/blob/master/notebooks/NewsBot2_Advanced_Evaluation.ipynb) | [Final evidence and evaluation](https://github.com/iamhuongthn/ITAI2373-NewsBot-Final/tree/master/evaluation)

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

The project repositories are the source of truth. No model results have been regenerated for this portfolio. Project-specific dependencies, dataset instructions, saved outputs and attribution belong in those repositories. All three featured final projects are presented as individual work, as confirmed by the author. PetGuard source README authorship labeling requires a separate update.
