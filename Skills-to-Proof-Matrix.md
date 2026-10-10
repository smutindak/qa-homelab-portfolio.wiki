# Skills → Proof Matrix

A lot of CVs claim DevOps-adjacent skills. This page is the evidence: for each area, what I've done professionally, and what I've independently designed and operate in my own infrastructure — version-controlled, peer-reviewed, and automated, not a one-off tutorial follow-along.

| Skill Area | Demonstrated Professionally | Demonstrated in My Homelab |
|---|---|---|
| **CI/CD & Release Engineering** | Built and ran containerized CI/CD on Bitbucket Pipelines with self-hosted runners; parallel execution cut pipeline costs by 25% | Designed a Git-triggered deploy pipeline that diffs every merge to `main` and auto-deploys only the changed infrastructure to the correct host — see [[Homelab Infrastructure and DevOps]] |
| **Containerization (Docker)** | Migrated a Selenium pipeline from Docker-in-Docker to native Docker runners, resolving memory/thread/browser issues; Dockerized Android emulators for mobile test execution | Run and maintain a fleet of production Docker Compose stacks as infrastructure-as-code, version-controlled and deployed automatically |
| **Configuration Management (Ansible)** | Infrastructure automation listed as a core competency and applied to CI/CD runner management | Built Ansible playbooks, orchestrated through a self-hosted automation server, to patch and maintain every container and VM across two physical hosts |
| **Virtualization & Systems Administration (Proxmox)** | Proxmox VE used as part of CI/CD and test environment infrastructure | Operate two Proxmox VE hypervisors running a mixed fleet of LXC containers and VMs; built and tested disaster-recovery tooling to rebuild a host from backup |
| **Backup & Disaster Recovery** | Risk management and release-confidence are core to the QA role | Designed and operate a layered backup strategy — on-site backup server, offsite rotation, and a secondary off-site mirror — and validated it by testing full host recovery, not just assuming backups work |
| **Root-Cause Defect Analysis** | Investigate complex defects with developers, intercepting network traffic to capture and assert on API responses and trace root cause | Documented, reproducible root-cause investigations into real production defects in software I designed and built — see [[Debugging Case Studies]] |
