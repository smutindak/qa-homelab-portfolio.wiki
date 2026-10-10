# Homelab: Infrastructure & DevOps

Outside my day-to-day QA role, I design, build, and operate my own infrastructure end-to-end — treating it with the same engineering discipline I apply professionally: everything is version-controlled, documented, peer-reviewable, and deployed through an automated pipeline, not changed by hand on a live host.

## Platform

- Two Proxmox VE hypervisors — a dedicated server plus a repurposed workstation — running a mixed fleet of LXC containers and VMs.
- Every deployed workload is defined as a Docker Compose stack, version-controlled in a dedicated git repository, with a strict 1:1 mirror between what's in the repo and what's running on each host.

## CI/CD: Automated Deploy Pipeline

- Built a Git-triggered deploy pipeline that diffs every merge to the main branch, identifies which infrastructure stacks changed, and pushes only those changes to the correct host — no manual deploys.
- The pipeline copies the full stack directory (not just the compose file) to the target host over SSH and re-runs `docker compose up -d --build --remove-orphans`, so image and build updates are always picked up.
- Hardened the pipeline against real failure modes found in production: an SSH key handling issue on first rollout, a Docker Compose caching behavior that silently skipped container recreation on config-only changes (causing a live outage before it was caught and fixed), and a single-unreachable-host condition that was blocking deploys to every other host — fixed so one host's failure no longer blocks the rest.

## Configuration Management: Ansible

- Built Ansible playbooks to patch and maintain every LXC container and VM across both hypervisors, orchestrated through a self-hosted automation server rather than run ad hoc from a laptop.
- Playbooks connect through Proxmox itself — SSH to the hypervisor, then into each guest — rather than opening direct SSH access to every container, keeping the attack surface smaller.
- Found and resolved real constraints while rolling this out: a network segmentation rule that silently blocked the automation host from reaching part of the fleet, an incorrect default configuration assumption, and an edge case where a playbook could reboot its own control node mid-run.

## Backup & Disaster Recovery

- Designed a layered backup strategy: a dedicated backup server for VM/container-level backups, an offsite rotation to removable media, and a secondary off-site mirror.
- Built and tested dedicated disaster-recovery tooling capable of rebuilding a Proxmox host from scratch and restoring every guest from backup — validating that backups are actually restorable, not just that they exist.
- Identified and documented a real architectural risk: the backup server originally ran as a VM on the same physical host it was backing up, meaning a full hardware failure would have taken out production and backups together — treated as an open finding and tracked, the same way I'd track a test gap rather than let it go unrecorded.

## Engineering Practices

- Every infrastructure change goes through a pull request and code review before merging — nothing is changed directly on a running host.
- Every non-trivial change is documented with a reproducible writeup: the problem, the steps taken, how to verify the fix worked, and any missteps along the way — the same instinct that drives a good bug report or runbook.
