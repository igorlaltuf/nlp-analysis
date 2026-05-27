# Projeto Final - PLN

Pipeline completo de Processamento de Linguagem Natural sobre reviews de **smartphones** do corpus **B2W-Reviews01** (Americanas/B2W, 2018), em português brasileiro.

## Pré-requisitos

- Python 3.10+
- [uv](https://github.com/astral-sh/uv) (gerenciador de pacotes Astral)

## Setup

```bash
uv sync
uv run python -m nltk.downloader stopwords punkt punkt_tab rslp
```
## Executar

```bash
uv run jupyter notebook notebook.ipynb
```