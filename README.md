## 🖖 Star Trek Quiz

* 🐳 **Docker Hub:** https://hub.docker.com/r/dsohar/star-trek-quiz
* 💻 **GitHub Repository:** https://github.com/dsohar/star-trek-quiz
* 🚀 **GitOps Repository:** https://github.com/dsohar/GitOps
* 🏗️ **Terraform Repository:** https://github.com/dsohar/starfleet-engineering
* 📚 **Jenkins Shared Library:** https://github.com/dsohar/my-shared-library

## Overview

Star Trek Quiz is a Python web application built with Flask.

The application presents the player with a 10-question Star Trek: The Next Generation trivia quiz selected randomly from a larger question bank.

Each quiz contains:

* 3 easy questions worth 1 point each
* 4 medium questions worth 2 points each
* 3 hard questions worth 3 points each

The maximum possible score is 20 points.

After each answer, the player is shown whether the answer was correct and their current score. At the end of the quiz, the player can enter their name to save their score to the leaderboard or return to the home page without saving it.

The leaderboard displays the top 10 scores.

> **Leaderboard storage:** In the AWS Kubernetes deployment, quiz Pods mount a shared volume for the leaderboard JSON file. Scores survive a Pod restart, but the data is lost when the Terraform-managed EC2 environment is destroyed. The application rewrites the JSON file without coordinating concurrent writes, so simultaneous score submissions can overwrite each other. A standalone Docker container uses its own local leaderboard file.

---

## Technologies

* Python 3.14
* Flask
* Jinja2
* JSON
* Docker
* Kubernetes
* Helm
* Jenkins
* Trivy
* Argo CD

---

## Project Structure

```text
star-trek-quiz/
│
├── static/
│   └── favicon.ico
│
├── templates/
│   ├── home.html
│   ├── quiz.html
│   ├── result.html
│   ├── finish.html
│   └── leaderboard.html
│
├── helmchart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── NOTES.txt
│       ├── _helpers.tpl
│       ├── configmap.yaml
│       ├── deployment.yaml
│       ├── hpa.yaml
│       ├── ingress.yaml
│       ├── leaderboard-pvc.yaml
│       ├── podmonitor.yaml
│       ├── secret.yaml
│       └── service.yaml
│
├── app.py
├── star-trek-quiz.json
├── leaderboard.json
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── .dockerignore
├── .gitignore
└── README.md
```

### File Description

| File                                  | Purpose                                                          |
| ------------------------------------- | ---------------------------------------------------------------- |
| `app.py`                              | Main Flask application containing the routes and quiz logic.     |
| `star-trek-quiz.json`                 | Stores the quiz questions, answers and point values.             |
| `leaderboard.json`                    | Stores player names and scores.                                  |
| `templates/home.html`                 | Displays the main menu.                                          |
| `templates/quiz.html`                 | Displays the current quiz question and score.                    |
| `templates/result.html`               | Displays whether the selected answer was correct.                |
| `templates/finish.html`               | Displays the final score and allows the player to submit a name. |
| `templates/leaderboard.html`          | Displays the top leaderboard scores.                             |
| `static/favicon.ico`                  | Browser tab icon for the application.                            |
| `Dockerfile`                          | Defines how to build the Docker image.                           |
| `Jenkinsfile`                         | Defines the Jenkins CI and GitOps publishing pipeline.                 |
| `requirements.txt`                    | Lists the Python dependencies.                                   |
| `.dockerignore`                       | Excludes unnecessary files from the Docker image.                |
| `.gitignore`                          | Excludes unnecessary local files from Git.                       |
| `helmchart/.helmignore`               | Excludes unnecessary local files from Helm.                      |
| `helmchart/Chart.yaml`                | Defines the Helm chart metadata.                                 |
| `helmchart/values.yaml`               | Contains configurable values used by the Helm chart.             |
| `helmchart/templates/deployment.yaml` | Defines the Kubernetes Deployment and application Pods.          |
| `helmchart/templates/service.yaml`    | Defines the Kubernetes Service.                                  |
| `helmchart/templates/ingress.yaml`    | Defines the configurable Ingress.                                |
| `helmchart/templates/hpa.yaml`        | Defines the CPU-based Horizontal Pod Autoscaler.                 |
| `helmchart/templates/leaderboard-pvc.yaml` | Requests storage for the shared leaderboard.                 |
| `helmchart/templates/podmonitor.yaml` | Defines how Prometheus discovers quiz Pod metrics.               |
| `helmchart/templates/configmap.yaml`  | Creates the ConfigMap used for application configuration.        |
| `helmchart/templates/secret.yaml`     | Creates the Kubernetes Secret used for the Flask secret key.     |
| `helmchart/templates/_helpers.tpl`    | Contains reusable Helm template labels.                          |
| `helmchart/templates/NOTES.txt`       | Displays information after a Helm install or upgrade.            |

---

## Running the Application With Docker

The application is available as a pre-built image on Docker Hub.

Run the latest version:

```bash
docker run --rm -p 5001:5001 dsohar/star-trek-quiz:latest
```

Then open your browser and navigate to:

```text
http://localhost:5001
```

If the image is not already available locally, Docker will automatically pull it from Docker Hub.

### Running a Specific Version

To run a specific version, choose an existing tag from the Docker Hub repository and replace `<IMAGE_TAG>`:

```bash
docker run --rm -p 5001:5001 dsohar/star-trek-quiz:<IMAGE_TAG>
```

### Docker Image

Docker Hub repository:

`dsohar/star-trek-quiz`

Jenkins publishes a build-numbered image and also updates `latest`. Tags can be deleted or changed; check Docker Hub for available tags. Pin a versioned tag when you need a specific build.

---

## Running the Application With Kubernetes and Helm

The Helm chart deploys the application to Kubernetes using the Docker image from Docker Hub.

The deployment includes:
* A CPU-based Horizontal Pod Autoscaler, configured by default for 1 to 3 replicas
* A ClusterIP Service
* A configurable Ingress, defaulting to NGINX
* A ConfigMap
* A Kubernetes Secret
* A shared leaderboard volume claim and a PodMonitor for Prometheus metrics
* Liveness and readiness probes
* CPU and memory resource requests and limits
* Pod anti-affinity to prefer distributing replicas across different Kubernetes nodes.

Ingress is enabled by default. To render or install the chart without an Ingress, set `ingress.enabled=false`.

The chart defaults to the `latest` image tag. This section describes a **direct Helm release**; it is separate from the Argo CD GitOps workflow below. Do not manage the same Kubernetes resources through both methods.

### Install the Application

```bash
helm install enterprise ./helmchart \
  --set-string secret.secretKey="your-secret-key"
```

Check the deployed resources:

```bash
kubectl get pods
kubectl get service
kubectl get ingress
```

The chart constructs the host from `ingress.ip` (default `192.168.49.2`) and routes `/`. Set `--set ingress.ip=<INGRESS-IP>` on install or upgrade if needed, and ensure the NGINX ingress controller and DNS routing are available. Then open:

```text
http://enterprise.<INGRESS-IP>.nip.io/
```


### Upgrade the Application

To update a direct Helm release, run the following from the repository. To deploy a particular image, add `--set-string image.tag=<IMAGE_TAG>`. Reusing `latest` alone does not guarantee a rollout when the manifest is unchanged:

```bash
helm upgrade enterprise ./helmchart \
  --set-string secret.secretKey="your-secret-key"
```

### Roll Back

To roll back to a previous Helm revision:

```bash
helm rollback enterprise <revision>
```

---

## Jenkins CI and GitOps Deployment

The Jenkins pipeline uses a Kubernetes-based agent and loads the `my-shared-library` Jenkins shared library. The active pipeline stages are currently defined in the Jenkinsfile; the shared library's SonarQube calls remain commented out.

After checkout, Jenkins builds a Docker image in parallel with a Trivy filesystem scan. A smoke test then starts the image and checks the application's `/health` endpoint before the image is published. If the health check fails, the pipeline stops. Next, Jenkins runs three stages in parallel: a Trivy image scan, a Semgrep source-code scan, and a SonarQube placeholder that prints a message. Trivy reports HIGH and CRITICAL findings and fails the build if it finds a CRITICAL vulnerability. Semgrep findings are reported without failing the build.

Jenkins tags the image as `2.2.<BUILD_NUMBER>` and pushes that version and `latest` to Docker Hub.

Jenkins renders `./helmchart` with `helm template`, setting the image tag to the current build number. It commits the generated manifest to the [GitOps repository](https://github.com/dsohar/GitOps), under: `systems/<department>/<environment>/star-trek-quiz.yaml`

For the AWS deployment, Jenkins renders the Ingress for Traefik with the `quiz.danielsohar.com` hostname. The chart's direct-install defaults use NGINX and a hostname based on `ingress.ip`.

The Jenkins job provides department and environment choices, defaulting to `engineering` and `dev`. The Argo CD ApplicationSet currently discovers dev manifests and creates an Application for each one. Each Application deploys to the namespace named after its department, creating the namespace if needed.

The generated Applications automatically sync Git changes, restore manual changes with self-healing, and prune resources that have been removed from their desired manifests.

### Argo CD sync and rollback

For the current dev setup, Argo CD automatically syncs changes committed to the GitOps repository. Check the Application in Argo CD to confirm it becomes Synced and Healthy and that the Pods use the expected image tag.

To roll back a GitOps deployment, restore the desired manifest in Git and commit the change. Argo CD will then sync that version. Direct `helm install`, `helm upgrade`, and `helm rollback` manage a separate Helm release and are not the GitOps deployment or rollback procedure.

The repository layout allows additional environment folders, but QA and production clusters and their Argo CD destination mappings have not yet been configured.

### Course project limitations

* **Leaderboard:** The Kubernetes deployment uses a shared JSON file on single-node storage. Scores do not survive `terraform destroy`, and simultaneous score submissions can overwrite each other because writes are not coordinated.
* **Flask secret:** The chart's `replace-me` value is a demo placeholder. The generated GitOps manifest includes it as Kubernetes Secret `stringData`; use an appropriate secret-management approach for a real deployment and do not commit real keys.
* **Trivy:** The scans report HIGH and CRITICAL findings. CRITICAL vulnerabilities fail the pipeline. HIGH vulnerabilities are reported only.
* **Ingress:** By default, the hostname uses the Helm release name and `ingress.ip` to form `<release-name>.<IP>.nip.io`. The default IP is specific to the exercise; set `ingress.ip` for your cluster or provide a complete hostname with `ingress.host`.

---

## Running the Application Locally

### Requirements

* Python 3.14
* pip

### Clone the Repository

```bash
git clone https://github.com/dsohar/star-trek-quiz.git
cd star-trek-quiz
```

### Create a Virtual Environment

#### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

#### Windows

```cmd
python -m venv .venv
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Start the Application

```bash
python app.py
```

Open your browser and navigate to:

```text
http://localhost:5001
```

---

## Versions

### v2.2.x

* Added a Jenkins pipeline running on a Kubernetes agent
* Added Docker Hub publishing with build-numbered tags and `latest`
* Added Trivy filesystem and image scans and a Semgrep source-code scan
* Added a SonarQube placeholder for future integration
* Added parallel pipeline stages and a pre-publish smoke test
* Added Helm manifest generation with the build-numbered image tag
* Added publishing of generated manifests to the GitOps repository
* Added an Argo CD ApplicationSet with department namespaces, automatic sync, self-healing, and pruning

### v2.1.0

* Added Kubernetes deployment using Helm
* Added Deployment, Service and Ingress resources
* Added ConfigMap and Kubernetes Secret
* Added liveness and readiness health checks
* Added CPU and memory resource requests and limits
* Added pod anti-affinity for distributing replicas across Kubernetes nodes
* Added Helm upgrade and rollback support

### v2.0.0

* Added complete 10-question games
* Added easy, medium and hard question difficulty levels
* Added point-based scoring
* Expanded the Star Trek: The Next Generation question bank
* Added Flask session-based game state
* Added player name submission
* Added a top-10 leaderboard
* Added a home screen
* Added a browser favicon

### v1.0.0

* Initial Flask application
* Random Star Trek trivia questions
* Docker support
* Docker Hub distribution
