# Cookiecutter NLO VASP Workflow Template

This Cookiecutter package generates a project with the same atomate2,
jobflow, FireWorks, SLURM, and NLOkit workflow layout used by this repository.

## Generate A Project

Install Cookiecutter in the environment where you scaffold projects:

```bash
pip install cookiecutter
```

Create a new project:

```bash
cookiecutter /public/home/yxcheng/vasp_projects/cookiecutter-nlo-workflows-vasp
```

The generated project keeps user-facing settings in:

- `configs/project.yaml`
- `configs/workflows.yaml`
- `configs/materials/<material>.yaml`

After generation, edit `configs/project.yaml` to replace or add input
structures under `inputs.structures` or `inputs.patterns`, then run:

```bash
conda run -n htvasp python bin/status.py
conda run -n htvasp python bin/run.py
```

`bin/run.py` submits configured workflows and then delegates queue submission to
FireWorks `qlaunch rapidfire` using the generated queue cap.
