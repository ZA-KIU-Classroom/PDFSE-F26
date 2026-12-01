# Beyond the first run (optional, never graded)

Nothing here is needed for Milestone 2. Read it if your first run went well and you want to know what teams do next.

**Run it without you.** Once your cases live in a file, a short script can call your prompt for each one and write the results file. The code-based checks become ordinary assertions. Keep any API key in an environment variable, never in the repo.

**Run it on every change.** A continuous integration job can run the code-based checks on every pull request and refuse a merge when the pass rate drops below a number you chose. That turns your budget from a rule you remember into a rule that enforces itself.

**Run it when nothing changed.** In 2023 researchers at Stanford and Berkeley asked the same questions of the same named model in March and again in June, and found large changes in its answers (Chen, Zaharia and Zou, "How Is ChatGPT's Behavior Changing over Time?"). If someone else runs your model, schedule a weekly run.

**Turn bad answers into cases.** Every wrong answer a real user meets becomes a new row in your eval set, with a line saying what it protects. That loop is how a product improves week after week without anyone needing a good memory.

**Read further.** Google's Site Reliability Workbook, chapter 2, on implementing SLOs. The OWASP Top 10 for LLM Applications, for prompt injection and the other common risks.
