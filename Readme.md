# Run temporal.io workflow + open AI

## Requirements

- uv
- temporal-cli
- openAI api key

## Setup

```
uv pip install -r requirements.txt
```

Set your OpenAI API key:

```
export OPENAI_API_KEY='your-api-key-here'
```

## Run

Start the Temporal Dev Server:

```
temporal server start-dev
```

Run the worker:

```
uv run python -m worker
```

Start execution:

```
uv run python -m start_workflow
```

You'll get a haiku in the stdout

---

via https://docs.temporal.io/ai-cookbook/hello-world-openai-responses-python
