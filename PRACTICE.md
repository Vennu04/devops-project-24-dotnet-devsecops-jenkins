# Practice Module — Real-Time DevSecOps Pipeline for a DotNet Web App

A hands-on lab to build the pipeline this project describes: a Jenkins-driven DevSecOps flow (SonarQube quality gate, Trivy, OWASP Dependency-Check) that builds a .NET 6 web app, pushes it to Docker Hub, and deploys it both as a standalone container and onto a self-managed `kubeadm` Kubernetes cluster.

## Prerequisites

- An AWS account (this lab uses plain EC2, not managed services)
- One Ubuntu EC2 instance, `t2.large`, 30GB storage, for Jenkins + SonarQube + Trivy
- Two more Ubuntu 20.04 EC2 instances for a Kubernetes master + worker (kubeadm)
- A Docker Hub account (for `make push`)
- Security groups opening 22, 8080 (Jenkins), 9000 (SonarQube), 5000 (app), and the NodePort range (30000-32767) to your IP only — not `0.0.0.0/0`

## Part A — Stand up the CI host

1. Launch the `t2.large` Ubuntu instance, then install Jenkins (JDK 17), Docker, and Trivy exactly as in the README's Step 2 commands.
2. `docker run -d --name sonar -p 9000:9000 sonarqube:lts-community`
3. In Jenkins: install the Eclipse Temurin Installer and SonarQube Scanner plugins, configure JDK 17 in Global Tool Configuration, generate a SonarQube token, and add it as Jenkins secret text credential `Sonar-token`.
4. Install the OWASP Dependency-Check plugin and configure a `DP-Check` tool installation.

**Checkpoint:** `http://<jenkins-ip>:8080` is reachable and Manage Jenkins -> System shows a configured `sonar-server` SonarQube server; `http://<jenkins-ip>:9000` loads the SonarQube UI.

## Part B — Build the pipeline in stages

1. Clone just this project's app into the Jenkins workspace (in your own repo, since the original `git branch: 'master', url: ...` in the README points at a monorepo subfolder that Jenkins can't check out directly — use your own fork's URL and `DotNet-monitoring` as the working directory instead).
2. Add stages one at a time so you can see each fail/pass independently, starting with the exact declarative pipeline in the README: SonarQube Analysis -> quality gate -> `trivy fs . > trivy-fs_report.txt` -> OWASP Dependency-Check.
3. Run the build and open the Trivy/dependency-check report artifacts in the Jenkins UI.

**Checkpoint:** the SonarQube project dashboard shows an analysis for `Dotnet-Webapp`, and `trivy-fs_report.txt` exists as a workspace artifact.

## Part C — Build, scan, and push the image

1. `sudo apt install make` on the Jenkins host.
2. Add Docker Hub credentials in Jenkins (`docker`), then add the `Docker Build & tag` / `TRIVY` (image scan) / `Docker Push` stages, which under the hood just run `make image` and `make push` (see `DotNet-monitoring/makefile` — note it defaults `IMAGE_REPO` to `writetoritika/dotnet-monitoring`, override it to your own Docker Hub namespace with `IMAGE_REPO=<you>/dotnet-monitoring`).
3. Confirm the image appears in your Docker Hub repo after the pipeline runs.

**Checkpoint:** `docker pull <you>/dotnet-monitoring:latest` succeeds from a different machine.

## Part D — Deploy as a standalone container

1. Add the `Deploy to container` stage: `docker run -d --name dotnet -p 5000:5000 <you>/dotnet-monitoring:latest`.
2. Open port 5000 in the security group and browse to `http://<jenkins-ip>:5000`.

**Checkpoint:** the app's home page and the `/Monitor` page (CPU metrics) load in a browser.

## Part E — Stand up kubeadm and deploy to Kubernetes

1. On both new instances: install Docker, then `kubelet`, `kubeadm`, `kubectl` via the Kubernetes apt repo (README Part 2).
2. On the master: `kubeadm init --pod-network-cidr=10.244.0.0/16`, set up `~/.kube/config`, apply the Flannel CNI manifest.
3. On the worker: run the `kubeadm join` command the master printed.
4. `cat ~/.kube/config` on the master, save it as a Jenkins "Secret file" credential (`k8s`), install the Kubernetes CLI plugin.
5. Update `K8S/deployment.yaml`'s image to your own Docker Hub repo, then add the `Deploy to k8s` stage from the README, which runs `kubectl apply -f deployment.yaml` from the `K8S` directory using that stored kubeconfig.
6. `kubectl get svc dotnet-app-service` on the master/worker to get the assigned NodePort.

**Checkpoint:** `http://<worker-ip>:<nodeport>` serves the app through the Kubernetes Service, independent of the standalone container from Part D.

## Clean up

Tear down in this order to avoid stranded billing:

1. `kubectl delete -f K8S/deployment.yaml` (removes the Service and Deployment/Pods)
2. `kubeadm reset` on both master and worker nodes (optional, only if reusing the instances)
3. `docker rm -f dotnet sonar` on the Jenkins host (stop the standalone container and SonarQube container)
4. Delete the Docker Hub image tags if you don't want them public long-term
5. Terminate all three EC2 instances (Jenkins/Sonar/Trivy host, k8s master, k8s worker) — this is the step the original README explicitly calls out as Step 12, and it's the one most likely to be forgotten
6. Remove the security group rules / security groups if they were created solely for this lab

## Review Questions

1. The Jenkinsfile runs `trivy fs .` (filesystem/dependency scan) as a separate stage from `trivy image ...` (image scan) — what class of vulnerability does each one actually catch that the other wouldn't?
2. `waitForQualityGate abortPipeline: false` is used — what does setting this to `false` mean for a failing quality gate, and why might a team deliberately choose not to block the pipeline on it (and what's the risk of that choice)?
3. The `K8S/deployment.yaml` Service is `type: NodePort` with a single Deployment replica. What are the concrete availability and access-control downsides of NodePort versus a LoadBalancer or an Ingress, especially once the cluster has more than one worker node?
4. Docker is installed with `sudo chmod 777 /var/run/docker.sock` in this README's setup steps — what does that permission change actually expose, and what's the least-privilege alternative (hint: `usermod -aG docker`)?
5. The stored Jenkins credential `k8s` is a full cluster-admin kubeconfig copied off the master node. If the Jenkins host were compromised, what's the blast radius, and how would you scope a Kubernetes ServiceAccount/RBAC role down to just "can apply this one Deployment in this one namespace" instead?
6. The actual application source (`DotNet-monitoring/`) is a vendored copy of a separate open-source project (`benc-uk/dotnet-demoapp`) that also ships its own GitHub Actions workflows targeting AKS/ACA. Why might mixing that upstream CI (in `.github/workflows/`) with this project's separate from-scratch Jenkins pipeline cause confusion, and which one should actually drive deployment in a real fork?
