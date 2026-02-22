# test_google_adk

A small test project using [Google's Agent Development Kit (ADK)](https://github.com/google/adk) with a Gemini-powered agent that returns the current time for a given city.

## What's in this repo

- **`agent.ts`** – Defines an `LlmAgent` named `hello_time_agent` with a mock `get_current_time` tool (Gemini 2.5 Flash, zod-validated parameters).

## Prerequisites

- Node.js (project uses ES modules: `"type": "module"`)
- A Gemini API key (or Google AI setup) if you run the agent against the real API

## Setup

```bash
npm install
```

If needed, configure environment variables (e.g. for your API key) in a `.env` file or your shell.

## Running the agent

Use the ADK devtools or your preferred way to run the agent entrypoint:

```bash
npx adk dev
```

Or follow the [Google ADK documentation](https://github.com/google/adk) for your setup.

## License

ISC
