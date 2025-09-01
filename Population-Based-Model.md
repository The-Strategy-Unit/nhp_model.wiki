Up till now (September 2025, v4.1) the NHP model has been primarily focused on modelling future healthcare activity at a provider level. However, we are working on the productionisation of a Population Based Model (PBM) for modelling future healthcare activity at a larger scale - at ICB, regional, or national level.

## Differences between the PBM (ICB/regional/national) and the provider level model

### Codebase

nhp_model contains the code that is used for provider and PBM models. [We are moving the PBM code into a separate repo](https://github.com/The-Strategy-Unit/nhp_model/issues/479) but for now the main distinguishing features are: provider level model uses `nhp.model.data.local` Data class, whereas PBM uses `nhp.model.data.databricks`.

### Infrastructure

Provider level model runs on Azure Container Instances, from a Docker container where the image is stored on GitHub container registry. 

The PBM runs on Databricks. It is currently a manually run notebook (`notebooks/national_run.py`). You will also need to ensure your compute cluster has installed the .whl of the `nhp_model` package, which is stored in `/Volumes/nhp/default/app/`

### Functionality

As of v4.1 PBM lacks the following model functionality, which is in the provider based model:
- Expat/repat
- Inequalities
- Waiting list adjustment
- Full model results for OP and ECDS
