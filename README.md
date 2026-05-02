#  LLM Decoding Behavior

This project explores how **decoding parameters affect Large Language Model outputs** using a single Jupyter Notebook experiment.

It focuses on understanding how randomness influences:

* Accuracy
* Creativity
* Clarity
* Instruction following

---

##  Objective

To analyze how different decoding settings (temperature and top-p) impact the behavior of a language model when given identical prompts.

---

##  Experiment Setup

All tests were run using the same prompt:

> “Explain what the internet is to a 6-year-old.”

### Configurations tested:

* Low Temperature: `0.2`
* Baseline: `0.7`
* High Temperature: `1.0`
* Low Top-p: `0.8`
* High Top-p: `0.95`

---

##  Key Findings

* Lower temperature produces **more stable and accurate responses**, but less flexibility in adapting to the audience
* Higher temperature increases **creativity**, but introduces inconsistencies and occasional errors
* Lower top-p makes outputs more **focused and deterministic**
* Higher top-p increases **diversity**, but reduces instruction adherence

---

##  Main Insight

> Decoding parameters control the balance between **reliability and creativity** in language model outputs.

* Lower randomness → better for structured and educational tasks
* Higher randomness → better for creative and exploratory tasks

---

##  Notebook

All experiments, outputs, and comparisons are contained in:
 [Click here to view Notebook](Inference_study.ipynb)

This includes:

* Prompt design
* Model outputs under different settings
* Comparative analysis

---

##  Conclusion

This experiment demonstrates that small changes in decoding parameters can significantly alter model behavior, even when the prompt remains identical.

