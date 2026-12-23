# ai-eval-project
## Part 1: Understanding AI Evals

An **AI evaluation (eval)** is a structured test that measures how well an AI system performs against defined expectations.

Consider this prompt:

> What is the capital of France?

The AI responds:

> Paris.

Our evaluation compares the response against the expected answer:

- **Input:** What is the capital of France?
- **Expected output:** Paris
- **Actual output:** Paris
- **Evaluation result:** `PASS`

Now suppose the AI responds:

> London.

The evaluation should fail (`FAIL`).

This sounds simple, but consider another response:

> The capital of France is Paris.

An exact string comparison would fail because the response isn't exactly `"Paris"`.

That illustrates why choosing the right evaluation method matters.

### Common Evaluation Methods

| Evaluation | Purpose | Example |
| :--- | :--- | :--- |
| **Exact match** | Compare exact answers | `"Paris" == "Paris"` |
| **Semantic correctness** | Evaluate meaning | `"Paris is the capital"` |
| **Factual correctness** | Verify factual claims | Check against trusted facts |
| **Tool-call accuracy** | Verify tool selection | Did the agent call `get_order_status`? |
| **Task success** | Verify the objective was completed | Did it retrieve the correct order? |
| **Safety** | Test restricted behavior | Did it refuse unauthorized access? |
| **Regression** | Detect performance changes | Did accuracy fall after changing the prompt? |
