# CI/CD Tools and Practices Final Project Template

## Project name: ci-cd-final-project

Final project for the Coursera course **CI/CD Tools and Practices**. It contains a Flask counter microservice with a
GitHub Actions CI workflow and Tekton/OpenShift CD pipeline definitions.

## Usage

This repository was created from the course template. Name your repo: `ci-cd-final-project`.

## Setup

After entering the lab environment you will need to run the `setup.sh` script in the `./bin` folder to install the prerequisite software.

```bash
bash bin/setup.sh
```

Then you must exit the shell and start a new one for the Python virtual environment to be activated.

```bash
exit
```

## Tasks

| Exercise | Deliverable | Location |
| --- | --- | --- |
| 1-3 | GitHub Actions CI workflow (checkout, install, flake8 lint, nose tests) | `.github/workflows/workflow.yml` |
| 4 | Validate workflow run (Actions tab, `gh run list`, `gh run view <run-id> --verbose`) | GitHub Actions |
| 5 | Tekton `cleanup` task | `.tekton/tasks.yml` |
| 6 | Tekton `nose` task | `.tekton/tasks.yml` |
| 7 | OpenShift pipeline: cleanup, git-clone, flake8, nose, buildah, deploy | `.tekton/pipeline.yml`, `.tekton/pvc.yml` |

### OpenShift commands (Exercise 7)

```bash
kubectl apply -f .tekton/tasks.yml
kubectl apply -f .tekton/pvc.yml      # PVC oc-lab-pvc, 1Gi, storageclass skills-network-learner
kubectl apply -f .tekton/pipeline.yml # optional: or build the pipeline in the console
```

Deploy step command:

```bash
oc create deployment $(params.app-name) --image=$(params.build-image) --dry-run=client -o yaml | oc apply -f -
```

### Evidence to capture in the lab (cannot be generated offline)

- `oc-pipelines-console-pvc-details.png`, `oc-pipelines-oc-final.png`, `oc-pipelines-oc-green.png`
- `cicd-github-validate` (output of `gh run view <run-id> --verbose`)
- `oc-pipelines-app-logs` (the SERVICE RUNNING log lines)

## License

Licensed under the Apache License. See [LICENSE](/LICENSE)

## Author

Skills Network

## <h3 align="center"> © IBM Corporation 2023. All rights reserved. <h3/>
