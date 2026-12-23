# HPC & AI Infrastructure Interview Prep

I'm an HPC and AI infrastructure engineer, and I've sat on both sides of interviews for cluster, Slurm and GPU infrastructure roles. The questions that trip people up are rarely trivia. They're things like "why is this job pending when GPUs look idle?" or "a multi-node training job hangs, where do you look first?" You answer those well if you've actually debugged them, or if you've practiced explaining how you would.

This repo has a free sample of 25 interview questions with full answers, taken from my **HPC & AI Infrastructure Interview Prep Pack**. The sample stands on its own: every answer includes the reasoning and the commands I'd use.

## Free sample

**[sample-25-questions.md](sample-25-questions.md)**: 25 questions across all six topics, with full answers.

Suggested way to use it:

1. Cover the answer and respond out loud, as if the interviewer were in the room.
2. Mention the commands you'd actually run and what you'd look for in the output.
3. Compare with the written answer and note what you missed.
4. Ask yourself the likely follow-up. If you said "check the logs," which logs, and what line are you looking for?

## What's in the full pack

The full pack has **310 questions with answers**, tagged Foundational, Mid or Senior, in six guides:

| Guide | Questions | Topics |
|---|---|---|
| Linux systems and troubleshooting | 57 | Boot and systemd, sysctl and kernel parameters, NUMA, hugepages, cgroups v2, OOM killer, CPU/memory/I/O bottlenecks, perf, strace, ss, ethtool, PAM, SSSD, Munge, NTP, DNS |
| Slurm scheduling and administration | 60 | slurmctld, slurmdbd, slurmd, cons_tres, GRES and GPU scheduling, QoS, fairshare and multifactor priority, backfill, job arrays and dependencies, reservations, prolog/epilog, draining and recovery, sacct, sdiag, scontrol |
| GPU health, DCGM and Xid | 56 | nvidia-smi, MIG, NVLink and NVSwitch, PCIe topology and ACS, ECC and row remapping, Xid 31/43/48/63/64/74/79/94/95, DCGM diagnostics levels 1 to 4, health checks, throttling, persistence mode, Fabric Manager |
| NCCL, InfiniBand and distributed training | 50 | InfiniBand vs RoCEv2, ibstat, iblinkinfo, perfquery, ib_write_bw, GPUDirect RDMA, collectives, ring vs tree, NCCL_DEBUG and other NCCL variables, stragglers, silent data corruption, checkpointing |
| HPC storage and containers | 45 | Lustre OSTs, MDTs and striping, GPFS/Storage Scale, NFS tuning, local NVMe scratch, metadata storms, small-file ML datasets, Apptainer, Enroot and Pyxis, Docker on HPC |
| Cluster design and operations | 42 | Bare-metal provisioning, Ansible and configuration drift, Prometheus/Grafana/DCGM exporter, burn-in and acceptance testing, maintenance windows, incident triage, talking to researchers and leadership |

Plus:

- **15 troubleshooting scenarios** written as mock interview prompts, each with clarifying questions, a diagnostic path, likely root causes, and what separates a senior answer from a junior one.
- **Five topic cheat sheets** for the last hour before an interview.
- **A 30-day study plan**, with a one-week crash version.
- Markdown and PDF versions of everything.

[Get the full HPC & AI Infrastructure Interview Prep Pack](https://mshew001.gumroad.com/l/edzncd)

## Sources

Questions and answers are generic and based on public documentation: SchedMD Slurm docs, NVIDIA driver, DCGM, Xid and NCCL docs, and Linux, storage and container project docs. Nothing here comes from any specific employer's interview process.

## License

MIT. See [LICENSE](LICENSE).

## More Free HPC & AI Infra Starters

Other free HPC and AI infra starters from me on GitHub:
- [slurm-docker-practice-lab](https://github.com/mshew001/slurm-docker-practice-lab): 3-node Slurm 24.11 cluster in Docker Compose for your laptop
- [gpu-cluster-health-check](https://github.com/mshew001/gpu-cluster-health-check): GPU node quick check, top-10 Xid cheat sheet and starter Prometheus alerts
- [private-ai-server-starter](https://github.com/mshew001/private-ai-server-starter): self-hosted Ollama + Open WebUI starter, GPU preflight script and VRAM cheat sheet
All four full kits are in the [Complete HPC, GPU & Private AI Infrastructure Bundle](https://mshew001.gumroad.com/l/vilpea) for $89 ($136 if bought separately).

Want all four starters in one place offline? The free [HPC, GPU & AI Infra Quick-Reference Starter Pack ($0)](https://mshew001.gumroad.com/l/hpc-gpu-starter-pack) bundles the reference sheets from all four repos into a 17-page PDF handbook, along with the scripts.
