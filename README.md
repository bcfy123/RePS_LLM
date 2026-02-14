# LLM-Augmented Progressive Search for Efficient Multi-Robot Task Planning (Submitted to the [*Journal of Intelligent Manufacturing*](https://link.springer.com/journal/10845))
Here we show the related code for the Retrieval-augmented Progressive Search with LLMs
(RePS-LLM) paper. The code will be updated dynamically in the future. As illustrated in [Figure 1](#fig-reps-llm-framework), RePS-LLM is a novel planning framework that combines LLMs with the capabilities of search algorithms to identify efficient action plans for multi-robot collaboration.

<p align="center" id="fig-reps-llm-framework">
  <img src="GitHub_figures/framework.png" alt="RePS-LLM framework" width="900">
</p>
<p align="center"><b>Figure 1:</b> RePS-LLM framework.</p>

## Requirements

- Python 3.10.0
- Conda (Miniconda/Anaconda)

### Environment Setup (Conda)

```bash
# Create a new conda environment
conda create -n reps-llm python=3.10.0 -y

# Activate the environment
conda activate reps-llm

# Install dependencies
pip install -U pip
pip install -r requirements.txt
```

### API Keys
This project requires the following credentials:
- **OpenAI API Key**: apply and obtain your OpenAI key from https://beta.openai.com/.
- **Hugging Face API Token**: create a Hugging Face account token from [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)


We recommend storing them in a `.env` file in the project root:
```
OPENAI_API_KEY=your_openai_api_key
HUGGINGFACEHUB_API_TOKEN=your_huggingface_token
```
Then load them in Python (if needed):
```python
from dotenv import load_dotenv
load_dotenv()
```

## Recommended Work

[Scalable Multi-Robot Collaboration with Large Language Models: Centralized or Decentralized Systems?](https://arxiv.org/pdf/2309.15943.pdf)

[Large Language Models as Commonsense Knowledge for Large-Scale Task Planning](https://arxiv.org/pdf/2305.14078.pdf)
