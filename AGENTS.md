# AGENTS.md - Warp Project Context

## 🤖 Project Overview
Warp is an agentic development environment built around the terminal. This repository contains the client codebase. Agent workflows are heavily integrated, including automated issue triage, spec writing, and PR review.

## 🛠️ Local Development & Workflow
The standard development flow relies on specific scripts:

*   **Setup:** `./script/bootstrap` (Platform-specific setup)
*   **Build/Run:** `./script/run` (Build and run Warp from source)
*   **Code Quality & Testing:** `./script/presubmit` (Runs `fmt`, `clippy`, and tests)

## ⚙️ Key Tooling & Conventions
*   **GraphQL Code Generation:** Schema definitions are managed using `graphql-codegen` (script: `"generate": "graphql-codegen -r ts-node/register"` in `warp_graphql_schema/package.json`).
*   **Branching:** New tasks should use the workflow defined in `.warp/workflows/start_new_task.yaml` to ensure branching is done off `master`.
*   **Agent Integration:** Be aware that much of the repo functionality is driven by defined workflows in the `.warp/workflows` directory.