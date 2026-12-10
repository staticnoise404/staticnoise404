<!-- ===== HEADER ===== -->
<p align="center">
  <img src="assets/header.svg" alt="Rishi Raj Yadav, Azure Cloud and DevOps Engineer" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=0078D4&center=true&vCenter=true&width=650&lines=%24+terraform+apply+%F0%9F%9A%80;Azure+infrastructure+as+code;Secure+by+design+%F0%9F%94%90;Validate+before+you+deploy+%E2%9C%85;If+it's+done+twice%2C+I+automate+it+%E2%9A%99%EF%B8%8F" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rishi-yadav-639802343"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:rajyadavbit@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://github.com/staticnoise404"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=staticnoise404&style=for-the-badge&color=7B42BC&label=PROFILE+VIEWS"/>
</p>

---

### `$ whoami`

```yaml
name:        Rishi Raj Yadav
role:        Azure Cloud & DevOps Engineer
cloud:       Microsoft Azure
iac:         Terraform
ci_cd:       Azure DevOps YAML pipelines
focus:       [secure networking, private connectivity, governance, automation]
currently:   building Sentinel Grid, secure Azure infrastructure automation
open_to:     Azure Cloud / DevOps Engineer roles
motto:       "If it's not in code, it doesn't exist."
```

### 🚀 About me

- ☁️ I build and manage **Microsoft Azure** cloud infrastructure
- 🏗️ I write infrastructure as code in **Terraform**: modular, repeatable and version-controlled
- ⚙️ I build CI/CD with **Azure DevOps YAML pipelines** that validate every change before it's deployed
- 🔐 I design for security: private connectivity, network segmentation, identity and governance
- 🖥️ I work across Linux and Windows servers, Azure networking and infrastructure automation

---

### ⚙️ How I ship infrastructure

Every change is code-reviewed, tested, scanned and approved before it touches Azure. The pipeline does the work; I just open a pull request.

➡️ **See the real workflows:** [`terraform.yml`](https://github.com/staticnoise404/sentinel-grid/blob/main/.github/workflows/terraform.yml) · [`drift.yml`](https://github.com/staticnoise404/sentinel-grid/blob/main/.github/workflows/drift.yml)

<p align="center">
  <img src="assets/pipeline.svg" alt="Animated CI/CD pipeline: trigger, validate, security gate, plan, deploy to dev, approval, deploy to prod, operate" width="100%"/>
</p>

| Stage | What's automated |
|---|---|
| ⚡ **Trigger** | Pull requests and pushes start the pipeline, and a nightly run checks for drift |
| 🧪 **CI** | Formatting, syntax and provider checks run on every commit, with state locked in Azure Blob |
| 🔐 **Security gate** | Four scanners run in parallel; the build fails on any high-severity finding |
| 📋 **Plan** | The plan is saved and reused at apply time, so what's reviewed is exactly what's deployed |
| 🚀 **Deploy** | Dev deploys automatically; Prod deploys only after a manual approval |
| 🔑 **Secrets** | Pulled from Key Vault at runtime and never stored in code |
| 📈 **Operate** | Monitoring after the deploy, plus a nightly drift check that opens a GitHub issue when someone changes something by hand in the portal |

---

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=azure,terraform,linux,ubuntu,windows,bash,powershell,git,github,vscode&perline=10" />
</p>

| Area | Technologies |
|---|---|
| **Cloud** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |
| **Infrastructure as code** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) |
| **CI/CD** | ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white) ![YAML](https://img.shields.io/badge/YAML_Pipelines-CB171E?style=flat-square&logo=yaml&logoColor=white) |
| **Azure networking** | VNets · Subnets · NSGs · VNet Peering · Private Endpoints |
| **Azure security** | Key Vault · Managed Identity · Azure Firewall · Azure Policy · Bastion |
| **Compute & infrastructure** | Linux VMs · Windows VMs · Application Gateway · Load Balancer |
| **Monitoring** | Azure Monitor · Log Analytics |
| **Operating systems** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white) |
| **Scripting & version control** | ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

### 🏗️ Featured projects

<table>
<tr>
<td valign="top">

#### 🛡️ [Sentinel Grid](https://github.com/staticnoise404/sentinel-grid) &nbsp; ![In Progress](https://img.shields.io/badge/status-in_progress-f0ad4e?style=flat-square)
Secure Azure network infrastructure, being built with Terraform. The Azure network foundation is now taking shape: **VNETGRID (10.0.0.0/16)**, eight dedicated subnets, subnet-level NSGs with least-privilege rules, remote state storage, and the first route table.

**Current milestone:** network foundation established; route-table association and custom routes are next. The live Terraform implementation is still in the local workspace and will be published as it is validated.

`Terraform` `Azure` `VNet` `8 Subnets` `NSGs` `Route Tables` `Remote State`

<p align="center">
  <img src="assets/architecture.svg" alt="Sentinel Grid architecture: hub-spoke network with Application Gateway WAF, Azure Firewall, Bastion, private VMs, Private Endpoint to Key Vault, monitoring and policy" width="100%"/>
</p>

<p align="center">
  <img src="assets/terminal.svg" alt="Animated terminal: terraform init, security scan, plan and apply for Sentinel Grid" width="85%"/>
</p>

</td>
</tr>
<tr>
<td valign="top">

#### ♻️ [CloudPurge](https://github.com/staticnoise404/cloud-purge)
Finds **unused Azure resources** (orphaned disks, public IPs, NICs) and removes them, but only after a **human approval**, a **grace period** and a final **evidence re-check**. Runs daily as an **Azure Automation** runbook with a **managed identity** (no secrets), deployed with **Terraform** through an **Azure DevOps** pipeline, and writes every outcome to an audit log.

`Azure Automation` `PowerShell` `Terraform` `Managed Identity` `Azure DevOps` `Cost optimization`

<p align="center">
  <img src="https://raw.githubusercontent.com/staticnoise404/cloud-purge/main/assets/cloudpurge-workflow.svg" alt="CloudPurge animated workflow: daily Azure scan, unused rules, protection check, human approval, grace period, evidence re-check, delete and audit log" width="100%"/>
</p>

<p align="center"><strong>REPORT MODE BY DEFAULT · NO APPROVAL, NO DELETION · EVERY OUTCOME AUDITED</strong></p>

</td>
</tr>
<tr>
<td valign="top">

#### ⚖️ [PacketFlow — Load Balancer Lab](https://github.com/staticnoise404/load-balancer-lab)
An interactive, browser-local system design lab for exploring **load-balancing algorithms**, request lifecycles and backend failure scenarios. Experiment with Round Robin, Least Connections, Weighted Round Robin, Random and IP Hash; change traffic and backend conditions, then inspect the resulting behaviour.

`JavaScript` `Simulation Engine` `Load Balancing` `Request Queues` `Failure Testing`

<p align="center">
  <a href="https://staticnoise404.github.io/load-balancer-lab/">
    <img src="assets/packetflow-architecture.svg" alt="PacketFlow architecture: client traffic through a deterministic load balancer simulation engine to a configurable backend pool, with experiments and live metrics" width="100%"/>
  </a>
</p>

<p align="center"><strong><a href="https://staticnoise404.github.io/load-balancer-lab/">OPEN THE LIVE LAB →</a></strong></p>

</td>
</tr>
</table>

---

### 🌐 How a request travels across a network

<p align="center">
  <a href="https://github.com/staticnoise404/staticnoise404/blob/main/assets/networking-guide.svg">
    <img src="assets/networking-banner.svg" alt="Animated: a request travels from a phone through DNS, IP and port, router, firewall and load balancer to the servers, and the response comes back" width="100%"/>
  </a>
</p>

---

### 🔀 Git in 21 commands, explained simply

<p align="center">
  <img src="assets/git-carousel.svg" alt="Animated slideshow of 21 everyday git commands: init, clone, status, add, commit, push, pull, fetch, remote, branch, switch, merge, rebase, cherry-pick, tag, diff, log, stash, restore, reset and revert. Each has a definition, a funny analogy, an example and a tip." width="100%"/>
</p>

<p align="center"><strong><a href="https://staticnoise404.github.io/load-balancer-lab/git-guide/">▶ OPEN THE INTERACTIVE VERSION (pause, play, speed, pick any command) →</a></strong></p>

<p align="center"><sub>The picture above auto-plays slowly (about 20 seconds per command). Prefer to read at your own pace? Open the list below.</sub></p>

<details>
<summary><b>Pick a command</b> (click any one to read it)</summary>

**🟢 Start**

<details><summary><code>git init</code> &nbsp;·&nbsp; start a repo</summary>

Turns the current folder into a Git repository.

> ≈ New notebook: your folder now has a memory.

```bash
git init
```

<sub>Tip: run it once per project.</sub>

</details>

<details><summary><code>git clone</code> &nbsp;·&nbsp; copy a repo</summary>

Downloads a full copy of a remote repo, with history.

> ≈ Photocopying a friend's notebook, mistakes included.

```bash
git clone <url>
```

<sub>Tip: it creates the folder.</sub>

</details>

<details><summary><code>git status</code> &nbsp;·&nbsp; what changed?</summary>

Shows changed, staged and untracked files.

> ≈ "What did I mess with?" Git lists the damage.

```bash
git status
```

<sub>Tip: run it before commits.</sub>

</details>

**💾 Save**

<details><summary><code>git add</code> &nbsp;·&nbsp; stage a change</summary>

Moves changes into the staging area for next commit.

> ≈ Putting items in your shopping basket.

```bash
git add src/app.py
```

<sub>Tip: git add . stages all.</sub>

</details>

<details><summary><code>git commit</code> &nbsp;·&nbsp; save a snapshot</summary>

Saves staged changes as a snapshot in local history.

> ≈ Paying and keeping the receipt for each purchase.

```bash
git commit -m "add login"
```

<sub>Tip: small, clear messages.</sub>

</details>

**🔵 Share**

<details><summary><code>git push</code> &nbsp;·&nbsp; send commits</summary>

Uploads your local commits to the remote repository.

> ≈ Posting homework to the class group.

```bash
git push origin main
```

<sub>Tip: pull first, then push.</sub>

</details>

<details><summary><code>git pull</code> &nbsp;·&nbsp; get commits</summary>

Fetches remote changes and merges them into your branch.

> ≈ Grabbing what everyone else posted, and merging it.

```bash
git pull origin main
```

<sub>Tip: commit your work first.</sub>

</details>

<details><summary><code>git fetch</code> &nbsp;·&nbsp; download, don't merge</summary>

Downloads remote updates without changing your files.

> ≈ Peeking at the group chat without opening files.

```bash
git fetch origin
```

<sub>Tip: safe, never edits files.</sub>

</details>

<details><summary><code>git remote</code> &nbsp;·&nbsp; link to a server</summary>

Manages the server links (like origin) for your repo.

> ≈ Your contact list for servers.

```bash
git remote add origin <url>
```

<sub>Tip: -v lists all remotes.</sub>

</details>

**🟠 Branch**

<details><summary><code>git branch</code> &nbsp;·&nbsp; a new line of work</summary>

Creates or lists branches: separate lines of work.

> ≈ A parallel universe for crazy ideas.

```bash
git branch feature/login
```

<sub>Tip: name it feature/login.</sub>

</details>

<details><summary><code>git switch</code> &nbsp;·&nbsp; move to a branch</summary>

Moves you to another branch to work there.

> ≈ Walking through the door to another universe.

```bash
git switch feature/login
```

<sub>Tip: -c creates + switches.</sub>

</details>

<details><summary><code>git merge</code> &nbsp;·&nbsp; join two lines of work</summary>

Combines another branch's commits into your current one.

> ≈ Joining the universes. Same line edited twice = panic.

```bash
git merge feature/login
```

<sub>Conflict? Fix, add, commit.</sub>

</details>

<details><summary><code>git rebase</code> &nbsp;·&nbsp; replay on a new base</summary>

Replays your commits on top of another base commit.

> ≈ Rewriting history so you started from the newest base.

```bash
git rebase main
```

<sub>⚠️ never on shared branches!</sub>

</details>

<details><summary><code>git cherry-pick</code> &nbsp;·&nbsp; copy one commit</summary>

Applies one chosen commit onto your current branch.

> ≈ Stealing one cherry from another branch.

```bash
git cherry-pick a1b2c3d
```

<sub>Tip: needs the commit hash.</sub>

</details>

<details><summary><code>git tag</code> &nbsp;·&nbsp; mark a release</summary>

Names a specific commit, usually a release like v1.0.

> ≈ A flag planted on a special moment.

```bash
git tag v1.0
```

<sub>Tip: git push --tags shares it.</sub>

</details>

**🔎 Inspect**

<details><summary><code>git diff</code> &nbsp;·&nbsp; see the changes</summary>

Shows line-by-line changes that aren't committed yet.

> ≈ Spot-the-difference game: red out, green in.

```bash
git diff
```

<sub>Tip: --staged = staged only.</sub>

</details>

<details><summary><code>git log</code> &nbsp;·&nbsp; view history</summary>

Lists past commits with author, date and message.

> ≈ The diary of your project. One entry per commit.

```bash
git log --oneline
```

<sub>Tip: --oneline = short view.</sub>

</details>

**🩷 Undo**

<details><summary><code>git stash</code> &nbsp;·&nbsp; shelve work for later</summary>

Temporarily saves uncommitted changes and cleans your tree.

> ≈ Shoving mess in a drawer when a guest arrives.

```bash
git stash push -m wip
```

<sub>Tip: git stash list shows all.</sub>

</details>

<details><summary><code>git restore</code> &nbsp;·&nbsp; discard changes</summary>

Discards changes in a file, back to the last commit.

> ≈ "Forget I touched this." Back to the last saved copy.

```bash
git restore app.py
```

<sub>⚠️ unsaved changes are lost!</sub>

</details>

<details><summary><code>git reset</code> &nbsp;·&nbsp; move back in time</summary>

Moves the branch pointer to an earlier commit.

> ≈ A time machine to an older commit.

```bash
git reset --soft HEAD~1
```

<sub>⚠️ --hard deletes changes!</sub>

</details>

<details><summary><code>git revert</code> &nbsp;·&nbsp; undo with a new commit</summary>

Creates a new commit that undoes an earlier commit.

> ≈ The polite undo: adds an "oops" commit.

```bash
git revert a1b2c3d
```

<sub>Tip: safe on shared branches.</sub>

</details>

</details>

---

### 🧭 Engineering approach

| | |
|---|---|
| 🏗️ **Infrastructure as code** | Every resource is defined in Terraform, so it can be rebuilt the same way every time |
| 🔐 **Security first** | Network controls, managed identities and private connectivity from day one |
| ⚙️ **Automation** | No repeated manual work: if it's done twice, it gets automated |
| ✅ **Controlled deployments** | Validate, scan and plan before anything is applied |
| 📝 **Documentation** | Architecture and design decisions are written down in each repo |

---

### 📊 GitHub activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=staticnoise404&show_icons=true&hide_border=true&count_private=true&theme=tokyonight"/>
  <img height="170" src="https://streak-stats.demolab.com?user=staticnoise404&hide_border=true&theme=tokyonight"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=staticnoise404&theme=tokyo-night&hide_border=true&area=true"/>
</p>

<!-- Snake animation: needs .github/workflows/snake.yml in this repo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/staticnoise404/staticnoise404/output/github-contribution-grid-snake-dark.svg"/>
    <img alt="snake eating contributions" src="https://raw.githubusercontent.com/staticnoise404/staticnoise404/output/github-contribution-grid-snake.svg"/>
  </picture>
</p>

<p align="center"><i>Building secure cloud infrastructure · Automating with code · Learning by engineering</i></p>

<p align="center">
  <img src="assets/footer.svg" alt="" width="100%"/>
</p>
