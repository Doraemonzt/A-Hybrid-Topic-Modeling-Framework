# A Hybrid Topic Modeling Framework

《A Hybrid Topic Modeling Framework Integrating Graph-Based Clustering and Large Language Models》的实验代码。两个 notebook 均按文本预处理、OpenAI 嵌入、余弦 k-NN 图、Leiden 聚类、c-TF-IDF 关键词、聚类评估和 GPT 主题命名的顺序运行。

| 实验 | Notebook | 目标簇数 | k-NN 参数 |
| --- | --- | ---: | ---: |
| Bills | [Bills 实验](notebooks/bills_llmbertopic_k24.ipynb) | 24 | 200 |
| Wiki | [Wiki 实验](notebooks/wiki_llmbertopic_k22.ipynb) | 22 | 100 |

两个实验使用 `text-embedding-3-small` 生成嵌入，以 `gpt-6-luna` 生成主题名称和描述。Leiden 使用种子 `42`，并搜索最接近目标簇数的分辨率。

## 安装

使用 Python 3.12，在仓库根目录创建虚拟环境。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nltk.downloader punkt_tab stopwords wordnet averaged_perceptron_tagger_eng
Copy-Item .env.example .env
```

在 macOS 或 Linux 上，将 `.\.venv\Scripts\python.exe` 换成 `.venv/bin/python`，用 `cp .env.example .env` 复制配置。

## 配置数据和密钥

- 在根目录的 `.env` 中填写 `OPENAI_API_KEY`。生成嵌入和主题前，请确认该项目有权调用所用模型。这两个步骤会产生 OpenAI API 用量。
- Bills 从 Hugging Face 加载 `zli12321/Bills` 的 `train` 分割，以 `summary` 为正文、`topic` 为参考标签。如果访问需要认证，使用环境变量 `HF_TOKEN` 提供有权访问该数据集的令牌。[Bills 数据集](https://huggingface.co/datasets/zli12321/Bills)
- Wiki 使用原实验的本地 `train.metadata.jsonl`，以 `text` 为正文、`supercategory` 为参考标签。将文件放在 `data/wiki/train.metadata.jsonl`，或在 `.env` 中将 `WIKI_DATA_PATH` 设为实际路径。JSONL 使用 UTF-8 编码，每行包含一个对象。

从仓库根目录启动 JupyterLab。

```powershell
.\.venv\Scripts\python.exe -m jupyterlab
```

打开对应的 notebook，选择该虚拟环境的 Python 3 内核并自上而下执行。嵌入缓存在 `artifacts/`。只有缓存对应相同的数据版本、文档顺序、预处理和嵌入模型时，才跳过生成嵌入的单元格。运行主题命名仍需要 API 密钥。

## 原实验结果

下表摘录自历史实验输出。Wiki 的 Coherence 和 Topic Diversity 取自较早一次运行。复跑时，数据版本和模型响应可能影响结果。

| 实验 | 实际簇数 | Leiden resolution | Coherence (c_v) | Topic Diversity | Purity (P1) | ARI | NMI |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Bills | 24 | 2.2437 | 0.7706 | 0.9458 | 0.6389 | 0.3819 | 0.5175 |
| Wiki | 22 | 1.8992 | 0.7726 | 0.8364 | 0.7823 | 0.4419 | 0.6452 |
