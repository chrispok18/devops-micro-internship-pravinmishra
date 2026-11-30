# DMI with Agentic AI — Cohort 3

# Final Project Submission

Part of the DevOps Micro Internship (DMI) with Agentic AI

**Individual Cloud Deployment · Claude Code · Portfolio Evidence**

**Submission deadline:** 28 Nov 2026  

**Submission link:** [To be added by the DMI team]

## Student Details

| Field | Your response |
| --- | --- |
| Full name | Christian Aryee |
| Cohort 3 group | Group 2 ✍️ |
| GitHub username | chrispok18 |
| LinkedIn profile URL | https://www.linkedin.com/in/caryee/ ✍️ |
| Individual platform repository URL | https://github.com/chrispok18/petclinic-platform |

## Purpose

Build and deploy a platform for the existing Spring Petclinic Microservices application on your selected cloud platform individually. Use **Claude Code** to support platform engineering, review, and troubleshooting, while keeping infrastructure-changing decisions under human control.

## How to Complete This Document

Complete **Part A**. Submit **one completed document per student**. 

| Part | Required outcome |
| --- | --- |
| **Part A — Individual Project Deployment** | Personally build and deploy your own platform on your selected cloud platform using Claude Code, verify the application, and document your work. |


**Cloud deployment on AWS or Azure and Claude Code use are mandatory in both parts.** A local-only Docker Compose deployment does not satisfy either part. Local runs may be included as preparation evidence. 


### Cloud and Architecture Choices

Choose **AWS or Azure** for each project and record your choice in A1. You do not need to deploy to both cloud providers or submit separate dev and prod evidence. Both projects must run on Kubernetes and use Claude Code.

You may adapt the networking, services, resource sizes, deployment tools, and monitoring design to suit your project. NAT gateways and higher-cost resources are allowed. Record significant decisions and their trade-offs in the architecture decision section for each project. No additional screenshots are required for those decisions.


### Repository Responsibilities

| Repository | Purpose | Student responsibility |
| --- | --- | --- |
| [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | Existing application source code | Use the supplied application without modifying its application code. |
| Team platform repository | Team infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | One team member forks the [platform starter repository](https://github.com/pravinmishraaws/petclinic-platform) and adds all team members as collaborators. Use this shared repository, work on separate branches, and review changes through pull requests before merging into `main`. |
| Individual platform repository | Individual infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | Keep your individual implementation and deployment in a separate repository. |

Platform starter repository: [Petclinic Platform](https://github.com/pravinmishraaws/petclinic-platform). Adapt its cloud-specific configuration for Azure if you choose Azure.

Keep platform code and configuration in your platform repository. Use the project guidelines as your starting point and document architecture changes in the decision section below.


### Evidence Instructions

1. Replace every response placeholder with your own answer or link.

2. Include the required repository URLs, presentation links, and evidence.

3. Record the cloud region and deployment date for the project.

4. Remove credentials, tokens, private keys, and sensitive values from screenshots and logs. Do not commit secrets or Terraform state files.

5. Capture deployment evidence before cleanup. If the application is unavailable after cleanup, include dated screenshots and verification output.

6. Check that mentors can access your repositories, presentation, recording, screenshots, and published posts.


### Mandatory Agentic AI Evidence — Both Parts

Use Claude Code throughout your platform engineering workflow to support planning, infrastructure development, deployment, review, and troubleshooting. Include screenshots and brief explanations showing how you used Claude Code, reviewed its recommendations, and validated the results.

For **individual projects**, include focused evidence showing:

- A platform task you completed using Claude Code.

- How Claude Code assisted with implementation, review, or troubleshooting.

- How you reviewed its recommendations and verified the results.

Include relevant screenshots and brief explanations. Review and approve infrastructure changes before applying them.

---

# Part A — Individual Cloud Deployment

Complete this part personally. Include evidence of your own platform work, Claude Code workflow, cloud deployment, and verification.

## Task A1 — Deployment Details

### Goal

Record your individual platform repository and cloud deployment details.

### Evidence

| Field | Your response |
| --- | --- |
| Individual platform repository URL | https://github.com/chrispok18/petclinic-platform (CI workflow in my application fork: https://github.com/chrispok18/spring-petclinic-microservices) |
| Cloud platform | AWS |
| Cloud region | eu-central-1 (Europe, Frankfurt) |
| Cloud services used | Amazon EKS 1.37 (managed node group, 2 × t4g.large Graviton/ARM64), Amazon VPC (2 public subnets, Internet Gateway, security groups), Elastic Load Balancing (Application Load Balancer via the AWS Load Balancer Controller), Amazon RDS for MySQL 8.0 (db.t4g.micro), Amazon ECR (8 private repositories), AWS Secrets Manager, AWS IAM (IRSA roles and a GitHub Actions OIDC provider), Amazon S3 + DynamoDB (Terraform remote state and locking), Amazon CloudWatch Logs (EKS control-plane logs). In the cluster: ArgoCD, Helm, External Secrets Operator, Prometheus, Grafana, Zipkin. CI: GitHub Actions. |
| Deployment date | 21 November 2026 |
| Application URL | http://petclinic-dev-alb-811440813.eu-central-1.elb.amazonaws.com (removed on 21 November 2026 after verification — see A8) |

---

## Task A2 — Platform Repository and Architecture

### Goal

Show your individual platform architecture and explain how your repository is organized.

### Evidence

### Architecture Diagram

![Architecture diagram](screenshots/01-A2-diagram-architecture.png)

Source file: [`docs/architecture.drawio`](https://github.com/chrispok18/petclinic-platform/blob/main/docs/architecture.drawio)

- **Traffic:** User → ALB (HTTP 80) → api-gateway pod (IP target, port 8080) → customers / vets / visits / genai services (found through Eureka) → RDS MySQL (port 3306, only from the node security group).
- **CI:** application fork → GitHub Actions → OIDC role (no stored AWS keys) → 8 ARM64 images pushed to ECR, tagged with the commit SHA.
- **CD:** petclinic-platform repo (Helm chart + values) → ArgoCD (auto-sync) → `petclinic-dev` namespace.
- **Secrets:** Secrets Manager → External Secrets Operator (IRSA) → Kubernetes Secret → pods.
- **Monitoring:** Prometheus, Grafana and Zipkin, plus Eureka and Spring Boot Admin for service health.

### Architecture Decisions and Changes

| Field | Your response |
| --- | --- |
| Decision name | Dev environment only |
| Decision status | Accepted |
| Context | The starter spec describes dev and prod. This project only asks for one working deployment, and I have limited time next to a full-time job and my studies. |
| Decision | Build and verify **dev** only. Prod values stay documented in the spec but are not built. |
| Consequences | Half the cost and time. Trade-off: the manual-sync prod path, HPA and PDBs were not tested. |

| Field | Your response |
| --- | --- |
| Decision name | 2 × t4g.large nodes instead of 5 × t4g.small |
| Decision status | Accepted (supersedes the plan of 5 × t4g.small) |
| Context | My pre-flight check showed my account's EC2 On-Demand vCPU quota in eu-central-1 is **5**. Five t4g.small nodes need 10 vCPU, so only 2 would start and pods would stay Pending. |
| Decision | Use 2 × t4g.large (2 vCPU, 8 GiB, 35 pods each) with min = max = 2. I requested a quota increase but did not wait for it. |
| Consequences | 16 GiB of memory and 70 pod slots for about 23 pods. About $0.15/hr for nodes, and I lose the t4g.small free trial. A node-group update would need a third node (6 vCPU), so node settings must not change while the cluster runs. |

| Field | Your response |
| --- | --- |
| Decision name | Kubernetes 1.37 and AL2023 instead of 1.29 and AL2 |
| Decision status | Accepted |
| Context | The spec pins Kubernetes 1.29, which is now in **extended support** (about $0.60/hr instead of $0.10/hr). The AL2 node image is not published for new Kubernetes versions. |
| Decision | Use 1.37 (newest in standard support, checked with the AWS CLI), `upgrade_policy = STANDARD`, and `AL2023_ARM_64_STANDARD` nodes. |
| Consequences | A control plane six times cheaper that can never slide into paid extended support. The spec and CLAUDE.md were updated to match. |

| Field | Your response |
| --- | --- |
| Decision name | Launch template that attaches both security groups to the nodes |
| Decision status | Accepted |
| Context | I asked Claude Code which security group the nodes really get. A managed node group without a launch template only gets the EKS-created SG, so the RDS rule (3306 from the node SG) and the ALB rule (8080 to the node SG) would match nothing. |
| Decision | Add a launch template listing both the EKS primary SG and the custom node SG, with encrypted gp3 disks and IMDSv2 (hop limit 1). |
| Consequences | Pods can reach RDS and the ALB can reach pods. Pods cannot borrow the node IAM role; they use IRSA. |

| Field | Your response |
| --- | --- |
| Decision name | ALB hostname over HTTP (no Route 53 or ACM) |
| Decision status | Accepted |
| Context | HTTPS needs a domain, a hosted zone and a certificate. |
| Decision | Serve the app on the ALB DNS name over HTTP 80 only. |
| Consequences | No domain cost or DNS setup. Trade-off: traffic is not encrypted, which is not acceptable for production (see A9 Q6). |

| Field | Your response |
| --- | --- |
| Decision name | Reduced observability stack without persistent volumes |
| Decision status | Accepted |
| Context | Loki, FluentBit and Alertmanager are not needed for any required check and use node capacity. Persistent volumes can be left behind after destroy. |
| Decision | Run Prometheus (1-day retention), Grafana and Zipkin only, with no EBS volumes, and skip the EBS CSI driver. |
| Consequences | Fewer pods and nothing left behind at cleanup. Metrics are lost if Prometheus restarts, and there is no central log search or alert routing. |

| Field | Your response |
| --- | --- |
| Decision name | CI in the application fork; image tags committed by me |
| Decision status | Accepted |
| Context | The spec's `update-image-tags` workflow needs a cross-repo token and `repository_dispatch`. |
| Decision | Keep the build-push workflow in the app fork and commit the image tag (`32c63ef`) to `helm-values/` myself. ArgoCD still deploys only from Git. |
| Consequences | One less token to manage. Trade-off: new images are not deployed automatically. |

| Field | Your response |
| --- | --- |
| Decision name | Trivy gate blocks OS CVEs; library CVEs are reported |
| Decision status | Accepted |
| Context | The first gate blocked all 8 images on fixable CRITICAL CVEs in application libraries (Spring Boot 4.0.1, spring-webflux 7.0.2, netty 4.2.9, bouncycastle 1.81). Fixing them means changing the app's dependencies, which I am not allowed to do. The Ubuntu base image had 0 OS vulnerabilities. |
| Decision | Block on fixable CRITICAL **OS** CVEs (the platform's responsibility) and report CRITICAL/HIGH OS + library CVEs as a build artifact without blocking. ECR scan-on-push also records them. |
| Consequences | The pipeline can ship. Known library CVEs reach ECR, so in production the app team must upgrade (e.g. Spring Boot 4.0.6) before release. |

| Field | Your response |
| --- | --- |
| Decision name | Skipped Karpenter and the OpenAI secret |
| Decision status | Accepted |
| Context | Two fixed nodes are enough for dev, and I don't have an OpenAI key to store. |
| Decision | No Karpenter. genai-service runs with its built-in `demo` key. |
| Consequences | Less IAM setup. The genai pod is healthy, but the chat assistant cannot give real answers. |

---

#### Screenshot A2-1 — Platform Repository Structure

![Repository structure](screenshots/01-A2-1-repo-structure.png)

| Folder | Contents |
| --- | --- |
| `terraform/` | **Terraform infrastructure code:** `environments/dev` (root module, S3 + DynamoDB backend) and `modules/` (vpc, eks, ecr, rds, irsa-role, github-oidc). |
| `helm/petclinic-service/` and `helm-values/` | **Helm chart and values:** one generic chart shared by all 8 services, per-service values files and `dev.yaml`. |
| `k8s/argocd/` and `k8s/base/` | **ArgoCD and Kubernetes configuration:** ArgoCD root app and 8 Applications with sync waves, namespaces, External Secrets, observability manifests and add-on values. CI is in the application fork: `.github/workflows/build-push.yml`. |
| `.claude/` and `CLAUDE.md` | **Claude Code configuration:** agents (security-auditor, terraform-reviewer…), hooks, rules, skills and settings. |
| `docs/` (and `scripts/`) | **Project documentation:** technical spec, build log and architecture diagram. `scripts/` holds the install, teardown, port-forward, hook-test and state bootstrap scripts. |

---

## Task A3 — Individual Agentic AI Evidence — Required

### Goal

Demonstrate how you used Claude Code during your individual project and verified its work.

### Task You Worked On

**What was the task, and how did Claude Code help?**

My task was a **security review of the whole platform, then fixing the highest-risk finding**. I asked Claude Code to run the project's read-only `security-auditor` subagent over `terraform/`, `helm/`, `helm-values/`, `k8s/` and `.claude/hooks/`. It reported 0 Critical, 3 High, 7 Medium and 10 Low findings, with an Overall Score of **6.5/10**.

I chose **H-1: the safety hooks didn't really protect dev**. They only guarded `petclinic-prod`, commands like `terraform -chdir=… destroy` and `kubectl -n x delete` slipped past the patterns, the "warn" hook never stopped anything, and every hook failed open if `jq` was missing. I picked this one because the hooks are what keep infrastructure-changing decisions under human control, and because I could prove the fix with tests.

Claude Code wrote a shared command parser, made every hook fail closed, guarded both namespaces in any flag order, made `terraform apply` ask me first, added `permissions.deny` rules as a second layer, and wrote `scripts/test-hooks.sh` with 53 test cases.

### Evidence

#### Screenshot A3-1 — Working with Claude Code

![Audit request and subagent](screenshots/02-A3-1a-audit-request-subagent.png)

![Audit score and H-1](screenshots/02-A3-1b-audit-score-and-h1.png)

![High findings](screenshots/02-A3-1c-audit-high-findings.png)

---

#### Screenshot A3-2 — Verification Result

![Hook tests before and after](screenshots/03-A3-2a-hook-tests-before-after.png)

![Re-audit score](screenshots/03-A3-2b-reaudit-score.png)

![Remaining bypasses](screenshots/03-A3-2c-remaining-bypasses.png)

**What did you check before accepting Claude Code's work? Mention any recommendation you corrected or rejected, if applicable.**

- Before passing on the audit, Claude spot-checked the subagent and **corrected three of its claims** (one finding was partly wrong, one had wrong line numbers, and a 12-digit ID it flagged was the template's example account, not mine). I only acted on findings that held up.
- I read the full diff of the hook changes and **committed them myself** from my own terminal.
- When the re-audit found more bypasses, Claude offered another round of fixes. I **declined**, because the auditor itself pointed out that hooks only filter what Claude types and the real protection is IAM and Kubernetes RBAC. I moved the leftovers to my production list (A9 Q6).
- Elsewhere in the project I also corrected Claude: it pinned the Trivy GitHub Action to the wrong commit (the tag object's ID instead of the commit), so I checked the official release page and gave it the right SHA. I kept auto mode off, so every command needed my approval.

**How did you confirm that the result worked?**

- `scripts/test-hooks.sh` ran 53 cases: the old hooks **failed 35**, the new hooks **passed 53/53**.
- During the re-audit, the new apply hook **paused Claude and asked me** before a command containing `terraform apply`, which proved the "ask" behaviour live.
- A fresh `security-auditor` run confirmed H-1 as **partly resolved** and raised the score from **6.5 to 7.0/10** (commit `f5d4acd`).

### Claude Code Features Used

- **`CLAUDE.md` and `.claude/rules/`:** gave Claude the project conventions. Before the audit I had Claude update them to match what I actually built (384Mi memory, Helm layout, External Secrets v1), so the audit reviewed against accurate rules instead of reporting false findings.
- **Subagents:** the read-only `security-auditor` did the audit and re-audit without being able to change any files.
- **Hooks:** the object of the fix. They now block destroy and delete commands, ask before `terraform apply`, and fail closed. Earlier I had found and fixed another hook bug: they used relative paths, so they silently stopped working when Claude's shell moved into a subfolder.
- **Settings (`permissions.deny`):** a second layer that denies destroy commands even if a hook pattern misses.
- **MCP connections:** aws-knowledge and aws-pricing were connected for AWS documentation and cost checks. The Terraform MCP server failed to start, so Claude used the Terraform CLI directly.

**Use evidence from your individual project for this section.**

---

## Task A4 — Cloud Provisioning and Deployment

### Goal

Create the required cloud infrastructure and deploy Spring Petclinic to Kubernetes using your platform.

### Step 1 — Prepare the Environment

#### Prerequisites and Configuration

- **Tools (WSL Ubuntu):** AWS CLI v2, Terraform 1.14 (>= 1.6 required), kubectl 1.37, Helm 3.22, Claude Code, git, jq, uv/uvx (for the AWS MCP servers).
- **AWS:** an IAM user for Terraform, a $30 monthly budget alert, and enough EC2 vCPU quota (mine was 5).
- **Terraform:** `terraform/environments/dev/backend.tf` (S3 key `petclinic/dev/terraform.tfstate` and a DynamoDB lock table); the bucket name is passed from `backend.hcl`, which is gitignored so my account ID stays out of Git. Variables: `aws_region`, `environment`, `project`, `eks_node_desired_size`. Dev values (CIDRs, Kubernetes version, add-on versions) are locals in `main.tf`.
- **Helm:** `helm-values/dev.yaml` holds the ECR registry and image tag (`32c63ef`); `helm-values/<service>.yaml` holds ports, Spring profiles, probes and `waitFor`.
- **GitHub Actions secrets (application fork):** `AWS_ROLE_ARN`, `AWS_REGION`, `AWS_ACCOUNT_ID`.
- **Install script settings:** `HELM_TIMEOUT` and `HELM_ATTEMPTS` (I used 25m and 5 on my slow connection).

#### Commands Used

```text
# Get the platform repo and the application fork
git clone https://github.com/chrispok18/petclinic-platform.git
git clone https://github.com/chrispok18/spring-petclinic-microservices.git

# Container images are built and pushed by GitHub Actions (8 ARM64 images, tag = commit SHA):
https://github.com/chrispok18/spring-petclinic-microservices/blob/main/.github/workflows/build-push.yml
```

### Step 2 — Provision your selected cloud platform Resources

### Infrastructure Provisioning

I created the Terraform remote state first with `scripts/bootstrap-state.sh` (an S3 bucket with versioning, encryption and public access blocked, plus a DynamoDB lock table). Then I built in two rounds: the VPC, security groups, ECR and GitHub OIDC role first (45 resources), and EKS, the node group, RDS and the IRSA roles on build day (26 resources). Claude Code wrote the modules and ran `fmt`, `validate` and `plan`. **I reviewed every plan and ran `apply` myself** in my own terminal.

```text
./scripts/bootstrap-state.sh --region eu-central-1
cd terraform/environments/dev
terraform init -backend-config=backend.hcl
terraform plan -out plan.out     # reviewed: 26 to add, 0 to change, 0 to destroy
terraform apply plan.out
aws eks update-kubeconfig --region eu-central-1 --name petclinic-dev
kubectl get nodes                # 2 Ready, arm64, v1.37
```

#### Screenshot A4-1 — Successful Infrastructure Provisioning

Reviewed plan summary:

![Reviewed plan (1)](screenshots/04-A4-1a-terraform-plan.png)

![Reviewed plan (2)](screenshots/04-A4-1a-terraform-planb.png)

![Reviewed plan (3)](screenshots/04-A4-1a-terraform-planc.png)

Completed apply:

![Terraform apply](screenshots/04-A4-1b-terraform-apply.png)

---

#### Screenshot A4-2 — Cloud Resources

All in **Europe (Frankfurt) eu-central-1**:

![EKS cluster](screenshots/05-A4-2a-eks-cluster.png)

![EKS nodes](screenshots/05-A4-2b-eks-nodes.png)

![RDS MySQL](screenshots/05-A4-2c-rds.png)

![ECR repositories](screenshots/05-A4-2d-ecr.png)

![VPC](screenshots/05-A4-2e-vpc.png)

![Application Load Balancer](screenshots/05-A4-2e-vpc-alb.png)

### Step 3 — Deploy the Application

### Deployment Method

`scripts/install-addons.sh` installs the platform add-ons in order with pinned versions and waits for each one: namespaces → AWS Load Balancer Controller → External Secrets Operator (with the ClusterSecretStore and the RDS ExternalSecret) → Zipkin → kube-prometheus-stack → ArgoCD. It then applies one ArgoCD **root app** that creates the 8 Applications. ArgoCD renders the shared Helm chart with each service's values and deploys them in **sync waves**: config-server (wave 0) → discovery-server (1) → api-gateway, customers, vets, genai, admin (2) → visits-service (3, because its table has a foreign key to `pets`).

```text
HELM_TIMEOUT=25m HELM_ATTEMPTS=5 ./scripts/install-addons.sh
```

The first run failed at Prometheus because my home connection to the EKS API in Frankfurt kept timing out on large downloads. Claude Code made the script robust (no OpenAPI download, longer timeouts, retries, CRDs applied separately, the chart pulled via OCI), and the second run finished with all 8 apps Synced and Healthy.

#### Screenshots A4-3 — Build and Application Deployment

GitHub Actions build-and-push (run #3, all 8 images):

![GitHub Actions build](screenshots/06-A4-3a-github-actions-build.png)

ArgoCD applications Synced and Healthy:

![ArgoCD Synced and Healthy](screenshots/07-A4-3b-argocd-synced-healthy.png)

![ArgoCD list of all 9 apps](screenshots/07-A4-3b-argocd-list-all-9.png)

---

#### Screenshot A4-4 — Kubernetes Pod Status

```bash
kubectl get pods -n petclinic-dev
```

![Pods running](screenshots/08-A4-4-pods-running.png)

All 8 pods are `Running` with `1/1` ready and 0 restarts. The genai-service pod is healthy, but it runs with the default `demo` OpenAI key (no real key was stored), so the chat assistant cannot give real answers.

### Startup Dependencies

1. How the application services receive their configuration.
Every service imports its settings from the **Spring Cloud Config Server**, which reads the `spring-petclinic-microservices-config` Git repo. The Helm chart sets `CONFIG_SERVER_URL=http://config-server:8888` and the Spring profiles (`docker`, plus `mysql` for the database services and `production` for vets-service). Database settings come from a Kubernetes Secret that External Secrets builds from AWS Secrets Manager (`SPRING_DATASOURCE_URL/USERNAME/PASSWORD`), so the RDS endpoint and password are never in Git.

2. How services discover and connect to one another.
Services register with **Eureka** (discovery-server, port 8761). The API gateway routes requests with `lb://<service-name>`, asking Eureka where each service is. Kubernetes Service names give stable DNS for config-server and discovery-server, and a `tracing-server` alias Service sends traces to Zipkin in the `tracing` namespace.

3. How your deployment checks that services are ready to receive traffic.
Each pod has **startup, readiness and liveness probes** on `/actuator/health/{readiness,liveness}` (config-server has no actuator, so it uses `/application/default`). Init containers (`waitFor`) hold a service back until config-server and discovery-server answer, and visits-service also waits for customers-service. ArgoCD sync waves deploy in the same order, and the ALB only sends traffic to targets that pass its `/actuator/health` check.

---

## Task A5 — Application Verification in the Cloud

### Goal

Verify that Spring Petclinic works correctly through your individual cloud deployment.

### Application URL

**Application URL:** http://petclinic-dev-alb-811440813.eu-central-1.elb.amazonaws.com

Complete the following checks using this deployment.

### Evidence

#### Screenshot A5-1 — Application Homepage

![Homepage](screenshots/09-A5-1-homepage.png)

---

#### Screenshot A5-2 — Owners List

![Owners list](screenshots/10-A5-2-owners-list.png)

---

#### Screenshot A5-3 — Pet Details and Visit History

![Pets and visit history](screenshots/11-A5-3-pet-visit-history.png)

---

#### Screenshot A5-4 — Add a Visit

![New visit added](screenshots/12-A5-4-new-visit-added.png)

---

#### Screenshot A5-5 — Veterinarians List

![Veterinarians](screenshots/13-A5-5-veterinarians.png)

### Functional Test Summary

All five checks passed. The homepage loaded through the ALB, the owners search returned the full list, Jean Coleman's page showed her two cats (Max and Samantha) with their visit history, and the visit I added for George Franklin's cat Leo ("DMI FINAL VISIT", 21 Nov 2026) was saved in RDS and appeared straight away. The veterinarians page listed all six vets with their specialties.

---

## Task A6 — Observability Verification

### Goal

Verify service registration, application health, metrics, dashboards, and request traces for your individual cloud deployment.

### Evidence

#### Screenshot A6-1 — Eureka Service Registration

![Eureka](screenshots/14-A6-1-eureka.png)

**List the registered services. If an expected service is missing, explain why.**

ADMIN-SERVER, API-GATEWAY, CUSTOMERS-SERVICE, GENAI-SERVICE, VETS-SERVICE and VISITS-SERVICE, all **UP**. config-server and discovery-server are not listed, and that is by design: the config server does not register with Eureka, and discovery-server *is* the Eureka server.

---

#### Screenshot A6-2 — Application Health

![Spring Boot Admin](screenshots/15-A6-2-spring-boot-admin.png)

**Are the services healthy? Explain any service reporting a problem.**

Yes. Spring Boot Admin shows "all up": 6 applications and 6 instances, each UP on version 4.0.1. It finds services through Eureka, so it shows the same six that registered there. No service reported a problem.

---

#### Screenshot A6-3 — Prometheus Metrics

![Prometheus query](screenshots/16-A6-3-prometheus-query.png)

**What does this metric measure, and what does your result show?**

`http_server_requests_seconds_count` counts the HTTP requests each service has handled, labelled by URI, method and status. I ran `sum by (job) (http_server_requests_seconds_count)` to get one line per service. All five lines start at about 21:05 (when the apps came up) and keep climbing, and api-gateway is highest (about 700) because every request passes through it. Only 5 of the 8 services appear because config-server, discovery-server and admin-server don't include the Prometheus metrics library, so they don't expose `/actuator/prometheus`.

---

#### Screenshot A6-4 — Grafana Dashboard

![Grafana dashboard](screenshots/17-A6-4-grafana-dashboard.png)

**Choose one panel and briefly explain what it shows about your application.**

**HTTP Request Activity** shows about 1.6 successful requests per second from about 21:05, when the app started taking traffic. Including health checks and scrapes, the load stays steady, with small spikes when I clicked through the app. The **Visit Created** panel shows 8, counting the visits saved through the app. Owners Updated, Owners Created and Pets Created show N/A because I didn't create any, so those counters don't exist yet.

---

#### Screenshot A6-5 — Zipkin Request Trace

![Zipkin trace](screenshots/18-A6-5-zipkin-trace.png)

**Which services appear in the trace, and what does it show about the request's flow?**

The trace for `GET /api/customer/owners` has **3 services and 26 spans** and took 175 ms. **api-gateway** receives the request and routes it to **customers-service** (`GET /owners`), which opens a database connection and runs the SQL against RDS; those JDBC calls appear as the **petclinic** service (22 query and result-set spans). The many small queries in a row show an **N+1 query pattern**: one query for the owners, then one more per owner to load their pets.

Two findings: health checks and Prometheus scrapes create many tiny traces, so I filtered with `minDuration=5ms` to find real requests. I also noticed that the `/api/gateway/owners/{id}` endpoint's internal calls to customers- and visits-service appear as separate traces, so trace context is not passed on that one path.

---

## Task A7 — Troubleshooting and Validation

### Goal

Describe one issue you investigated during your individual project, how you resolved it, and how you verified the result.

### Issue and Resolution

1. **What went wrong?** Describe the problem and any error message you received.

   The first run of my GitHub Actions build failed in all 8 image jobs at the AWS login step: `Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity`. The JARs built fine, but no image could be pushed to ECR.

2. **How did you investigate it?** Explain which logs, Kubernetes events, or command outputs you checked and what you found.

   I asked Claude Code to investigate read-only: show the role's trust policy, the GitHub OIDC provider and the CloudTrail events. **CloudTrail showed 96 `AccessDenied` events**, each with the exact `sub` claim GitHub sent. The audience, provider, repo and branch were all correct, but the `sub` was `repo:chrispok18@<user-id>/spring-petclinic-microservices@<repo-id>:ref:refs/heads/main`, while my trust policy expected `repo:chrispok18/spring-petclinic-microservices:ref:refs/heads/main`.

3. **What caused the problem, and how did you fix it?**

   GitHub now includes fixed numeric IDs for the account and the repository in the OIDC subject. My trust policy used `StringEquals` on the old plain format, so the match failed. I changed the Terraform module so the trust policy accepts both forms, with the IDs passed in as a variable. I used `terraform plan -target=module.github_oidc` so the EKS and RDS code already in the repo would not be created by accident, reviewed the "1 to change" plan and applied it myself (commit `ffc5448`).

4. **How did Claude Code help?** Explain its role and how you reviewed its recommendations. If you solved this issue without Claude Code, state that.

   Claude ran the read-only investigation, found the exact mismatch in CloudTrail, explained it in simple words and proposed the safer ID-based format. I reviewed the plan, chose to limit it with `-target`, and ran the apply myself. Before the first build, Claude had also caught a missing `ecr:BatchGetImage` permission that would have caused a 403 on push.

### Evidence

#### Screenshot A7-1 — Problem or Investigation

![OIDC sub mismatch](screenshots/19-A7-1a-oidc-sub-mismatch-cloudtrail.png)

![CloudTrail evidence](screenshots/19-A7-1b-oidc-sub-mismatch-cloudtrail.png)

---

#### Screenshot A7-2 — Verification After the Fix

![CI runs red to green](screenshots/20-A7-2-ci-runs-red-to-green.png)

**Briefly explain how this result confirms the fix worked.**

Run #1 failed at the OIDC step. In run #2, "Configure AWS credentials (OIDC)" and "Login to ECR" passed, which proves the trust policy now accepts GitHub's token. Run #2 then stopped at the Trivy gate (a separate issue, explained in A2), and run #3 passed end to end: all 8 images were built, scanned and pushed to ECR in 3 m 31 s, and those images ran on EKS on build day.

---

## Task A8 — Cleanup and Cost Control

### Goal

Remove the cloud resources created for your individual project and check for any remaining resources that could incur charges.

### Cleanup

**What commands or automation did you use to remove your resources?**

```text
./scripts/port-forwards.sh stop
./scripts/teardown-addons.sh     # deletes the apps and Ingress, waits until the ALB and
                                 # target groups are gone, uninstalls the add-ons
cd terraform/environments/dev
terraform destroy                # Destroy complete! Resources: 71 destroyed.

# Leftover sweep in eu-central-1
aws eks list-clusters
aws ec2 describe-instances / describe-volumes / describe-addresses / describe-nat-gateways
aws elbv2 describe-load-balancers
aws rds describe-db-instances / describe-db-snapshots / describe-db-instance-automated-backups
aws ecr describe-repositories
aws secretsmanager list-secrets
```

I ran the add-on teardown **before** `terraform destroy` because the ALB is created by the Load Balancer Controller, not by Terraform. If it is left behind, it blocks deletion of the VPC.

### Evidence

#### Screenshot A8-1 — Cleanup Result

![Add-ons teardown](screenshots/21-A8-1a-teardown-addons.png)

![Terraform destroy](screenshots/21-A8-1b-terraform-destroy.png)

---

#### Screenshot A8-2 — Remaining Resources

![RDS snapshot cleared](screenshots/22-A8-2a2-rds-snapshot-cleared.png)

![No EKS clusters](screenshots/22-A8-2b-eks-none.png)

![No load balancers](screenshots/22-A8-2c-ec2-load-balancers-none.png)

![No volumes](screenshots/22-A8-2d-ec2-volumes-none.png)

![No RDS databases](screenshots/22-A8-2e-rds-none.png)

![No ECR repositories](screenshots/22-A8-2f-ecr-none.png)

![Only the default VPC](screenshots/22-A8-2g-vpc-default-only.png)

**Did any project resources remain?**

- **Found and resolved:** right after the destroy, my CLI sweep found an automated RDS snapshot (`rds:petclinic-dev-mysql-2026-11-21-19-42`) from the 7-day backup retention. When I re-checked the next day, both the snapshot list and the automated-backups list were empty: AWS removed it after the database was deleted.
- **Remaining on purpose:** the S3 Terraform state bucket and the DynamoDB lock table created by `bootstrap-state.sh`. They cost less than $0.01 per month. I am keeping them until my submission is reviewed and will delete them by ✍️ 5 December 2026.
- **Not a project resource:** the unnamed AWS default VPC in eu-central-1, which existed before the project.
- EKS clusters, EC2 instances, load balancers, EBS volumes, Elastic IPs, NAT gateways (none were created), RDS instances, ECR repositories and Secrets Manager secrets: **none remain**.

---

## Task A9 — Personal Reflection

### Goal

Reflect on your individual project, technical decisions, and experience using Claude Code.

### Reflection Questions

#### 1. What was the most challenging part of deploying your platform to your selected cloud platform, and how did you handle it?

My internet connection. I'm in Ghana and the cluster was in Frankfurt, and on build day Helm kept timing out on large downloads: the Kubernetes OpenAPI schema, the Prometheus CRDs and even the chart index files. Instead of re-running blindly, I read the errors, saw that only the large downloads were failing, and had Claude Code make the install script robust with longer timeouts, retries, CRDs applied one by one and the chart pulled via OCI. The second run deployed everything. I also learned to run a pre-flight check: my vCPU quota was only 5, so I switched to 2 larger nodes before applying anything. ✍️

#### 2. What belongs in your platform repository, and how is it different from the application repository?

The platform repository holds everything needed to run the app: Terraform for AWS, the Helm chart and values, ArgoCD Applications, External Secrets and observability manifests, operational scripts, Claude Code configuration and documentation. The application repository holds the Java source code for the 8 services. I never changed application code; I only added a CI workflow to my fork. The two meet at one point: the image tag in `helm-values/dev.yaml`. When it changes in Git, ArgoCD deploys the new image.

#### 3. How did Claude Code help you, and which decisions did you make yourself?

Claude Code wrote most of the Terraform, Helm and scripts, and it was very good at catching problems before build day: the missing security group rule for ALB health checks, nodes not getting the node security group, a missing ECR permission, the config-server probes, the Zipkin hostname mismatch, and the OIDC subject change it found in CloudTrail. The decisions were mine: dev only, 2 × t4g.large after the quota check, which audit finding to fix and when to stop, splitting the Trivy gate instead of changing app code, and every `terraform apply` and `destroy`, which I ran myself. I also checked Claude's work and corrected it, for example the wrong Trivy commit SHA.

#### 4. How did you verify that the application worked beyond checking that the Kubernetes pods were running?

I used the app through the ALB: I listed owners, opened pets and visit history, and added a new visit, which proved the gateway, the services and RDS were working together. Then I checked Eureka (6 services registered), Spring Boot Admin (all UP), Prometheus (request counts rising for 5 services), Grafana (request activity and visits created) and a Zipkin trace that followed one request from the gateway to customers-service and into the database.

#### 5. How did you manage secrets, control network access, and provide configuration to the application?

**Secrets:** Terraform generated the RDS password with `random_password` and stored it in Secrets Manager. External Secrets read it through an IRSA role limited to `petclinic/dev/*` and built a Kubernetes Secret, so no password or endpoint is in Git. GitHub Actions uses OIDC instead of stored AWS keys, and the Grafana and ArgoCD passwords went straight to my clipboard without appearing on screen. **Network:** security groups are the perimeter. Only the ALB accepts internet traffic (port 80), RDS accepts 3306 only from the node security group and is not publicly accessible, and nodes use IMDSv2 so pods can't borrow the node's IAM role. **Configuration:** Spring Cloud Config Server for app settings, Helm values for per-service settings, and Spring profiles for docker, mysql and production.

#### 6. What would you improve before using this platform for a real production workload, and why?

- **HTTPS** with Route 53 and ACM, so data is encrypted in transit.
- **Private subnets and NAT**, Kubernetes NetworkPolicies and a non-master database user, so one compromised pod can't reach everything.
- **An ArgoCD AppProject** limited to this repo and namespace, with branch protection on `main`.
- **Block all fixable CRITICAL CVEs**, with the app team upgrading Spring Boot and the other libraries.
- **A prod environment:** manual ArgoCD sync, Multi-AZ RDS with deletion protection and final snapshots, persistent volumes for monitoring, and Loki and Alertmanager for logs and alerts.
- **Least privilege for the AI agent:** hooks only filter what Claude types, so Claude's AWS identity should not be allowed to delete EKS or RDS at all.
- **Tracing and performance:** exclude `/actuator/**` from tracing, lower sampling, fix trace propagation on the gateway aggregation endpoint, and fix the N+1 query.
- **Quota for rolling updates:** enough vCPU for a surge node during node-group upgrades.

✍️

---

## Task A10 — LinkedIn Post — Individual Cloud Deployment

### Goal

Publish a separate LinkedIn post sharing your individual cloud deployment, what you learned, and how you used Claude Code.

### Post Requirements

Write the post in your own words. Suggested length: **150–300 words**.

Include:

- What you personally built and deployed to AWS or Azure using Kubernetes.
- The main tools used and any architecture decision you want to highlight.
- How you used Claude Code and verified its work.
- A challenge you resolved or a technical lesson you learned.
- A screenshot of your working application.
- Your platform architecture diagram.
- Your individual platform repository link and application URL.
- Tags for Pravin Mishra and your co-mentors.

If you removed the cloud resources after verification, mention that the deployment was cleaned up.

Include these hashtags and add **#AWS** or **#Azure** for your selected cloud platform:

**#DMIByPravinMishra #DevOps #AgenticAI**

### Required Credit Note

Add the following at the end of your post. Replace `YOUR-GITHUB-USERNAME` with your GitHub username and tag Pravin Mishra using LinkedIn's tagging feature.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/chrispok18.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-linkedin&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

#### LinkedIn Post URL

Paste your published LinkedIn post URL here:

`https://www.linkedin.com/posts/caryee_christian-aryee-eks-platform-carousel-ugcPost-7532542054069932032-k_qW/`

---

#### Screenshot A10-1 — Published LinkedIn Post

![Published LinkedIn post](screenshots/23-A10-1-linkedin-post.png)

![LinkedIn post P.S. and carousel](screenshots/23-A10-1b-linkedin-post.png)

---

## Task A11 — Blog — Individual Cloud Deployment

### Goal

Publish a technical walkthrough explaining your individual cloud deployment, architecture decisions, and experience using Claude Code.

### Blog Requirements

Write the blog in your own words. Suggested length: **700–1,200 words**.

Include:

- An overview of Spring Petclinic and the purpose of your platform repository.
- Your AWS or Azure architecture diagram and the prerequisites for deployment.
- Any significant architecture changes, why you made them, and their trade-offs.
- Infrastructure provisioning and Kubernetes deployment steps, with relevant commands and configuration examples.
- How you used Claude Code, reviewed its recommendations, and verified the results.
- Screenshots of the working application, functionality checks, and monitoring results.
- A challenge you resolved and what you learned.
- How you cleaned up cloud resources and checked for remaining costs.
- Your individual platform repository link and application URL, if publicly accessible.

### Required Credit Note

Add the following at the end of your blog. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/chrispok18.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-blog&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

**Blog platform:** Medium ✍️

**Blog title:** Building a Kubernetes Platform on AWS for Spring Petclinic ✍️

#### Published Blog URL

Paste your published blog URL here:

`✍️ https://medium.com/@chrispok18/building-a-kubernetes-platform-on-aws-for-spring-petclinic-342f95dc4823`

Ensure that the published blog and its images can be viewed by the submission reviewer.

---

## Submission Instructions

- Complete Tasks A1–A11.

- Submit one completed Markdown document per student through the assignment submission GitHub repository, following the cohort folder and filename instructions.

- Include all requested screenshots, answers, architecture diagrams, repository links, presentation slides, and presentation recording.

- Include **LinkedIn post URL and blog URL** for the ndividual project.

- Add the required credit note. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

- Store screenshots in an accessible evidence folder and use working image links.

- Review all screenshots, logs, and files for credentials and sensitive information before submitting.

## Completion Checklist

### Part A — Individual Project

- [x] My individual platform repository, cloud region, deployment date, cloud services, and application URL are recorded.

- [x] My architecture diagram, repository structure screenshot, and architecture decisions or no-change statement are included.

- [x] Claude Code evidence shows my own workflow, review, and verification.

- [x] Cloud provisioning, application deployment, and Kubernetes pod status screenshots are included.

- [x] Homepage, owners, pet details, visit history, newly added visit, and veterinarians checks are complete.

- [x] Service discovery, application health, metrics, dashboard, and tracing evidence and explanations are included.

- [x] Troubleshooting or validation evidence is included.

- [x] Cleanup evidence and any remaining resources are documented.

- [x] All personal reflection questions are answered.

- [x] My individual-project LinkedIn post is published, with its URL and screenshot included.

- [x] My individual-project blog is published and linked.

### Document Quality

- [x] Application code was not modified; platform changes are in the platform repositories.

- [x] All response placeholders have been replaced.

- [x] Screenshots are readable, labelled, and accessible.

- [x] Repository links, presentation links, published posts, and images are accessible to reviewers.

- [x] Both LinkedIn posts and both blogs include the required credit note.

- [x] My GitHub username is correctly inserted in each graded-progress URL.

- [x] No credentials, secrets, or sensitive information are exposed.

- [x] I have completed the submission requirements and explained significant architecture decisions or changes.

## Student Declaration

I confirm that this submission accurately represents my individual deployment. I have documented my use of Claude Code, reviewed its outputs, and can explain the platform configuration, technical decisions, and verification evidence submitted.

**Full name:** Christian Aryee  

**Date:** ✍️ 28 November 2026

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
