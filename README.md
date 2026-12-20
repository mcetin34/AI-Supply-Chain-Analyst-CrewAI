# AI Supply Chain Analyst with CrewAI

A three-agent sequential decision-support demonstration using Pandas, CrewAI and OpenRouter's free model router. Original Colab run completed all three tasks; the archived report has documented factual errors and ends mid-sentence. Revised prompts are included but have not been run.

## Setup
1. Download the CSV from [Kaggle](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) and place it beside the notebook (or attach the Kaggle dataset).
2. Install dependencies: `pip install -r requirements.txt` (Python 3.10–3.13).
3. Create an [OpenRouter API key](https://openrouter.ai/keys), stored in Colab/Kaggle secrets or the local environment as `OPENROUTER_API_KEY`.
4. Run the notebook. The execution cell sends aggregate sample statistics to OpenRouter. Free availability and rate limits vary.

No API key or raw dataset is included. Do not upload confidential data. Review all output against source tables. No ML model is trained.
