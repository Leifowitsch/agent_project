# Python Agent · Tool Calling

A small learning project exploring how an LLM can work with predefined Python tools: inspect a directory, read and write files, and run Python code.

Built to understand the agent loop, API integration and the boundary between model responses and executable functions. This is an experiment, not a production coding agent.

## How it works

1. A prompt is sent to Gemini through the Google GenAI SDK.
2. The model can request one of four tools.
3. `call_function.py` dispatches the request with `./calculator` as the working directory.
4. Tool results are passed back to the model. The loop is limited to 20 iterations.

The configured model is `gemini-2.5-flash`. Running the agent requires a Gemini API key and may incur API charges.

## Run locally

Requirements: **Python 3.13+**, **uv**, and a Gemini API key.

```bash
git clone https://github.com/Leifowitsch/agent_project.git
cd agent_project
uv sync
```

Create a local `.env` file in the repository root:

```dotenv
GEMINI_API_KEY=your_api_key
```

Keep your real key out of version control. Then run:

```bash
uv run python main.py "List the files in the project."
uv run python main.py "Explain how the calculator works." --verbose
```

Tools can write files and execute Python. Use a disposable local checkout with sample data; the working-directory convention is not an operating-system sandbox.

## Tool checks

The files in `tests/` are manual smoke-check scripts that print results, rather than an assertion-based pytest suite. From the repository root, for example:

```bash
uv run python -m tests.test_get_files_info
uv run python -m tests.test_get_file_content
```

The write-file and run-Python scripts also modify or execute files in the calculator sample. Inspect them before running.

## Project structure

```text
agent_project/
├── main.py                 # CLI and model/tool loop
├── config.py               # System prompt and read limit
├── call_function.py        # Tool dispatch
├── functions/              # File and Python execution tools
├── calculator/             # Sample working directory
├── tests/                  # Manual tool checks
├── pyproject.toml
└── uv.lock
```

## What I practiced

- LLM API integration and tool schemas
- Passing tool results back into the model conversation
- Separating configuration, dispatch and file operations
- Python project structure and dependency management with uv
