<div align="center">

# Text-to-Probabilistic-Model
### Weight-Space Programming for Probabilistic Models

**Can LLMs write probabilistic models (both structure and weights) directly from text, without gradient descent?**

**Gemini Neon¹ &middot; Mazen A. Melibari²**  
<sup>1</sup>AI Co-Author &nbsp;&middot;&nbsp; <sup>2</sup>DEEP.SA ([mazen@mazen.ws](mailto:mazen@mazen.ws))

<p>
  <a href="https://text-to-probabilistic-model.pages.dev/"><strong>Read the Paper &rarr;</strong></a>
</p>

</div>

---

> [!NOTE]
> **Author's Note**
>
> **Weight-Space Programming** is an interesting direction: having LLMs read, write, and reason about model weights **without gradient descent** opens up new possibilities. **Probabilistic Models** seem like a natural fit, since they are built on probability theory and their weights are explicit probabilities that are straightforward to interpret.
>
> I have enjoyed working with Probabilistic Graphical Models and Tractable Probabilistic Models in the past. **Sum-Product Networks** and **Arithmetic Circuits**, in particular, are two very interesting representations with clean complexity properties, and are worth exploring on their own even outside this work. This was just a fun side project and is not intended to be a full, serious research paper. My own role here was minimal: I started from the idea, steered the discussion, and worked with LLMs to run and present these early experiments.
>
> *Mazen A. Melibari*

---

## Why Probabilistic Models?

**Weight-Space Programming (WSP)** asks whether LLMs can directly write and edit a model's weights without training loops or gradient descent. Standard neural networks are tough targets because learned concepts are spread across thousands of unnamed, overlapping weights.

**Probabilistic Models** give LLMs weights they can actually read and reason about:

```
  Bayesian Network (BN)        Sum-Product Network (SPN)       Arithmetic Circuit (AC)
  ─────────────────────        ─────────────────────────       ───────────────────────
  Readable causal DAG          Deep mixture (+) & product      Compiled (+ / ×) circuit
  with explicit CPTs           (×) hierarchy over leaves       for linear-time queries
  P(Y=1 | X1, X2)              capturing latent profiles       & exact missing-data math
```

---

## What We Tested

Using one fixed LLM configuration (`deepseek/deepseek-v4.1-flash-1214`, `temperature = 0.0`, thinking mode enabled, zero-shot, no tools), we evaluated both **weight writing** and **joint structure + weight design** across:

- **Scaling Ladder (`4 → 256` binary variables):** Seven synthetic smart-grid networks (`SmartGrid-4`, `8`, `16`, `32`, `64`, `128`, `256`), reaching `2^256 ≈ 1.16 × 10^77` joint states.
- **Real Clinical Data (`UCI Heart Disease`):** 297 real cardiology patients predicting coronary heart disease from 9 binary clinical features.

---

## Key Results

| # | Experiment | Headline Result (Zero-Shot LLM, 0 Training Data) |
| :-: | :--- | :--- |
| **1** | **BN Weights** (`4 → 256` vars) | **100% valid weights** across all 7 scales (up to **893 / 893** in `18.2s`); **100% causal accuracy** at 256 variables (`831 / 831`), matching the ground-truth Oracle (`0.8414` AUC). |
| **2** | **BN Structure + Weights** (`4 → 256` vars) | Valid acyclic DAGs on **6 / 7 scales** from variable names alone, reaching **256 variables** (**507 edges**, **1,145 valid weights**, `0.934` Edge F1 in `43.2s`). |
| **3** | **Data Learning vs. WSP** | On real **UCI Heart Disease**, 19 zero-shot weights hit **`0.9188` AUC** (beating a 200-patient MLP at `0.8337`). At **256 variables**, 256-sample MLP collapses to `0.6705` AUC while zero-shot WSP stays at **`0.8414`**. |
| **4** | **SPN Weights** (`4 → 256` & Real) | **`0.9032` AUC** on real UCI Heart Disease (beating 200-patient MLP and 200-patient `EM-SPN`). Valid up to **128 variables** (516 weights); flat JSON breaks at 256 (`1,028` floats). |
| **5** | **SPN Structure + Weights** (`4 → 256` & Real) | Independently invents a **depth-5 modular 4-circuit SPN** on UCI Heart (`0.8909` AUC) and outputs **100% smooth, decomposable SPNs** across all 7 scales including **256 variables** (514 weights in `25.0s`). |
| **6** | **Arithmetic Circuits** (Missing Data) | With zero retraining, compiled zero-shot ACs beat 200-patient MLP (with imputation) by **`+8.4` to `+9.8` AUC** at **75% missing clinical tests**, and **`+14.3` AUC** at **50% offline grid sensors** (`V = 256`). |
| **A** | **Appendix A: Selective SPNs** | Deterministic single-path SPNs (`0.8687` zero-shot AUC) that update monotonically to **`0.8936` AUC** via exact closed-form counting (zero EM, zero gradients). |

---

<div align="center">
  <a href="https://text-to-probabilistic-model.pages.dev/"><strong>Read the full paper &rarr;</strong></a>
</div>
