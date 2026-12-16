<div align="center">

![Awesome Data Science & MLOps Platform](./assets/banner.svg)

<p>
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Data-Science-Mlops-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Science-Mlops-Platform?style=flat-square" alt="GitHub_Stars"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Data-Science-Mlops-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🚀 Awesome Data Science & MLOps Platform

## 🏆 Top Data Science, MLOps & LLMOps Platform Ecosystem

**Curated List of Enterprise SaaS Products & Open-Source GitHub Projects**  
*Focused on End-to-End Machine Learning Lifecycles, Experiment Tracking, Model Registries, Feature Stores, Distributed GPU Training & Production Model Serving*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Science, MLOps, and LLMOps**. These tools streamline the end-to-end machine learning lifecycle—uniting collaborative notebooks, reproducible container environments, experiment tracking, dataset and model versioning, hyperparameter optimization, scalable GPU training pipelines, high-throughput inference serving, and post-deployment drift monitoring.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **MLOps & Data Science Platform** market is estimated at **$3.3B–$5.8B in 2026** (growing at ~30%–45% CAGR), propelled by enterprise adoption of production AI, generative AI, and agentic workflows. The sector remains **highly fragmented**—split between cloud hyperscalers (AWS, GCP, Azure, Oracle), unified data/AI lakehouses (Databricks, Dataiku), and best-of-breed open-source and specialized LLMOps/MLOps tools—rather than a winner-take-all market.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SageMaker AI](https://amazon.com)** | Comprehensive cloud machine learning platform offering SageMaker Studio IDEs, automated MLOps pipelines, distributed training clusters, Feature Store, and multi-model inference endpoints. | Pay-as-you-go starting at ~$0.05/hour (`ml.t3.medium` notebook instances); training & inference billed per-second/hour by instance type | **2-month Free Trial** (from first resource): 250 hrs/mo `ml.t3.medium` notebooks, 50 hrs/mo `m4.xlarge`/`m5.xlarge` training, 25 hrs/mo `ml.m5.4xlarge` Data Wrangler, 25 GB Feature Store | ~$638B+ annual revenue / ~$2.3T+ market cap (Amazon) |
| **[Google Cloud Vertex AI](https://google.com)** | Unified AI development platform combining Colab Enterprise, Vertex AI Pipelines, Model Registry, Feature Store, AutoML, and Gemini/open-model serving on TPU and GPU infrastructure. | Pay-as-you-go starting per-million input/output tokens (Gemini models) or per node-hour for online prediction endpoints & custom training | **90-day Free Trial** with $300 GCP credits (note: general $300 trial credits exclude some Gemini/Vertex AI services); no permanent Vertex AI free tier (Google AI Studio offers a separate rate-limited free tier) | ~$350B+ annual revenue / ~$2.1T+ market cap (Alphabet/Google) |
| **[Oracle Cloud Infrastructure (OCI) Data Science](https://oracle.com)** | Managed cloud platform for data science teams featuring Accelerated Data Science (ADS) SDKs, collaborative notebook sessions, automated pipelines, and scalable model deployment. | Pay-as-you-go with no platform license fee; billed per OCPU-hour / GPU-hour for active notebook sessions, jobs, and model deployments | **30-day Free Trial** with $300 in cloud credits (~4,700 hrs of experimentation); no permanent Always Free tier for managed OCI Data Science | ~$53B+ annual revenue / ~$450B+ market cap (Oracle) |
| **[Databricks Mosaic AI & Data Intelligence Platform](https://databricks.com)** | Unified cloud data and AI platform integrating collaborative notebooks, managed MLflow, Unity Catalog model governance, Feature Engineering, distributed GPU training, and Mosaic AI Model Serving. | Pay-as-you-go DBU-hour model starting around $0.07–$0.35+ per DBU depending on workload & cloud tier | **Free Edition (Forever Free)**: serverless compute only, 1 `2X-Small` SQL warehouse, strict daily/monthly Fair Usage quotas; **14-day Business Free Trial** includes $400 in DBU credits | $190B valuation ($7B+ ARR) |
| **[Dataiku](https://dataiku.com)** | Collaborative enterprise AI platform uniting visual data preparation flows, Python/R/SQL coding notebooks, AutoML, and governed MLOps deployment pipelines. | Enterprise quote-based (third-party estimates typically start at several thousand $/month) | **Free Edition (Forever Free, Self-Hosted)**: up to 3 users, excludes automation/deployment & enterprise governance; **14-day Cloud Free Trial**: up to 5 users, 4 CPUs / 32 GiB RAM, 1 active API service | $3.7B valuation ($350M+ ARR) |
| **[Weights & Biases (W&B)](https://wandb.ai)** | Leading AI developer platform providing experiment tracking, hyperparameter sweeps, dataset/model artifact versioning, W&B Weave LLM tracing, and collaborative reports. | Pro Tier starts at **$60/month** (for small teams) | **Free Tier (Forever Free)**: up to 5 seats, 5 GB model/artifact storage/mo, 1 GB Weave LLM ingestion/mo, community support only (restricted to teams <50 employees) | ~$1.7B acquisition valuation by CoreWeave ($1.25B prior valuation) |
| **[Domino Data Lab](https://domino.ai)** | Enterprise AI and MLOps platform centralizing multi-cloud GPU compute orchestration, reproducible Docker/Conda environments, model monitoring, and regulatory governance. | Annual enterprise contracts (marketplace listings indicate baseline platform commitments starting ~$50,000–$150,000+/year) | **No permanent free tier**; **14-day Free Trial** available via NVIDIA LaunchPad or sales-assisted PoC on pre-configured accelerated infrastructure | ~$320M–$583M est. valuation (~$43M–$83M est. ARR) |
| **[Comet](https://comet.com)** | Enterprise ML experiment management, model registry, and LLM evaluation (`Opik`) platform enabling teams to track, compare, explain, and monitor models at scale. | Pro Tier starts at **$19/user/month** | **Free Tier (Forever Free)**: 1 user, 25,000 LLM/tracing spans/mo, 60-day data retention | ~$69.8M total funding (~$31M est. ARR) |
| **[ClearML Cloud](https://clear.ml)** | Hosted end-to-end MLOps suite uniting experiment tracking, remote GPU worker orchestration, data versioning, pipeline automation, and model serving. | Pro Plan starts at **$15/user/month** + usage (up to 10 users) | **Community Free Tier (Forever Free)**: up to 3 users, 100 GB artifact storage, 1 GB metric events, 1M API calls/mo | ~$11M–$16M total funding (~$4.3M–$4.5M est. ARR) |
| **[Valohai](https://valohai.com)** | MLOps automation platform focused on reproducible container-based ML pipelines, automatic version lineage, and multi-cloud/on-prem compute orchestration. | Per-user license starting around **$350/user/month** (unlimited projects, experiments, pipelines, and deployments) | **14-day Free Trial** (no permanent free tier): full core platform access with a limited allocation of complimentary serverless cloud compute | ~$10M–$17M est. valuation (~$3.4M est. ARR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Hugging Face Transformers](https://github.com/huggingface/transformers)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/transformers?style=social&color=white)](https://github.com/huggingface/transformers/stargazers)  
  State-of-the-art open-source library for machine learning, providing standardized model architectures, tokenizers, and training/inference utilities for text, vision, audio, and multimodal foundation models.

- **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  High-throughput, memory-efficient open-source LLM inference and serving engine utilizing PagedAttention and continuous batching for production generative AI deployments.

- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Industry-standard open-source platform to programmatically author, schedule, and monitor complex data engineering and ML training workflows as directed acyclic graphs (DAGs).

- **[Ray (Ray Train, Ray Tune & Ray Serve)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Unified open-source distributed compute framework for scaling Python workloads, multi-node deep learning training, hyperparameter tuning, and low-latency model serving.

- **[MLflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  The industry-standard open-source MLOps platform for managing the end-to-end ML and GenAI lifecycle—featuring experiment tracking, reproducible projects, Model Registry, and LLM evaluation/tracing.

- **[Prefect](https://github.com/prefecthq/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/prefecthq/prefect?style=social&color=white)](https://github.com/prefecthq/prefect/stargazers)  
  Modern Python workflow orchestration framework for building, observing, and reacting to resilient data and ML pipelines across local and cloud environments.

- **[marimo](https://github.com/marimo-team/marimo)** [![GitHub_Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Reactive, pure-Python notebook environment designed for reproducible data science, interactive exploration, and Git-friendly version control.

- **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Cloud-native, asset-centric orchestrator for data and ML pipelines with built-in lineage, type checking, and local-to-production testing.

- **[DVC (Data Version Control)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Git-native ML experiment and data versioning tool tracking large datasets, model checkpoints, and reproducible DAG pipelines alongside source code without bloating Git repositories.

- **[Kubeflow](https://github.com/kubeflow/kubeflow)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers)  
  Cloud-native, Kubernetes-based machine learning platform providing multi-user Jupyter/RStudio notebooks, Kubeflow Pipelines, Katib hyperparameter tuning, and distributed training operators.

- **[JupyterLab](https://github.com/jupyterlab/jupyterlab)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  Extensible web-based interactive development environment for notebooks, code, and data with real-time collaboration and rich extension support.

- **[Optuna](https://github.com/optuna/optuna)** [![GitHub_Stars](https://img.shields.io/github/stars/optuna/optuna?style=social&color=white)](https://github.com/optuna/optuna/stargazers)  
  Automatic hyperparameter optimization framework written in Python featuring define-by-run search spaces, efficient pruning algorithms, and parallel distributed study execution.

- **[NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server)** [![GitHub_Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  High-performance open-source inference serving software maximizing GPU/CPU utilization with dynamic batching, concurrent model execution, and TensorRT/ONNX/PyTorch backends.

- **[Kedro](https://github.com/kedro-org/kedro)** [![GitHub_Stars](https://img.shields.io/github/stars/kedro-org/kedro?style=social&color=white)](https://github.com/kedro-org/kedro/stargazers)  
  Open-source Python framework for creating reproducible, maintainable, and modular data science code using software engineering best practices.

- **[Metaflow (Netflix)](https://github.com/Netflix/metaflow)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white)](https://github.com/Netflix/metaflow/stargazers)  
  Human-centric data science and MLOps framework simplifying local-to-cloud execution, automatic artifact versioning, and elastic GPU scaling for Python and R workflows.

- **[BentoML](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Unified open-source model serving and AI inference framework packaging ML models and multimodal pipelines into production-ready, high-throughput Docker containers and APIs.

- **[Evidently AI](https://github.com/evidentlyai/evidently)** [![GitHub_Stars](https://img.shields.io/github/stars/evidentlyai/evidently?style=social&color=white)](https://github.com/evidentlyai/evidently/stargazers)  
  Open-source ML and LLM observability toolkit generating interactive dashboards and automated test suites for data drift, target drift, and production model performance degradation.

- **[Flyte (Union.ai)](https://github.com/flyteorg/flyte)** [![GitHub_Stars](https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white)](https://github.com/flyteorg/flyte/stargazers)  
  Scalable, Kubernetes-native workflow and ML orchestration platform featuring strongly typed Python tasks, isolated container execution, smart caching, and full data lineage.

- **[Feast](https://github.com/feast-dev/feast)** [![GitHub_Stars](https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white)](https://github.com/feast-dev/feast/stargazers)  
  Leading open-source Feature Store bridging offline data warehouses and online low-latency key-value stores (Redis/Valkey, DynamoDB) to eliminate training-serving feature skew.

- **[ClearML](https://github.com/clearml/clearml)** [![GitHub_Stars](https://img.shields.io/github/stars/clearml/clearml?style=social&color=white)](https://github.com/clearml/clearml/stargazers)  
  Unified open-source MLOps suite combining an experiment manager, remote GPU agent orchestrator, dataset versioning, and automated ML pipeline execution with minimal code changes.

- **[KServe](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Standardized, Kubernetes-native serverless ML inference platform supporting autoscaling (scale-to-zero), canary rollouts, explainability, and multi-framework model serving.

- **[Aim](https://github.com/aimhubio/aim)** [![GitHub_Stars](https://img.shields.io/github/stars/aimhubio/aim?style=social&color=white)](https://github.com/aimhubio/aim/stargazers)  
  Fast, open-source AI metadata and experiment comparison UI engineered to log, query, and visualize thousands of high-dimensional training runs, metrics, and system logs.

- **[ZenML](https://github.com/zenml-io/zenml)** [![GitHub_Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible, stack-agnostic open-source MLOps framework standardizing reproducible ML and LLM pipelines across local workstations, cloud orchestrators, artifact stores, and model deployers.

- **[Seldon Core](https://github.com/SeldonIO/seldon-core)** [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/seldon-core?style=social&color=white)](https://github.com/SeldonIO/seldon-core/stargazers)  
  Open-source platform to deploy, scale, and monitor machine learning models on Kubernetes with advanced traffic routing, A/B testing, and explainability.

- **[Nebari](https://github.com/nebari-dev/nebari)** [![GitHub_Stars](https://img.shields.io/github/stars/nebari-dev/nebari?style=social&color=white)](https://github.com/nebari-dev/nebari/stargazers)  
  Opinionated, open-source cloud data science platform deploying collaborative JupyterHub, Dask Gateway, Argo Workflows, Keycloak SSO, and `conda-store` on Kubernetes.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add new Data Science / MLOps platforms, update pricing or free-tier details, or fix broken links.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Science-Mlops-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Science-Mlops-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Science & MLOps Platform**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing updates
- 📢 **Sharing** it with your data science & MLOps community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
