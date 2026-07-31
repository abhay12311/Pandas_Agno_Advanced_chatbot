# Pandas Chatbot

An interactive notebook project that uses Agno agents and an OpenAI model to answer questions about a CSV file with pandas code.

## What it does

- Loads a dataset from `data.csv` or any csv into a pandas DataFrame.
- Builds a lightweight profile from the dataset schema, sample rows, and row count.
- Uses a human-in-the-loop clarification step when a question is ambiguous.
- Uses one agent to decide whether the user question needs clarification.
- Uses a second agent to generate pandas code that operates only on `df`.
- Supports code generation for analytical questions and chart-style requests.
- Executes the generated code and returns the result.
- Uses a third agent to turn the result into a readable insight.

## Files

- `agno_hitl.ipynb`: main notebook that contains the full chatbot workflow.
- `data.csv`: input dataset expected by the notebook.

## Requirements

- Python with pandas, openai, groq, agno, rich, and ipywidgets installed.
- An OpenAI API key available in the environment.
- A Jupyter or Colab environment, since the project is implemented as a notebook.

## How to use

1. Open `agno_hitl.ipynb` in Jupyter or Google Colab.
2. Make sure `data.csv` is available in the same working directory.
3. Provide your OpenAI API key.
4. Run the notebook cells in order.
5. Call `workflow.run(...)` with a question about the dataset.

## Notes

- The workflow is human-in-the-loop: it pauses for user clarification before code generation when needed.
- The generated pandas code must place its final value in `_result`.
- The code execution step is isolated to the notebook DataFrame and pandas only, with plotting available through generated code.
- If the question is ambiguous, the workflow prompts for clarification before generating code.