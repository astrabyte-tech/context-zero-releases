# Context-Zero (CZ)

**Stop Feeding Slop to your AI.**

Context-Zero is a "Context Optimization" engine designed to solve Context Bankruptcy in AI-assisted development. It acts as a "Read-Only" filter that identifies the **Active Execution Path** of a codebase and generates a hyper-condensed "Skeleton Map" for AI agents (Claude 3.7, Gemini 2, GPT-5) to consume.

## Why Context-Zero?

AI-generated codebases suffer from "Slop"—orphaned functions, redundant files, and logic fragments that bloat LLM context windows. This leads to:
1.  **Hallucinations**: AI gets confused by dead code.
2.  **High Costs**: You pay for every token of "slop" you send.
3.  **Slow Responses**: Larger context = slower inference.

## Features

### 1. Slop Score (Audit)
Analyze your codebase to find unreachable code and calculate your "Context Efficiency".

### 2. Context Proxy
Generates a `CONTEXT.md` file optimized for LLMs. It removes unused files and "dead" code paths, ensuring the AI only sees what matters.

### 3. Skeleton Generation
For secondary files (reachable but not core), CZ replaces function bodies with `...`, retaining only types and signatures. This gives the AI the "Contract" without the "Implementation Cost".

## Metrics & ROI
`cz bundle` provides a detailed report on your context savings.

```bash
Context Optimization Report
---------------------------
Original Context:  ~12,500 tokens
Optimized Context:  ~3,200 tokens
Reduction:         -9,300 tokens (74.4%)
Est. Cost Savings: ~$0.0233 per prompt

Projected Savings (assuming 25 prompts/day):
 - Monthly: ~$17.44
 - Yearly:  ~$212.16

(Based on avg input cost of $2.50/1M tokens)
```

## Supported Stacks

- **Next.js / Node.js**: Traces imports from `app/`, `pages/`, and `api/`.
- **FastAPI (Python)**: Traces dependencies from `FastAPI()` app verification and `if __name__ == "__main__"`.
- **Bazel**: (Experimental) Parses `BUILD` files to graph targets.

#### Bazel Roadmap (Experimental Status)
Bazel support is currently an **MVP**. For production-grade usage, the following is required:
1.  **Starlark Evaluation**: We do not execute Starlark code. "Opaque Macros" (rules that generate sources internally without standard `srcs`/`deps` arguments) will appear as empty nodes. A warning is printed for these targets.

## Usage

### Installation
You can install via Homebrew or manually download the binary.

```bash
# Homebrew
brew install astrabyte-tech/tap/context-zero
```

See [USAGE.md](USAGE.md) for full installation and usage instructions.

### Quick Start
```bash
# 1. Audit your project
cz audit .

# 2. Generate optimized context for your AI Agent
cz bundle .
```

## Commercial Use
Context-Zero is free to download but requires a license for extended use.
Run `cz register <KEY>` to activate your copy.
