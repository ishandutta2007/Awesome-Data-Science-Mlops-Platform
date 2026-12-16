# Awesome-Data-Science-Mlops-Platform

# Top Data Science & MLOps Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on End-to-End Machine Learning Lifecycles, Experiment Tracking, Model Registries, Feature Stores, Distributed Training & Production Model Serving*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Science & MLOps Platforms**. These tools streamline the end-to-end machine learning lifecycle—uniting collaborative notebooks, reproducible container environments, experiment tracking, dataset/model versioning, hyperparameter optimization, scalable GPU training pipelines, high-throughput inference serving, and post-deployment drift monitoring.

**Examples** include Oracle Cloud Infrastructure (OCI) Data Science, Databricks Mosaic AI, Weights & Biases (W&B), Dataiku, Domino Data Lab, Amazon SageMaker, Google Cloud Vertex AI, Comet, ClearML, and Valohai (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for end-to-end MLOps & experiment tracking (`MLflow`, `ClearML`, `ZenML`, `Aim`, `DVC`), Kubernetes-native ML platforms & workflow orchestrators (`Kubeflow`, `Flyte`, `Metaflow`, `Nebari`), high-throughput model & LLM serving (`KServe`, `BentoML`, `Triton Inference Server`, `vLLM`, `Ray Serve`), and feature stores & drift observability (`Feast`, `Evidently AI`, `Arize Phoenix`) — ideal for ML engineers, data scientists, and AI platform teams building sovereign MLOps stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Mosaic AI & Data Intelligence Platform](https://databricks.com)**  
  Unified cloud data and AI platform integrating collaborative notebooks, managed MLflow, Unity Catalog model governance, Feature Engineering, distributed GPU training, and Mosaic AI Model Serving.

- **[Amazon SageMaker AI](https://amazon.com)**  
  Comprehensive cloud machine learning platform offering SageMaker Studio IDEs, automated MLOps pipelines, distributed training clusters, Feature Store, and multi-model inference endpoints.

- **[Google Cloud Vertex AI](https://google.com)**  
  Unified AI development platform combining Colab Enterprise, Vertex AI Pipelines, Model Registry, Feature Store, AutoML, and Gemini/open-model serving on TPU and GPU infrastructure.

- **[Weights & Biases (W&B)](https://wandb.ai)**  
  Leading AI developer platform providing experiment tracking, hyperparameter sweeps, dataset/model artifact versioning, W&B Weave LLM tracing, and collaborative reports.

- **[Oracle Cloud Infrastructure (OCI) Data Science](https://oracle.com)**  
  Managed cloud platform for data science teams featuring Accelerated Data Science (ADS) SDKs, collaborative notebook sessions, automated pipelines, and scalable model deployment.

- **[Domino Data Lab](https://domino.ai)**  
  Enterprise AI and MLOps platform centralizing multi-cloud GPU compute orchestration, reproducible Docker/Conda environments, model monitoring, and regulatory governance.

- **[Dataiku](https://dataiku.com)**  
  Collaborative enterprise AI platform uniting visual data preparation flows, Python/R/SQL coding notebooks, AutoML, and governed MLOps deployment pipelines.

- **[Comet](https://comet.com)**  
  Enterprise ML experiment management, model registry, and LLM evaluation (`Opik`) platform enabling teams to track, compare, explain, and monitor models at scale.

- **[ClearML Cloud](https://clear.ml)**  
  Hosted end-to-end MLOps suite uniting experiment tracking, remote GPU worker orchestration, data versioning, pipeline automation, and model serving.

- **[Valohai](https://valohai.com)**  
  MLOps automation platform focused on reproducible container-based ML pipelines, automatic version lineage, and multi-cloud/on-prem compute orchestration.

## Open-Source GitHub Projects

- **[MLflow](https://github.com)**  
  The industry-standard open-source MLOps platform for managing the end-to-end ML and GenAI lifecycle—featuring experiment tracking, reproducible projects, Model Registry, and LLM evaluation/tracing.

- **[Kubeflow](https://github.com)**  
  Cloud-native, Kubernetes-based machine learning platform providing multi-user Jupyter/RStudio notebooks, Kubeflow Pipelines, Katib hyperparameter tuning, and distributed training operators.

- **[ClearML (`clearml/clearml`)](https://github.com)**  
  Unified open-source MLOps suite combining an experiment manager, remote GPU agent orchestrator, dataset versioning, and automated ML pipeline execution with minimal code changes.

- **[ZenML](https://github.com)**  
  Extensible, stack-agnostic open-source MLOps framework standardizing reproducible ML and LLM pipelines across local workstations, cloud orchestrators, artifact stores, and model deployers.

- **[Flyte (Union.ai)](https://github.com)**  
  Scalable, Kubernetes-native workflow and ML orchestration platform featuring strongly typed Python tasks, isolated container execution, smart caching, and full data lineage.

- **[Metaflow (Netflix)](https://github.com)**  
  Human-centric data science and MLOps framework simplifying local-to-cloud execution, automatic artifact versioning, and elastic GPU scaling for Python and R workflows.

- **[DVC (Data Version Control)](https://github.com)**  
  Git-native ML experiment and data versioning tool tracking large datasets, model checkpoints, and reproducible DAG pipelines alongside source code without bloating Git repositories.

- **[Ray (Ray Train, Ray Tune & Ray Serve)](https://github.com)**  
  Unified open-source distributed compute framework for scaling Python workloads, multi-node deep learning training, hyperparameter tuning, and low-latency model serving.

- **[KServe](https://github.com)**  
  Standardized, Kubernetes-native serverless ML inference platform supporting autoscaling (scale-to-zero), canary rollouts, explainability, and multi-framework model serving.

- **[BentoML](https://github.com)**  
  Unified open-source model serving and AI inference framework packaging ML models and multimodal pipelines into production-ready, high-throughput Docker containers and APIs.

- **[NVIDIA Triton Inference Server](https://github.com)**  
  High-performance open-source inference serving software maximizing GPU/CPU utilization with dynamic batching, concurrent model execution, and TensorRT/ONNX/PyTorch backends.

- **[Feast](https://github.com)**  
  Leading open-source Feature Store bridging offline data warehouses and online low-latency key-value stores (Redis/Valkey, DynamoDB) to eliminate training-serving feature skew.

- **[Aim](https://github.com)**  
  Fast, open-source AI metadata and experiment comparison UI engineered to log, query, and visualize thousands of high-dimensional training runs, metrics, and system logs.

- **[Evidently AI](https://github.com)**  
  Open-source ML and LLM observability toolkit generating interactive dashboards and automated test suites for data drift, target drift, and production model performance degradation.

- **[Nebari](https://github.com)**  
  Opinionated, open-source cloud data science platform deploying collaborative JupyterHub, Dask Gateway, Argo Workflows, Keycloak SSO, and `conda-store` on Kubernetes.

- **[vLLM](https://github.com)**  
  High-throughput, memory-efficient open-source LLM inference and serving engine utilizing PagedAttention and continuous batching for production generative AI deployments.

- **[JupyterLab](https://github.com)** & **[marimo](https://github.com)**  
  Interactive computational notebook workspaces supporting real-time collaboration (`JupyterLab`) and reactive, pure-Python Git-friendly reproducibility (`marimo`).

- **[Optuna](https://github.com)**  
  Automatic hyperparameter optimization framework written in Python featuring define-by-run search spaces, efficient pruning algorithms, and parallel distributed study execution.

### Additional Strong Open-Source Options

- **[Arize Phoenix](https://github.com)** and **[Langfuse](https://github.com)** for OpenTelemetry-based LLM tracing, RAG debugging, and prompt evaluation inside MLOps pipelines.
- **[LakeFS](https://github.com)** and **[MinIO](https://github.com)** for Git-like data lake branching and S3-compatible artifact storage backing MLflow and DVC.
- **[ONNX Runtime (Microsoft)](https://github.com)** for cross-platform, hardware-accelerated model inference optimization across cloud GPUs, CPUs, and edge devices.
- **[Hugging Face Transformers & PEFT](https://github.com)** for standardized open-weight foundation model architectures, fine-tuning adapters, and tokenizers.
- Many community **Kubeflow / MLflow / KServe Terraform & Helm** blueprints for deploying turnkey MLOps stacks on AWS EKS, GCP GKE, Azure AKS, or bare-metal GPUs.
