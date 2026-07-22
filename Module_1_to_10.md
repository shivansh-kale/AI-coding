# AI Coding Notes --- Modules 1--10


------------------------------------------------------------------------

# Module 1 --- AI-Assisted Development Basics

## 1. AI-Assisted Development

**Definition:** Using AI (LLMs) to help write, understand, debug,
refactor, and explain code.

**Example**

``` text
Prompt: Write a Python function to reverse a string.
AI → returns function implementation.
```

### How LLMs Generate Code

-   Trained on large text/code datasets.
-   Predict the next token based on context.
-   Do **not** execute or understand code like a compiler.

### Strengths

-   Fast boilerplate generation
-   Explains concepts
-   Generates tests/docs
-   Refactoring assistance
-   Debugging suggestions

### Weaknesses

-   Hallucinated APIs
-   Logic mistakes
-   Security issues
-   Outdated syntax
-   Overconfident answers

------------------------------------------------------------------------

## 2. AI Coding Assistants

### IDE Assistants

Integrated into editors.

Examples: - GitHub Copilot - Cursor - Windsurf

Use Cases: - Autocomplete - Generate functions - Explain code - Refactor

### Chat-Based Assistants

Examples: - ChatGPT - Claude - Gemini

Best for: - Design discussions - Debugging - Learning - Architecture

### Agentic Assistants

Can perform multi-step tasks.

Example:

``` text
Read project
→ Modify files
→ Run tests
→ Fix errors
→ Create PR
```

------------------------------------------------------------------------

## 3. Code Generation vs Completion

### Code Completion

Suggests next line/token.

Example

``` python
pri
```

↓

``` python
print()
```

### Code Generation

Generates complete code.

Prompt:

``` text
Create REST API using FastAPI.
```

### Whole Function Generation

``` python
def fibonacci(n):
```

AI completes implementation.

### Multi-file Generation

Generates: - models.py - routes.py - tests.py

### Agent Workflow

``` text
Prompt
↓
Plan
↓
Edit Files
↓
Run Tests
↓
Fix Errors
```

------------------------------------------------------------------------

## 4. Prompting for Code

Good Prompt:

``` text
Write a Python function that returns the factorial of n.
Time complexity O(n).
Handle negative inputs.
```

Mention: - Language - Inputs - Outputs - Constraints - Libraries

------------------------------------------------------------------------

## 5. Understanding AI Code

Checklist: - Read before running - Understand logic - Verify APIs -
Check edge cases - Test output

Don't blindly accept: - Security code - Database migrations -
Payment/authentication - Production infrastructure

------------------------------------------------------------------------

# Module 2 --- Prompt Engineering for Coding

## 1. Writing Good Prompts

Template

``` text
Task:
Context:
Language:
Input:
Output:
Constraints:
```

Bad:

``` text
Write sorting code.
```

Good:

``` text
Write merge sort in C++.
Time O(n log n).
Explain each step.
```

------------------------------------------------------------------------

## 2. Providing Context

Include: - Existing code - Framework - Folder structure - Package
versions - Goal

Example

``` text
Project uses FastAPI and PostgreSQL.
Add JWT authentication.
```

------------------------------------------------------------------------

## 3. Specifying Constraints

Examples: - Performance: O(n) - Memory: O(1) - Style: PEP8 - Security:
Validate inputs - Readability: Use descriptive names

------------------------------------------------------------------------

## 4. Iterative Prompting

Instead of one huge prompt:

``` text
Generate function
↓
Improve readability
↓
Add tests
↓
Optimize
↓
Document
```

------------------------------------------------------------------------

## 5. Asking for Explanations

Useful prompts: - Explain line by line. - Explain algorithm. - Explain
time complexity. - Explain architecture. - Compare approaches.

------------------------------------------------------------------------

## 6. Refactoring Prompts

Examples

``` text
Reduce code duplication.

Convert class into dataclass.

Improve readability.

Split into modules.

Optimize memory usage.
```

------------------------------------------------------------------------

# Module 3 --- Reading & Validating AI Code

## 1. Reading Unfamiliar Code

Process

``` text
Entry Point
↓
Main Function
↓
Called Functions
↓
Dependencies
↓
Business Logic
```

Trace: - Inputs - Outputs - Data flow

------------------------------------------------------------------------

## 2. Logical Validation

Check: - Conditions - Loops - Return values - Edge cases - Assumptions

Example

``` python
if age > 18:
```

Should it be

``` python
>=18
```

------------------------------------------------------------------------

## 3. Security Validation

Watch for: - SQL Injection - Command Injection - XSS - Hardcoded
secrets - Unsafe deserialization

Example (Bad)

``` python
query=f"SELECT * FROM users WHERE id={user_id}"
```

Better: Parameterized queries.

------------------------------------------------------------------------

## 4. Output Validation

Verify: - Correct output - Data types - Error handling - Empty inputs -
Large inputs

------------------------------------------------------------------------

## 5. Testing AI Code

### Unit Test

Tests one function.

### Integration Test

Tests multiple components.

### Manual Test

Run application yourself.

### Regression Test

Ensures old features still work.

Testing Flow

``` text
Generate Code
↓
Review
↓
Write Tests
↓
Run Tests
↓
Fix Issues
↓
Deploy
```

------------------------------------------------------------------------

# AI Coding Best Practices

-   Understand before using.
-   Verify APIs from official docs.
-   Never expose secrets.
-   Write tests for generated code.
-   Use AI to accelerate, not replace, thinking.
-   Ask AI to explain unfamiliar code.
-   Refine prompts iteratively.
-   Keep prompts specific and contextual.
-   Review performance and security manually.

# Quick Prompt Template

``` text
Task:
Language:
Existing Context:
Input:
Expected Output:
Constraints:
Libraries:
Explain? (Yes/No)
Generate Tests? (Yes/No)
```
------------------------------------------------------------------------

# Module 4 --- Refactoring with AI

## 1. Code Simplification

**Definition:** Reduce complexity while keeping behavior unchanged.

Examples: - Remove duplicate code - Replace nested `if` statements -
Extract repeated logic into functions

Prompt:

``` text
Simplify this function without changing its behavior.
```

------------------------------------------------------------------------

## 2. Improving Readability

Improve: - Variable names - Function names - Comments - Formatting -
Consistent style

Example

Bad:

``` python
x=a+b
```

Better:

``` python
total_price = item_price + tax
```

------------------------------------------------------------------------

## 3. Performance Optimization

Optimize: - Algorithms - Data structures - Database queries - Memory
usage

Prompt:

``` text
Optimize this function for O(n) time.
```

Don't optimize before measuring.

------------------------------------------------------------------------

## 4. Modularization

Break large files into reusable modules.

Example

    project/
    ├── api.py
    ├── database.py
    ├── models.py
    └── utils.py

Benefits: - Reusability - Easier testing - Cleaner architecture

------------------------------------------------------------------------

## 5. Converting Scripts into Packages

Steps: - Organize folders - Create `__init__.py` - Add CLI entry point -
Move config to separate file - Add README

------------------------------------------------------------------------

# Module 5 --- Debugging with AI

## 1. Understanding Errors

Read: - Error type - Message - Stack trace - Line number

Example

``` text
ModuleNotFoundError
```

Usually means missing package or wrong import.

------------------------------------------------------------------------

## 2. Hypothesis-Driven Debugging

Workflow

    Bug
    ↓
    Hypothesis
    ↓
    Experiment
    ↓
    Observe
    ↓
    Fix

Avoid random changes.

------------------------------------------------------------------------

## 3. Step-by-Step Reasoning

Ask AI to: - Trace execution - Track variable values - Explain control
flow

Prompt

``` text
Walk through this code line by line.
```

------------------------------------------------------------------------

## 4. Edge Cases

Test: - Empty input - Null values - Large inputs - Negative values -
Duplicate values

------------------------------------------------------------------------

## 5. Root Cause Analysis

Differentiate:

Symptom

``` text
Program crashes.
```

Root Cause

``` text
Null pointer dereference.
```

Also check: - Dependency versions - Environment variables -
Configuration

------------------------------------------------------------------------

# Module 6 --- AI for Learning Codebases

## 1. Summarizing Large Codebases

Prompt:

``` text
Summarize this repository in 10 bullet points.
```

Focus: - Purpose - Technologies - Entry point - Workflow

------------------------------------------------------------------------

## 2. Explaining Functions & Modules

Ask: - What does this function do? - Inputs/Outputs? - Time
complexity? - Side effects?

------------------------------------------------------------------------

## 3. Architecture Overview

Generate diagrams like:

``` text
Client
 ↓
API
 ↓
Service
 ↓
Database
```

Useful for onboarding.

------------------------------------------------------------------------

## 4. Navigating Repositories

Find: - Main entry file - Config - Routes - Models - Services - Tests

------------------------------------------------------------------------

# Module 7 --- AI for Data & ML Code

## 1. Data Preprocessing

Generate: - Missing value handling - Encoding - Scaling - Cleaning

------------------------------------------------------------------------

## 2. Feature Engineering

Examples: - One-hot encoding - Feature selection - Polynomial features

------------------------------------------------------------------------

## 3. Model Training Pipelines

Generate: - Data split - Model creation - Training - Saving model

Frameworks: - scikit-learn - PyTorch - TensorFlow

------------------------------------------------------------------------

## 4. Evaluation Code

Metrics: - Accuracy - Precision - Recall - F1-score - ROC-AUC

Visualization: - Confusion matrix - ROC curve

------------------------------------------------------------------------

## 5. Experiment Scripts

Automate: - Logging - Hyperparameters - Metrics - Model saving

Example: - MLflow - Weights & Biases

------------------------------------------------------------------------

# Module 8 --- AI for Automation

## 1. Script Generation

Generate scripts for: - Rename files - Backup folders - CSV processing -
PDF merging

------------------------------------------------------------------------

## 2. Workflow Automation

Examples: - Scheduled jobs - CI scripts - Deployment scripts

------------------------------------------------------------------------

## 3. Data Pipelines

Typical ETL

    Extract
    ↓
    Transform
    ↓
    Load

------------------------------------------------------------------------

## 4. DevOps Scripts

Generate: - Dockerfiles - GitHub Actions - Kubernetes YAML - Shell
scripts

------------------------------------------------------------------------

## 5. Documentation Automation

Generate: - README - API docs - Changelog - Release notes

------------------------------------------------------------------------

# Module 9 --- AI Coding Tools Awareness

## IDE-Based Assistants

Examples: - GitHub Copilot - Cursor - Windsurf - Continue

Best for: - Inline suggestions - Refactoring

------------------------------------------------------------------------

## Chat-Based Assistants

Examples: - ChatGPT - Claude - Gemini

Best for: - Design - Learning - Debugging

------------------------------------------------------------------------

## CLI-Based Tools

Examples: - Claude Code - Gemini CLI - Codex CLI - Aider

Useful for: - Terminal workflows - Large code edits

------------------------------------------------------------------------

## Code Review Assistants

Can: - Detect bugs - Suggest improvements - Find security issues

Human review is still required.

------------------------------------------------------------------------

# Module 10 --- Limitations of AI Coding

## 1. Hallucinated APIs

AI may invent: - Functions - Classes - Libraries

Always verify official documentation.

------------------------------------------------------------------------

## 2. Outdated Patterns

AI may use: - Deprecated APIs - Old syntax - Legacy libraries

------------------------------------------------------------------------

## 3. Overconfidence

Incorrect code may look convincing.

Rule: \> If you don't understand it, don't merge it.

------------------------------------------------------------------------

## 4. Dependency Mismatches

Problems: - Wrong package version - Missing dependency - Platform
incompatibility

Always check: - `requirements.txt` - `pyproject.toml` - Documentation

------------------------------------------------------------------------

## Best Practices

-   Verify generated code.
-   Read before executing.
-   Test every important change.
-   Keep prompts specific.
-   Never expose secrets.
-   Use version control.
-   Prefer official documentation for APIs.
-   Let AI assist---not replace---your reasoning.

# AI Workflow

``` text
Understand Problem
↓
Write Prompt
↓
Generate Code
↓
Review Logic
↓
Validate Security
↓
Write Tests
↓
Refactor
↓
Commit
```
