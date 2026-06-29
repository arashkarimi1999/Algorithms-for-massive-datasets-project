# ArXiv Co-authorship PageRank

PageRank on the ArXiv co-authorship graph, built with PySpark.

Two authors are linked if they co-authored at least one paper. The pipeline
runs end to end in a single Colab session with no setup required.

**Dataset:** [Cornell-University/arxiv](https://www.kaggle.com/datasets/Cornell-University/arxiv) (Kaggle, Public Domain)

## Run

Open `arxiv_pagerank.ipynb` in Google Colab and click **Run All**.
No credentials or manual downloads needed `kagglehub` fetches the dataset automatically.

Open in Colab: [ArXiv Co-authorship PageRank notebook](https://colab.research.google.com/drive/194Fj5JsLJKYx-LQV3-_JSaLibwGZa-a8?usp=sharing)

## Results

Graph built from ~2.5 million papers: **1.86 M vertices**, **30.2 M edges**.
Total runtime on Colab: ~22 minutes.

## Course

Algorithms for Massive Data — Università degli Studi di Milano, A.Y. 2025–2026
