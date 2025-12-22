# Privacy-Preserving Cross-Domain Healthcare Recommendation  
## via Federated Formal Concept Analysis (FedFCA)

This repository contains the reference implementation and experimental framework for the paper:

> **Privacy-Preserving Cross-Domain Healthcare Recommendation via Federated Formal Concept Analysis**  


## 📌 Overview

The rapid growth of Electronic Health Records (EHRs) combined with strict privacy regulations (e.g., GDPR, HIPAA) has made centralized healthcare recommendation systems increasingly impractical. This work proposes **FedFCA**, a **privacy-preserving, interpretable, and federated healthcare recommendation framework** that integrates:

- **Federated Learning (FL)** for decentralized model training  
- **Formal Concept Analysis (FCA)** for interpretable rule extraction  
- **Large Language Models (LLMs)** for semantic rule refinement, validation, and conflict resolution  

The framework enables multiple healthcare institutions to collaboratively generate clinically meaningful recommendations **without sharing raw patient data**.

---

## 🧠 Key Contributions

- **Federated Formal Concept Analysis (FedFCA):**  
  A mathematically grounded framework for distributed concept lattice construction under local differential privacy.

- **LLM-Augmented Rule Refinement:**  
  Integration of an LLM agent to expand, validate, and resolve conflicts in extracted healthcare rules.

- **Privacy Guarantees:**  
  Formal enforcement of **ε-local differential privacy (ε-LDP)** at each healthcare provider.

- **Interpretability & Clinical Consistency:**  
  FCA-based reasoning ensures transparent and explainable medical recommendations.

- **Extensive Experimental Validation:**  
  Evaluation on the **eICU Collaborative Research Database** under realistic IID and Non-IID federated settings.

---

## 🏗️ System Architecture

The proposed framework consists of:

1. **Local Concept Extraction**  
   Each Healthcare Service Provider (HSP) constructs a local FCA lattice from its perturbed (ε-LDP) data.

2. **Federated Aggregation**  
   Local lattices are securely aggregated using **supremum and infimum operations**, preserving lattice properties.

3. **LLM-Based Rule Refinement Pipeline**  
   An agentic LLM performs:
   - Rule extraction  
   - Semantic expansion  
   - Evidence-based validation  
   - Conflict resolution  
   - Formal rule representation  

---

## ⚙️ Experimental Settings

### Parameter Configuration

| Parameter | Description | Values |
|---------|------------|--------|
| Providers | Number of federated participants | {50, 100, 150, 200, 250} |
| Distribution | Data partitioning | IID, Non-IID |
| Privacy Budget (ε) | Local Differential Privacy noise | [0.1, 0.9] |
| Min Support | Concept / rule pruning threshold | {0.3, 0.5, 0.8} |
| LLM Parameters | Rule confidence & validation weights | τ = α = β = γ = 0.5 |
| Evaluation Metrics | Prediction & rule quality | MAE, MSE, RMSE, Precision, Recall, Novelty, Consistency, Utility |

---

## 📊 Evaluation Metrics

### Prediction Error Metrics
- **MAE** – Mean Absolute Error  
- **MSE** – Mean Squared Error  
- **RMSE** – Root Mean Squared Error  

### Rule Quality Metrics
- **Precision & Recall** – Clinical correctness and coverage  
- **Novelty** – Proportion of LLM-discovered rules  
- **Consistency** – Absence of logical conflicts  
- **Clinical Utility** – Expert-rated usefulness  

---

## 🧪 Baselines

The proposed approach is compared against:

- **FedRule**  
  Federated association-rule mining with differential privacy.

- **FedGNN**  
  Federated graph neural network with explainable rule extraction.

All baselines operate under the **same privacy budget and federation settings** to ensure fair comparison.

---

## 📈 Key Results

- **Lower and more stable MAE, MSE, and RMSE**, especially under Non-IID distributions  
- **Higher recall and consistency**, ensuring comprehensive and coherent clinical rules  
- **Improved novelty and clinical utility** due to LLM-based semantic enrichment  
- **Robustness to federation scale and parameter variation**

Overall, **FedFCA achieves a balanced trade-off between accuracy, robustness, privacy, and interpretability**, outperforming or matching state-of-the-art baselines in realistic federated healthcare scenarios.

---

## 🔐 Privacy Guarantees

- Formal **ε-LDP** guarantees at each provider  
- Secure aggregation via post-processing (privacy preserved by design)  
- Provable bounds on privacy loss under composition  

---

## 📚 Dataset

- **eICU Collaborative Research Database**  
  https://eicu-crd.mit.edu/

> Access requires credentialed approval due to patient privacy constraints.

---

## 📝 Citation

If you use this work, please cite:

```bibtex
@article{Sfaxi2025FedFCA,
  title={Privacy-Preserving Cross-Domain Healthcare Recommendation via Federated Formal Concept Analysis},
  author={Sfaxi, Saida and Sellami, Mokhtar and Gammoudi, Mohammed Mohsen},
  year={2025}
}

