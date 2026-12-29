# Linux Ops Lab

A hands-on Linux, Git, and operational hygiene lab documenting my path into DevOps and Site Reliability Engineering (SRE).

## Purpose
This repository tracks practical system administration, automation, and documentation exercises built on a native Ubuntu Desktop environment. Every change is version-controlled via SSH-authenticated Git with a security-first workflow.

## Repository Structure
- `scripts/` — Bash and automation scripts for system checks and routine ops tasks
- `docs/` — Sanitized architecture notes, troubleshooting runbooks, and learning logs
- `tests/` — Verification checks and validation scripts

## Security & Data Hygiene
- **Zero secrets in Git:** `.gitignore` blocks SSH keys, `.env` files, raw logs, and local baseline dumps.
- **Sanitized documentation:** Local IPs, hostnames, MAC addresses, and hardware identifiers are redacted before commit.
- **SSH authentication:** Ed25519 key-based authentication to GitHub.

## Progress Log
- **Days 1–3:** Established local Ubuntu baseline and verified Ed25519 SSH trust with GitHub.
- **Day 4:** Configured Git, initialized `linux-ops-lab` on `main`, and committed secret-blocking `.gitignore`.
- **Day 5:** Scaffolded `scripts/`, `docs/`, and `tests/`, added this README, and pushed to GitHub.
