# Advanced CI/CD Pipeline on AWS

Build a complete CI/CD pipeline from scratch: provision AWS infrastructure with **Terraform**, configure it with **Ansible**, and run a **Jenkins multibranch pipeline** that builds, tests, scans, containerizes and deploys a Java 21 bookstore app (**Chapter & Co.**) to **Amazon EKS**.

## Architecture

```text
GitHub  →  Jenkins (multibranch)  →  Maven build + tests  →  SonarCloud quality gate
        →  Docker image  →  Docker Hub  →  Deploy to Amazon EKS  →  App live on NLB
```

Terraform creates a VPC, subnet, security groups and a key pair, plus 3 EC2 instances: an **Ansible controller**, a **Jenkins master** and a **Jenkins agent**. The EKS cluster is a separate Terraform stack (`terraform/eks`).

## Tech Stack

| Layer | Tools |
|---|---|
| Cloud | AWS (EC2, VPC, EKS, IAM, NLB) |
| IaC | Terraform |
| Configuration management | Ansible |
| CI/CD | Jenkins (multibranch pipeline) |
| Code quality | SonarCloud |
| Build | Java 21, Maven |
| Containers | Docker, Docker Hub |
| Orchestration | Kubernetes (Amazon EKS), kubectl |

## Prerequisites

*Everything below assumes these are ready before Step 1.*

- AWS account (console access)
- GitHub account
- Terraform installed
- AWS CLI installed
- Git Bash terminal
- Maven installed
- Basic understanding of AWS services (EC2, VPC, subnet)

---

## Step 1 — Clone the repo

*Why: all work happens inside one project folder on your laptop.*

```sh
cd ~
git clone https://github.com/devopsvibez/advanced-cicd-pipeline-aws.git cicd-project
cd ~/cicd-project
```

## Step 2 — Sanity checks

*Why: confirm the clone, the tools and the AWS identity before touching anything.*

```sh
git remote -v
git status --short --branch
ls
ls terraform ansible
terraform version
aws --version
aws sts get-caller-identity   ## If AWS is not configured, run "aws configure" first
```

## Step 3 — Inspect the Terraform code

*Why: know exactly what infra you're about to create, and which variables/outputs it uses.*

```sh
cd ~/cicd-project/terraform
ls -a
sed -n '1,220p' main.tf                     ## Inspect what infra we're creating
cat provider.tf variables.tf outputs.tf     ## Check the variables & outputs
```

## Step 4 — Set your variables

*Why: the security group allows SSH/Jenkins only from your IP, so Terraform needs to know it.*

Go to "https://www.whatismyip.com/" in browser, copy your IP, then:

```sh
vim terraform.tfvars
```

```hcl
my_ip        = "YOUR_IP/32"
project_name = "project"
```

## Step 5 — Confirm secrets are gitignored

*Why: tfvars, state and the key pair hold sensitive values — they must never reach GitHub, even by accident.*

```sh
git check-ignore terraform.tfvars terraform.tfstate project-key.pem
```

All three should print back as ignored.

## Step 6 — Plan the infrastructure

*Why: `plan` is a dry run — you see exactly what will be added before anything is created.*

```sh
terraform init
terraform validate
terraform plan
```

Expected output:

```text
Plan: 12 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + ansible_controller_public_ip = (known after apply)
  + jenkins_agent_public_ip      = (known after apply)
  + jenkins_master_public_ip     = (known after apply)
  + jenkins_url                  = (known after apply)
  + ssh_commands                 = {
      + ansible_controller = (known after apply)
      + jenkins_agent      = (known after apply)
      + jenkins_master     = (known after apply)
    }
```

## Step 7 — Apply

*Why: this creates the actual infra — VPC, subnet, security groups, key pair and the 3 EC2 instances.*

```sh
terraform apply
```

Expected output:

```text
Apply complete! Resources: 12 added, 0 changed, 0 destroyed.

Outputs:
ansible_controller_public_ip = "******"
jenkins_agent_public_ip      = "******"
jenkins_master_public_ip     = "******"
jenkins_url                  = "http://******:8080"
ssh_commands = {
  "ansible_controller" = "ssh -i project-key.pem ec2-user@******"
  "jenkins_agent"      = "ssh -i project-key.pem ec2-user@******"
  "jenkins_master"     = "ssh -i project-key.pem ec2-user@******"
}
```

![The 3 instances running in the AWS console](images/01-ec2-instances.jpg)

*Security group inbound rules (your own IP shows in the Source column):*

![Security group inbound rules](images/02-security-group-rules.jpg)

## Step 8 — Install Ansible on the controller

*Why: the controller is the machine that will configure the other two, so Ansible lives there, not on your laptop.*

```sh
ssh -i project-key.pem ec2-user@<CONTROLLER_PUBLIC_IP>
whoami
sudo dnf install -y ansible-core
ansible --version
```

## Step 9 — Create the controller's SSH key

*Why: the controller needs its own key to reach the Jenkins master and agent over the private network — the laptop's `project-key.pem` stays with you.*

```sh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C ansible-controller
ssh-add ~/.ssh/id_ed25519
```

## Step 10 — Authorize the controller on master and agent

*Why: copy the controller's public key onto both servers so it can SSH in; also capture their private IPs for the inventory.*

Open a **new Git Bash terminal**:

```sh
cd ~/cicd-project/terraform
export CIP=$(terraform output -raw ansible_controller_public_ip)
export MIP=$(terraform output -raw jenkins_master_public_ip)
export AIP=$(terraform output -raw jenkins_agent_public_ip)

scp -i project-key.pem ec2-user@$CIP:.ssh/id_ed25519.pub controller.pub
ssh-keygen -lf controller.pub

## Prints the master private IP — double-check it against the actual master IP
cat controller.pub | ssh -i project-key.pem ec2-user@$MIP 'umask 077; mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys && hostname -I'

## Prints the agent private IP — double-check it against the actual agent IP
cat controller.pub | ssh -i project-key.pem ec2-user@$AIP 'umask 077; mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys && hostname -I'
```

## Step 11 — Verify controller → master/agent SSH

*Why: Ansible will use these exact connections; test them by hand first.*

On the **Ansible controller** terminal:

```sh
ssh -i ~/.ssh/id_ed25519 ec2-user@<MASTER_PRIVATE_IP> hostname
ssh -i ~/.ssh/id_ed25519 ec2-user@<AGENT_PRIVATE_IP> hostname
```

## Step 12 — Create the inventory

*Why: this file tells Ansible which servers exist, how to reach them (private IPs) and which key/user to use.*

On the controller:

```sh
mkdir -p ~/project && cd ~/project
vim inventory.ini
```

```ini
[jenkins_master]
master ansible_host=<MASTER_PRIVATE_IP>

[jenkins_agents]
agent ansible_host=<AGENT_PRIVATE_IP>

[all:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=/home/ec2-user/.ssh/id_ed25519
ansible_python_interpreter=/usr/bin/python3
```

## Step 13 — Ping all servers

*Why: one command proves Ansible can reach and run modules on both servers before we configure anything.*

```sh
ansible -i inventory.ini all -m ansible.builtin.ping
```

Expected output:

```text
agent | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
master | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## Step 14 — Review and copy the playbooks

*Why: read what the playbook will do before running it — `site.yml` does 3 things: Java 21 + Git on both servers, Maven on the agent, and Jenkins repo + install + start on the master.*

In the Git Bash terminal:

```sh
cd ~/cicd-project/ansible
ls        ## agent-tools.yml  inventory.ini  site.yml
cat site.yml

cd ~/cicd-project/terraform
scp -i project-key.pem ../ansible/site.yml ../ansible/agent-tools.yml ec2-user@$CIP:project/   ## Copy playbooks from laptop to controller
```

## Step 15 — Run the main playbook

*Why: this installs and starts everything the pipeline needs on both servers in one go.*

On the controller:

```sh
cd ~/project
ansible-playbook -i inventory.ini site.yml
```

Expected output:

```text
PLAY RECAP *********************************************************************
agent  : ok=5    changed=2    unreachable=0    failed=0    skipped=6    rescued=0    ignored=0
master : ok=9    changed=5    unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
```

## Step 16 — Verify Jenkins is running

*Why: confirm the service actually came up on the master before opening the UI.*

```sh
ansible -i inventory.ini jenkins_master -b -m command -a 'systemctl is-active jenkins'
## Output: active
```

## Step 17 — Unlock Jenkins

*Why: first login needs the auto-generated admin password from the master.*

Copy the Jenkins master public IP and open `http://<MASTER_PUBLIC_IP>:8080` in the browser. For the password, in the Git Bash terminal:

```sh
cd ~/cicd-project/terraform
ssh -i project-key.pem ec2-user@$MIP 'sudo cat /var/lib/jenkins/secrets/initialAdminPassword'
```

Paste it, then set up your own username and password.

## Step 18 — Install agent tools (Docker + curl)

*Why: the agent builds and pushes Docker images, so it needs Docker; the playbooks need curl.*

On the controller:

```sh
ansible-playbook -i inventory.ini agent-tools.yml
```

Expected output:

```text
PLAY RECAP *********************************************************************
agent  : ok=5    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Verify:

```sh
ansible -i inventory.ini jenkins_agents -m command -a 'docker --version'
```

## Step 19 — Create the Jenkins node

*Why: registering the agent as a node lets Jenkins run builds on it instead of on the master.*

**Browser (Jenkins):** Manage Jenkins → Nodes → New Node:

| Field | Value |
|---|---|
| Name | `project-agent` |
| Type | Permanent Agent |
| Remote root | `/home/ec2-user/jenkins-agent` |
| Executors | 1 |
| Label | `docker-agent` |
| Usage | Only build jobs with matching labels |
| Launch method | Launch agent by connecting it to controller |
| Disk Space Monitoring Thresholds | tick — Free Temp Space Threshold `256MiB`, Warning `384MiB` |

Save.

## Step 20 — Connect the agent

*Why: the node stays offline until the agent process connects to the controller over WebSocket. The node secret is pasted at a hidden prompt — never typed into a command line, chat or Git.*

SSH to the agent (from the Terraform folder):

```sh
ssh -i project-key.pem ec2-user@$AIP
```

Then:

```sh
mkdir -p ~/jenkins-agent
cd ~/jenkins-agent
curl -fLo agent.jar http://<MASTER_PRIVATE_IP>:8080/jnlpJars/agent.jar

(
  set +x
  umask 077
  args=$(mktemp "$HOME/jenkins-agent/.launch.XXXXXX") || exit 1
  trap 'rm -f "$args"' EXIT
  read -rsp 'Paste node secret here only: ' secret
  printf '\n'
  printf '%s\n' '-jar' "$HOME/jenkins-agent/agent.jar" '-url' 'http://<MASTER_PRIVATE_IP>:8080/' '-secret' "$secret" '-name' '"Project Agent"' '-webSocket' '-workDir' "$HOME/jenkins-agent" > "$args"
  unset secret
  java @"$args"
)
## It asks for the node secret — paste it from the node page in the Jenkins UI
```

> To SSH to the agent again later:
> ```sh
> cd ~/cicd-project/terraform
> export AIP=$(terraform output -raw jenkins_agent_public_ip)
> ssh -i project-key.pem ec2-user@"$AIP"
> ```

## Step 21 — Install Jenkins plugins

*Why: the pipeline needs these integrations to exist before the job is created.*

Install: **Multibranch Pipeline**, **GitHub Branch Source**, **Scan Multibranch Pipeline Webhook**, **SonarQube Scanner**, **Docker Pipeline**.

## Step 22 — Create the multibranch job (don't save yet)

*Why: this job watches the GitHub repo and creates a pipeline per branch/PR.*

**Browser (Jenkins):**

1. Dashboard → New Item → name: `project-multibranch` → **Multibranch Pipeline** → OK
2. Branch Sources → Add source → **GitHub** → owner `devopsvibez`, repo `advanced-cicd-pipeline-aws` (use your existing GitHub credential if it shows)

## Step 23 — Set discovery behaviours

*Why: control exactly which code is allowed to build — fork PRs are strangers' code and must never run, and indexing must not auto-start builds.*

1. "Discover branches" → Strategy: **All branches**
2. "Discover pull requests from forks" → click the red **X** to remove it
3. Behaviours → Add → **Filter by name (with wildcards)** → Include: `maven-pipeline PR-*`
4. Property strategy → Add property → **Suppress automatic SCM triggering**
5. Save

## Step 24 — SonarCloud token

*Why: Jenkins needs a token to upload analysis results to SonarCloud.*

1. sonarcloud.io → sign in with GitHub (`devopsvibez`) → avatar → My Account → Security → generate a token named `jenkins-lab`, shortest expiry. Copy it.
2. Jenkins → Manage Jenkins → Credentials → System → Global credentials → Add Credentials → Kind: **Secret text** → Secret: paste token → ID: `sonarcloud-token` → Create

## Step 25 — Register the SonarQube server

*Why: the Jenkinsfile references the server by name (`SonarCloud`), so Jenkins must know the URL and which token to use.*

Manage Jenkins → System → SonarQube servers → Add SonarQube:

- Name: `SonarCloud`
- Server URL: `https://sonarcloud.io`
- Server authentication token: `sonarcloud-token`

Save.

After a successful run, the project on SonarCloud shows the quality gate result:

![SonarCloud quality gate passed](images/05-sonarcloud-quality-gate-passed.png)

## Step 26 — Docker Hub credentials

*Why: the publish stage pushes the image to Docker Hub, and Docker Hub requires a token — never your password.*

1. hub.docker.com (`devopsvibezlab` account) → Account settings → Personal access tokens → generate, **Read & Write** (not Delete), short expiry
2. Jenkins → Add Credentials → Kind: **Username with password** → Username `devopsvibezlab` → Password: the token → ID: `dockerhub` → Create

After the publish stage runs, the image appears on Docker Hub:

![Docker Hub image](images/06-dockerhub-image.png)

## Step 27 — First scan and PR build

*Why: the scan discovers PR-1 without building it (auto-trigger is suppressed); you then build it once, by hand.*

1. Open `project-multibranch` → **Scan Multibranch Pipeline Now** — finds PR-1. If a build starts on its own, something is wrong.
2. When PR-1 appears, open PR-1 → **Build Now** once. It runs Maven tests, the SonarCloud scan and the Docker build, and **skips publish/deploy** (PRs never deploy).

> **Gotcha we hit:** PR-1 got stuck at the SonarQube stage because the agent was a `t3.micro`. Changing the agent instance type to `t3.small` and re-running fixed it.

## Step 28 — Provision the EKS cluster

*Why: the deploy stage needs a Kubernetes cluster — this is a separate Terraform stack. (You can also do this at the very beginning, with Step 6–7.)*

```sh
cd ~/cicd-project && git pull --ff-only origin maven-pipeline
terraform -chdir=terraform/eks init && terraform -chdir=terraform/eks validate
terraform -chdir=terraform/eks plan -out=eks.plan
terraform -chdir=terraform/eks apply eks.plan
```

## Step 29 — Connect kubectl and create the namespace

*Why: Jenkins gets deploy rights only inside the `pipeline-lab` namespace, which the laptop admin creates first.*

```sh
aws eks update-kubeconfig --region us-east-1 --name project-eks && kubectl get nodes -o wide
kubectl create namespace pipeline-lab --dry-run=client -o yaml | kubectl apply -f - && kubectl -n kube-system get pods
```

## Step 30 — Point the job at the branch

*Why: after the PR gate passed, the trusted pre-merge branch builds with publish/deploy enabled.*

**Browser (Jenkins):**

1. `project-multibranch` → Configure
2. Branch Sources → Behaviours → remove **"Discover pull requests from origin"** (click the X)
3. Filter by name → set Include to: `maven-pipeline`
4. Save → **Scan Multibranch Pipeline Now**

## Step 31 — Attach the IAM role

*Why: the agent's `kubectl` deploys authenticate through an EC2 instance profile — attach it only now, with a reviewed plan.*

```sh
terraform -chdir=terraform fmt && terraform -chdir=terraform validate
terraform -chdir=terraform plan -out=attach-role.plan
terraform -chdir=terraform apply attach-role.plan
```

## Step 32 — Full pipeline run

*Why: this is the real end-to-end run — build, test, scan, publish to Docker Hub and deploy to EKS.*

**Browser (Jenkins):** `project-multibranch` → Branches → `maven-pipeline` → **Build with Parameters** (or Build Now), keep **PUBLISH** and **DEPLOY** ticked, build once.

![Build with Parameters](images/03-jenkins-build-with-parameters.jpg)

A green run, every stage passed:

![Pipeline run with all stages green](images/04-pipeline-all-green.jpg)

Once the build succeeds, open the app in the browser at the load balancer URL:

```text
http://<NLB-DNS>.elb.us-east-1.amazonaws.com/
```

The app, live:

![Chapter & Co. home page](images/07-app-home.jpg)

![Telugu books](images/08-app-telugu-books.jpg)

![English books](images/09-app-english-books.jpg)

## Step 33 — Merge the PR

*Why: the exact commit that passed the full pipeline now goes into main.*

1. Open PR-1 in GitHub
2. Click **Merge pull request**
3. Click **Confirm merge**

## Step 34 — Switch the job to main

*Why: from now on, only main builds — PR discovery stays off.*

**Browser (Jenkins):** `project-multibranch` → Configure → Branch Sources → Behaviours → replace `maven-pipeline` with `main` only. Keep PR discovery off. Save, then run again.

## Step 35 — Cleanup

*Why: AWS resources cost money while idle. Destroy EKS first — it depends on the lab's VPC.*

```sh
terraform -chdir=terraform/eks plan -destroy -out=destroy-eks.plan
terraform -chdir=terraform/eks apply destroy-eks.plan
terraform -chdir=terraform plan -destroy -out=destroy-lab.plan
terraform -chdir=terraform apply destroy-lab.plan
```

Verify in the AWS console that every resource is gone — a returned command doesn't prove billing stopped.

---

## Security notes

- `terraform.tfvars`, `terraform.tfstate` and `project-key.pem` are gitignored — never commit them
- Jenkins port 8080 is restricted to your own IP (`my_ip` in tfvars)
- Node secrets and tokens are pasted at hidden prompts, never typed into the command line, chat or Git
- Fork PR discovery is disabled so strangers' code never runs on your agent

