# 25 Sample Interview Questions for HPC and AI Infrastructure Roles

*By Minda Shewangizaw. Free sample from the HPC & AI Infrastructure Interview Prep Pack.*

These are 25 questions pulled from the full pack, with the same full answers. They cover all six topic areas: Linux, Slurm, GPU health, NCCL and InfiniBand, storage and containers, and cluster operations.

How I'd use them: cover the answer, say yours out loud in a minute or two, and include the commands you'd run. Then compare. If you can explain most of these clearly, you're in decent shape for a first technical screen. The follow-up questions are where prep usually pays off.

Levels: **[Foundational]**, **[Mid]**, **[Senior]**.

## Linux Systems and Troubleshooting

### 1. [Foundational] What is NUMA, and why should an HPC admin care?

Non-Uniform Memory Access means each CPU socket (or part of a socket) has its own local memory. Accessing memory attached to another socket goes over an inter-socket link and is slower with higher latency. On dual-socket servers this can noticeably affect memory-bound codes and MPI ranks if threads run on one socket while their memory lives on the other.

### 2. [Foundational] What is the OOM killer, and how do you find out it ran?

When the kernel can't free enough memory to satisfy allocations, it picks a process to kill. It logs details to the kernel log:

```bash
dmesg -T | grep -i -E 'out of memory|oom-kill|killed process'
journalctl -k -b | grep -i oom
```

The log shows which process triggered it, the OOM score of candidates, and which process got killed. On a Slurm node, also check whether it was a cgroup OOM (job limit) or a system-wide OOM.

### 3. [Senior] A process is stuck in uninterruptible sleep (D state). What does that mean and how do you investigate?

D state means the task is waiting on the kernel for something, usually I/O, and can't be killed, not even with SIGKILL, until that wait finishes.

```bash
ps -eo pid,stat,wchan:30,cmd | awk '$2 ~ /D/'
cat /proc/<pid>/stack
cat /proc/<pid>/wchan
```

If `wchan` or the stack shows NFS or RPC functions, the storage server or network is likely the problem. If it shows block device I/O, look at local disks. A pile of D-state processes with hung-task messages in `dmesg` is a strong sign of storage trouble.

## Users, PAM, UID and SSSD

### 4. [Mid] A user runs `sinfo` and gets a Munge authentication error. How do you troubleshoot?

```bash
munge -n | unmunge                   # quick local test
systemctl status munge
ls -l /etc/munge/munge.key           # should be readable only by the munge user
sha256sum /etc/munge/munge.key       # compare across nodes
timedatectl                          # clock skew
journalctl -u munge -b
```

Common causes: `munged` not running, a key that differs between nodes, wrong permissions or ownership on the key or socket directory, and clock skew beyond the credential TTL. Compare the key checksum on the failing node with the controller.

## Slurm Scheduling and Administration

### 5. [Foundational] Describe the main Slurm daemons and what each one does.

`slurmctld` is the central controller. It tracks node and job state, runs the scheduler, and talks to the compute nodes. `slurmd` runs on each compute node, launches and manages job steps, and reports node state back to the controller. `slurmdbd` is the accounting database daemon. It sits between Slurm and the database (usually MariaDB or MySQL) and handles accounts, users, associations, QoS, usage records and limits. `slurmrestd` is an optional REST API daemon.

```bash
scontrol ping          # controller (and backup) health
scontrol show config | grep -i -E 'SlurmctldHost|AccountingStorage'
```

### 6. [Foundational] How does Slurm schedule GPUs?

GPUs are generic resources (GRES). Nodes declare them in `slurm.conf` (for example `Gres=gpu:a100:8`), and `gres.conf` can map each GPU to device files and CPUs. Users request GPUs with options like `--gres=gpu:2`, `--gpus-per-node=2`, `--gpus-per-task=1` or `--gpus=4`.

```bash
sinfo -o '%N %G %g'
scontrol show node <gpu-node> | grep -i gres
```

### 7. [Mid] How does backfill work?

The main scheduler goes through jobs in priority order and starts what it can. When the top job can't start yet, it computes a reservation (a planned start time) for it based on when running jobs are expected to finish. Backfill then looks at lower-priority jobs and starts those that can finish before that planned start, or that don't delay reserved jobs, filling idle resources.

```bash
scontrol show config | grep -i -E 'SchedulerType|SchedulerParameters'
sdiag | grep -i backfill
```

### 8. [Mid] What does the pending reason `Priority` mean versus `Resources`?

`Priority` means the job could run, but higher-priority jobs are ahead of it. `Resources` means the job is waiting for resources to become available. Other reasons point to limits (`QOSMax...`, `AssocGrp...`), dependencies (`Dependency`), holds (`JobHeldUser`, `JobHeldAdmin`), or begin times (`BeginTime`).

### 9. [Mid] How do you drain a node and bring it back?

```bash
scontrol update nodename=node001 state=drain reason="replacing fan"
sinfo -R
scontrol update nodename=node001 state=resume
```

Draining lets running jobs finish. To stop them, you'd cancel the jobs or use other admin actions per site policy. `scontrol update nodename=node001 state=down reason="..."` marks it down.

## GPU Health, DCGM and Xid Errors

### 10. [Mid] What is persistence mode, and why do GPU servers enable it?

Without persistence mode, the driver unloads when no clients use the GPU, and the next CUDA application pays the cost of re-initializing it. Persistence mode keeps the driver loaded.

```bash
nvidia-smi -q | grep -i persistence
nvidia-smi -pm 1
systemctl status nvidia-persistenced
```

The recommended way on data center systems is the `nvidia-persistenced` daemon, enabled as a service. It also matters for DCGM, which expects GPUs to be accessible consistently.

### 11. [Foundational] What is an Xid error, and where do you find it?

An Xid is an error report from the NVIDIA driver written to the kernel log. It can indicate a hardware problem, a driver problem, or a user application problem. Look for it with:

```bash
dmesg -T | grep -i 'NVRM: Xid'
journalctl -k | grep -i xid
```

The message includes the PCI bus ID and the Xid number, for example `NVRM: Xid (PCI:0000:5a:00): 79, GPU has fallen off the bus.`

### 12. [Mid] What does Xid 79 mean?

Xid 79 means "GPU has fallen off the bus." The driver tried to access the GPU over PCIe and found it isn't accessible. Common causes include power issues, PCIe link problems, overheating, hardware failure, or the GPU hanging. It usually needs a node reboot, and if it keeps happening, hardware investigation.

### 13. [Mid] What are DCGM diagnostic levels?

`dcgmi diag` runs diagnostics at different levels, from quick to long and thorough:

```bash
dcgmi diag -r 1       # quick: seconds, basic checks
dcgmi diag -r 2       # medium: a few minutes
dcgmi diag -r 3       # long: more thorough, includes stress tests
dcgmi diag -r 4    # extra long (newer DCGM), includes memory tests
```

Level 1 is good for quick checks, level 3 for acceptance or after repairs, and higher levels when you suspect hardware problems. Exact tests per level depend on DCGM version.

## NCCL, InfiniBand and Distributed Training

### 14. [Foundational] What's the difference between InfiniBand and RoCEv2?

InfiniBand is its own network fabric with its own link layer, switches, and a subnet manager. RoCEv2 (RDMA over Converged Ethernet) carries RDMA traffic over standard Ethernet/IP/UDP networks. RoCE needs a carefully configured lossless Ethernet fabric, usually with Priority Flow Control (PFC) and ECN-based congestion control (DCQCN), to perform well. InfiniBand handles lossless behavior and congestion with its own mechanisms.

### 15. [Foundational] Explain AllReduce, AllGather, ReduceScatter and Broadcast.

AllReduce combines values from all ranks with an operation like sum, and gives the result to every rank (used for gradient averaging in data parallel training). AllGather collects data from all ranks and gives every rank the full concatenated result. ReduceScatter reduces values and scatters pieces of the result so each rank gets one piece. Broadcast sends data from one rank to all others.

### 16. [Foundational] What does `NCCL_DEBUG=INFO` do?

It makes NCCL print details about version, topology detection, chosen algorithms, transports and network devices. `NCCL_DEBUG=WARN` shows warnings. `NCCL_DEBUG_SUBSYS` narrows output to subsystems like `INIT`, `NET`, `GRAPH`, `COLL`. Logs can be large, so use them on test runs.

### 17. [Senior] A training job hangs at the same step every run, and all GPUs show 100% utilization. What could cause that?

If GPUs are busy but stuck, they might be spinning inside an NCCL kernel waiting for data from another rank. That happens when ranks are out of sync: one rank entered a different collective, or skipped one due to a divergent code path (for example conditional logic that differs across ranks, or different numbers of batches). Check per-rank stack traces or flight recorder dumps, and look at data loader behavior if some ranks run out of data earlier.

## HPC Storage and Containers

### 18. [Mid] What is Lustre striping?

Striping splits a file's data across multiple OSTs. Stripe count is how many OSTs a file uses, and stripe size is how much data is written to one OST before moving to the next.

```bash
lfs getstripe /scratch/alice/bigfile
lfs setstripe -c 8 -S 4M /scratch/alice/newdir
lfs df -h
lfs osts
```

### 19. [Mid] Why are machine learning datasets with millions of small files a problem on shared filesystems?

Each sample read may involve open, stat and read operations, and data loaders with many workers multiply that. Metadata servers become the bottleneck, data loading slows, GPUs wait, and other users feel the slowdown. Packing data into larger files (tar shards, WebDataset, TFRecord, Parquet, or similar formats) reduces metadata operations and improves sequential reads.

### 20. [Foundational] Why don't HPC clusters usually let users run Docker directly?

Docker traditionally runs a root-owned daemon, and users who can control it can effectively get root on the host, which is a security problem on shared systems. Docker also doesn't integrate naturally with HPC schedulers, MPI and shared filesystems. HPC container runtimes are designed to run as the user without privilege escalation.

### 21. [Mid] What are Enroot and Pyxis?

Enroot is NVIDIA's unprivileged container runtime that imports and runs container images as the user, often from Docker/OCI images, using a squashfs or unpacked root filesystem. Pyxis is a Slurm plugin from NVIDIA that integrates Enroot with Slurm, adding options like `--container-image` to `srun`.

```bash
srun --container-image=nvcr.io/nvidia/pytorch:24.10-py3 \
  --container-mounts=/scratch:/scratch python train.py
```

## Cluster Design and Operations

### 22. [Foundational] What is configuration drift, and why is it a problem?

Drift happens when a node's actual configuration differs from the intended one, usually because someone changed something by hand, a failed update, or a partial rollout. Drifted nodes behave differently, causing hard-to-reproduce bugs and inconsistent performance. Configuration management helps prevent and detect it.

### 23. [Mid] What would a GPU cluster acceptance test include?

Hardware inventory checks, firmware and driver versions, DCGM diagnostics (level 3 or higher), GPU stress tests (like NVIDIA's dcgm or vendor burn tools), memory tests, NCCL tests within and across nodes, InfiniBand bandwidth tests (`ib_write_bw`), storage performance tests, and a realistic training or HPC benchmark run across many nodes. Compare results against expected baselines and check logs for errors afterward.

### 24. [Foundational] What are the first steps when you get an alert that several nodes are down?

Confirm the scope: how many nodes, which racks or switches, when it started.

```bash
sinfo -R
sinfo -N -o '%N %T %E' | grep -i down
```

Check shared dependencies: a top-of-rack switch, power, storage, the controller, or network services. Many nodes failing together usually means a shared cause. Then check logs and monitoring for the time window.

### 25. [Mid] How do you explain a cluster issue to ML researchers who just want their jobs to run?

Be clear and practical: what happened, how it affects their jobs, what they can do (resubmit, use checkpoints, expect delays), and when you expect it fixed. Avoid jargon they don't need, but give enough detail for those who want it. Follow up when it's resolved.

---

## Want the full set?

The full **HPC & AI Infrastructure Interview Prep Pack** has 310 questions with answers across the six guides, 15 mock interview troubleshooting scenarios (like "multi-node 64-GPU training hangs at epoch 3" and "jobs pending with Resources while GPUs look idle"), five topic cheat sheets, and a 30-day study plan. Markdown and PDF.

[HPC & AI Infrastructure Interview Prep Pack](https://mshew001.gumroad.com/l/edzncd)
