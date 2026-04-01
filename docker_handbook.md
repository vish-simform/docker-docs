# The Docker Mastery Handbook: A Comprehensive Guide to Containers and Linux Fundamentals

## Introduction

This handbook is a deep, rigorous exploration of Docker and Linux containerization. Unlike surface-level tutorials, we will move beyond the CLI commands and understand the *why* behind every feature. We'll examine the kernel primitives that make containers possible (namespaces, cgroups, UnionFS), the architecture of the Docker daemon and its components (containerd, runc, shim), and the mental models you need to debug and optimize containerized systems in production.

Whether you're a DevOps engineer, platform architect, or curious developer, this book will take you from "I can run `docker run nginx`" to "I understand every system call that just happened, and I can troubleshoot anything that breaks."

Our journey spans five parts:
1. **The Foundations**: Linux primitives without which containers cannot exist.
2. **The Engine**: The software architecture of Docker and its components.
3. **Mental Models & Flows**: How to reason about containers in real systems.
4. **DevOps Pragmatism**: Crafting production-ready containers.
5. **Advanced Scenarios & Production**: Debugging, profiling, and knowing when NOT to use Docker.

Each section follows a deliberate structure: we start with an analogy, explain the *why*, define the *what*, walk through the *how* with real commands, highlight gotchas, and distill a core mental model.

Let's begin.

---

# Part 1: The Foundations (Linux Primitives)

## 1.1 Introduction: Why Containers? (The Illusion of the VM)

**The Analogy**

Imagine you're shipping software to a friend. It works perfectly on your laptop. But when your friend runs it, it fails — different OS, different libraries, different versions of Python. A Virtual Machine (VM) solves this by shipping an entire operating system in a box: your app, all its dependencies, and a whole guest OS kernel. But you're shipping a 2GB box when your app is only 50MB. A container is like shipping a sealed-container with just your app, its immediate dependencies, and a manifest that says "I only need Linux glibc version X.Y" — the host OS provides the kernel, but your app runs in complete isolation.

**The Why**

For decades, the deployment problem was unsolved. Developers said "it works on my machine," then operations had to manually install, configure, and patch dependencies on production servers. Virtual Machines helped by isolating entire operating systems, but they were heavy: each VM required a full kernel (~100MB), a full user-space, a hypervisor. Running 100 services meant 100 VMs, each consuming RAM and CPU just to exist. Modern cloud deployments demanded density: the ability to run thousands of isolated workloads on shared hardware without the overhead of hypervisors. This drove the resurrection and industrialization of Linux containers — a OS-level isolation mechanism that had existed in Unix variants for decades but was never fully realized until Docker packaged it, made it simple, and gave it a name.

**The What**

A container is a Linux process (or group of processes) that runs in its own isolated namespaces (private view of PID, network, filesystem, etc.) with resource limits enforced by cgroups. It shares the host kernel, unlike a VM. The container image is a layered filesystem snapshot plus metadata (environment variables, entry point, etc.); when you run a container, the kernel starts a process that sees only those layers as its root filesystem `/`. To the process inside, it looks like a complete Linux system — but it's not. It's a lightweight, managed illusion.

Container vs. VM at scale:

```text
VMs (Per-process isolation via hypervisor):
┌─────────────────────────────────────────┐
│ VM 1: Nginx                             │
│ ├─ Guest OS (kernel, init, libc, etc)  │
│ ├─ ~500MB RAM                           │
│ └─ Hypervisor overhead                  │
├─────────────────────────────────────────┤
│ VM 2: PostgreSQL                        │
│ ├─ Guest OS (kernel, init, libc, etc)  │
│ ├─ ~500MB RAM                           │
│ └─ Hypervisor overhead                  │
├─ ... (repeat for every microservice)    │
│ Density: ~10–20 services per host       │
└─────────────────────────────────────────┘

Containers (Per-process isolation via kernel namespaces):
┌─────────────────────────────────────────┐
│ HOST KERNEL (shared, efficient)          │
├─────────────────────────────────────────┤
│ Container 1: cgroups + namespaces       │
│ └─ Nginx (~50MB), sees fake /           │
├─────────────────────────────────────────┤
│ Container 2: cgroups + namespaces       │
│ └─ PostgreSQL (~100MB), sees fake /     │
├─ ... (repeat, minimal overhead)         │
│ Density: ~100–1000s services per host   │
└─────────────────────────────────────────┘
```

**The How**

When you run `docker run -d nginx`, Docker (the daemon) internally:
1. Creates a new network namespace (isolated network stack).
2. Creates a new mount namespace (isolated filesystem view).
3. Creates a new PID namespace (isolated process tree).
4. Sets up cgroups to limit CPU/memory.
5. Calls the kernel to spawn a process (using `clone()` syscalls with specific namespace flags).
6. The new process sees `/` as the container image's root, not the host filesystem.

To the Nginx process, it looks like a private Linux machine. To the kernel, it's just a process with certain limits and namespace flags set.

**GOTCHA**

> **⚠ GOTCHA:**
> - Containers share the host kernel. A kernel exploit inside a container can compromise the host. VMs do not have this risk. (Mitigated by seccomp, AppArmor, and rootless mode — topics for later.)
> - "Docker is not a VM" — containers are process isolation, not machine isolation. A single process crash in one container doesn't bring down others (cgroups partition resources), but a kernel panic affects all containers on the host.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** A container is a process wrapped in a namespace and resource-limited by cgroups. When you `docker run`, you're not starting a machine — you're starting a process that sees a fake, isolated view of the filesystem and network, but shares the host kernel for efficiency. This is why containers are 100× lighter than VMs.

---

## 1.2 The Linux Kernel: The True Host

**The Analogy**

Imagine a factory where all workers share the same time-keeping system and power grid (the kernel). Each work crew (container) has its own private workshop (namespace), its own supply budget (cgroups), and its own toolbox (filesystem). The workers don't see the other crews or their supplies, but they all rely on the same factory powerhouse. If the power grid fails, everyone stops — but as long as it runs, each crew can work independently. The kernel is that factory powerhouse: invisible but absolutely critical.

**The Why**

Containers are not self-contained machines. They are processes. Every process that ever runs on Linux — whether in a container or not — relies on a single, shared Linux kernel running in ring 0 (privileged CPU mode). The kernel mediates all access to hardware: memory, CPU, disk, network interfaces. It provides system calls (`clone()`, `mount()`, `write()`, `open()`, etc.) that applications invoke to do anything useful. Historically, processes could see everything and interfere with each other. Linux containers work by fragmenting the kernel's internal state so that one process's view of "what processes exist?" or "what network interfaces exist?" is completely different from another's. But the kernel itself — the code running in ring 0, the scheduler, the filesystem, the network stack — is shared. This is why containers are so efficient (no hypervisor), but also why they are not a complete sandbox like a VM.

**The What**

The Linux kernel is a monolithic program that runs in privileged CPU mode (ring 0) and mediates all hardware access. It exposes an API to user-space (your applications) via system calls. Applications never directly touch hardware; they ask the kernel "can I read this file?" or "can I bind to this network port?" or "can I use 2GB of RAM?". The kernel decides based on permissions, available resources, and any namespace isolation rules.

The kernel's role in containers:

```text
┌──────────────────────────────────────────────────────┐
│                   KERNEL (Ring 0)                    │
│  ─────────────────────────────────────────────────  │
│  Process Scheduler  │  Memory Mgmt  │  VFS           │
│  Network Stack      │  cgroups      │  Device Mgmt   │
│  Namespace Engine   │  Security     │  Filesystem    │
└──────────────────────────────────────────────────────┘
          ↓         ↓         ↓         ↓
    ┌─────────┐┌─────────┐┌─────────┐┌─────────┐
    │*Container1*      │*Container2*      │*Host*
    │ Process │        │ Process │        │Process│
    │ PID: 1  │        │ PID: 1  │        │PID: 5│
    │ NET ns  │        │ NET ns  │        │ns: X │
    │ Sees    │        │ Sees    │        │Sees  │
    │ eth0    │        │ eth1    │        │eth0  │
    │ lo      │        │ lo      │        │eth1  │
    └─────────┘        └─────────┘        └─────────┘
```

All processes (including those in containers) run user-space code and invoke kernel system calls. The kernel's namespace machinery means Container 1 and Container 2 see different process trees, different network interfaces, different filesystem roots — but they all run on the same kernel.

**The How**

Every container process starts with a `clone()` system call. This is how a parent process spawns a child process on Linux. The `clone()` call accepts flags that determine which kernel resources the child shares with the parent and which it gets isolated copies of.

Example (pseudo-code, not real Docker, but illustrative):

```c
// Parent process (Docker daemon) calls:
pid_t child_pid = clone(
    container_main,                    // Function to run in child
    stack + STACK_SIZE,                // Child's stack memory
    CLONE_NEWPID |                     // Isolate process tree
    CLONE_NEWNET |                     // Isolate network stack
    CLONE_NEWNS |                      // Isolate filesystem mounts
    CLONE_NEWIPC |                     // Isolate IPC
    CLONE_NEWUTS |                     // Isolate hostname/domainname
    SIGCHLD,                           // Signal when child exits
    NULL
);
// Child sees PID 1, a private /proc, private network — but same kernel.
```

On a running container, you can inspect the namespaces:

```bash
# Start a container and find its PID
$ docker run -d --name example nginx
$ docker inspect example | grep Pid
"Pid": 1234

# Ask: what namespaces does this process belong to?
$ ls -la /proc/1234/ns/
lrwx------ 1 root root 0 Apr  1 10:00 cgroup -> cgroup:[4026531835]
lrwx------ 1 root root 0 Apr  1 10:00 ipc -> ipc:[4026532156]
lrwx------ 1 root root 0 Apr  1 10:00 mnt -> mnt:[4026532157]
lrwx------ 1 root root 0 Apr  1 10:00 net -> net:[4026532158]
lrwx------ 1 root root 0 Apr  1 10:00 pid -> pid:[4026532159]
lrwx------ 1 root root 0 Apr  1 10:00 user -> user:[4026532160]
lrwx------ 1 root root 0 Apr  1 10:00 uts -> uts:[4026532161]

# Each symlink points to a namespace. The inode number identifies which processes share it.
# Compare to the host:
$ ls -la /proc/self/ns/ | head -3
lrwx------ 1 root root 0 Apr  1 10:00 pid -> pid:[4026531836]  # Different!
```

The container's PID namespace inode `[4026532159]` is different from the host's `[4026531836]`, proving they are isolated.

**GOTCHA**

> **⚠ GOTCHA:**
> - The kernel version running on the host is the kernel running in the container. You cannot run a container with a newer kernel than the host, or with a different kernel version. Containers are forgiving about minor version mismatches, but a kernel syscall that doesn't exist on the host will fail inside a container.
> - Kernel memory (`kmem`) is shared. Containers cannot isolate kernel memory usage, only user-space memory (this has improved in recent kernel versions via kernel memory accounting, but it's a historical limitation and still a gotcha in older systems).

**Mental Model Summary**

> **🧠 MENTAL MODEL:** The kernel is ring-0 firmware shared by all processes. Containers are not separate kernels — they are processes running the same kernel, but the kernel's namespace machinery gives each process a fragmented, isolated view of process trees, networks, and filesystems. This shared-kernel design is why containers are lightweight and fast, but also why a kernel panic affects all containers.

---

## 1.3 Namespaces (Isolation): PID, NET, MNT, UTS, IPC, USER

**The Analogy**

Imagine a library where each reading room has its own directory of books, phone system, mailbox, and clock on the wall. The reading rooms sit in the same building (kernel) and use the same electricity and plumbing, but a student in Room A cannot see the books in Room B, cannot call Room B's phone line, and doesn't see Room B's mail. Linux namespaces work the same way: they partition the kernel's internal state so each container sees its own version of processes (`pid` namespace), network (`net` namespace), filesystem (`mnt` namespace), hostname (`uts` namespace), inter-process communication (`ipc` namespace), and user accounts (`user` namespace).

**The Why**

Without namespaces, all processes on a Linux machine would see the same global state: the same process tree, the same network interfaces, the same mounted filesystems, the same hostname and timezone, the same user IDs, the same message queues. A container must have the illusion of its own "machine" — when the app inside asks "what is my PID?", it should get `1`, not `8429`. When it queries "what network interfaces do I have?", it should see only eth0 (virtual), not the host's eth0, eth1, docker0, etc. Namespaces fragment the kernel's namespace so each container (process group) gets its own isolated view while remaining dependent on the same underlying kernel. This is the core mechanism that makes containers lightweight and safe.

**The What**

Linux provides seven major namespace types (and a few newer specializations):

1. **PID namespace**: Isolates the process tree. Process 1 (init) inside the namespace is the parent of all processes in that namespace. The container's "ps" command only sees processes in its PID namespace.

2. **NET namespace**: Isolates network stack. Each namespace has its own network interfaces (eth0, lo, etc.), routing table, iptables/netfilter rules, TCP/UDP sockets, and multicast groups. Containers can bind the same port (e.g., :8080) if they're in different NET namespaces.

3. **MNT namespace**: Isolates mount points (the filesystem view). A container sees its own root `/` as the image's filesystem root, separate mount points, and cannot see the host's `/proc`, `/sys`, or `/home`.

4. **UTS namespace**: Isolates hostname and domainname. A container sees its own hostname (set via `--hostname` flag or from image metadata) and is unaware of the host's hostname.

5. **IPC namespace**: Isolates System V IPC resources (message queues, semaphores, shared memory segments). Processes in one IPC namespace cannot access IPC objects in another.

6. **USER namespace**: Isolates user and group ID mappings. A container can run as UID 0 inside its namespace while mapping to a non-root UID (e.g., UID 100000) on the host. This is the basis of rootless containers.

7. **CGROUP namespace** (newer): Isolates cgroup view. A container sees its own cgroup as root (/) rather than the host's cgroup hierarchy.

The relationship:

```text
┌────────────────────────────────────────────────────────────────┐
│ HOST SYSTEM                                                    │
│ ┌──────────────────────┬──────────────────────┬──────────────┐ │
│ │ PID ns (host):       │ NET ns (host):       │ MNT ns:      │ │
│ │ ├─ PID 1 (init)      │ ├─ eth0 10.0.0.2    │ ├─ /         │ │
│ │ ├─ PID 2 (sshd)      │ ├─ eth1 (unused)    │ ├─ /home     │ │
│ │ ├─ PID 100 (docker)  │ ├─ lo 127.0.0.1     │ └─ /var      │ │
│ │ └─ ...               │ └─ docker0 172.17   │               │ │
│ └──────────────────────┴──────────────────────┴──────────────┘ │
│                                                                │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐  │
│  │ Container A     │  │ Container B     │  │ HOST NS VIEW │  │
│  │ (C namespace)   │  │ (C namespace)   │  │              │  │
│  │                 │  │                 │  │              │  │
│  │ PID ns:         │  │ PID ns:         │  │ PID: 100 ─┐  │  │
│  │ ├─ PID 1 (app) │  │ ├─ PID 1 (app) │  │      ├─ C A ns │  │
│  │ └─ PID 2 (sh)  │  │ └─ PID 2 (sh)  │  │      └─ C B ns │  │
│  │                 │  │                 │  │              │  │
│  │ NET ns:         │  │ NET ns:         │  │ eth0 ──┐      │  │
│  │ └─ eth0 172...  │  │ └─ eth0 172...  │  │    ├─ veth-A │  │
│  │                 │  │                 │  │    └─ veth-B │  │
│  │ MNT ns:         │  │ MNT ns:         │  │              │  │
│  │ └─ / (image)    │  │ └─ / (image)    │  │              │  │
│  └─────────────────┘  └─────────────────┘  └──────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

Each container's processes are isolated by namespace, but all run the same host kernel.

**The How**

When Docker creates a container, it calls `clone()` with flags for each namespace to create:

```bash
# Example: what clone() flags Docker uses
# (This is not exact Docker code, but the principle)
clone(
    container_entrypoint_function,
    stack_pointer,
    CLONE_NEWPID   |   # New PID namespace
    CLONE_NEWNET   |   # New NET namespace
    CLONE_NEWNS    |   # New MNT namespace (mount)
    CLONE_NEWIPC   |   # New IPC namespace
    CLONE_NEWUTS   |   # New UTS namespace (hostname)
    CLONE_NEWUSER  |   # New USER namespace (rootless)
    SIGCHLD,           # Send SIGCHLD on child exit
    NULL,
    parent_tid_ptr,
    child_tid_ptr,
    tls_ptr
);
```

After `clone()` returns, the child process (container) is in new namespaces. To inspect them live:

```bash
# Start a container
$ docker run -d --name test-ns alpine sleep 1000
7f3c1a2b4c5d

# Get its PID
$ docker inspect test-ns | grep '"Pid"'
"Pid": 12345

# Check what it sees as PID 1 (inside its namespace, it's init)
$ docker exec test-ns ps aux
PID   USER     TIME  COMMAND
1     root     0:00  sleep 1000
...

# But on the host, the container is just a grandchild:
$ ps aux | grep 12345
root     12345  0.0  0.0   1024   500 ?  Ss  10:00   0:00 sleep 1000

# Now check the namespaces:
$ ls -l /proc/12345/ns/
lrwx------ 1 root root 0 Apr  1 10:01 cgroup -> cgroup:[4026531835]
lrwx------ 1 root root 0 Apr  1 10:01 ipc -> ipc:[4026532910]
lrwx------ 1 root root 0 Apr  1 10:01 mnt -> mnt:[4026532911]
lrwx------ 1 root root 0 Apr  1 10:01 net -> net:[4026532912]
lrwx------ 1 root root 0 Apr  1 10:01 pid -> pid:[4026532913]
lrwx------ 1 root root 0 Apr  1 10:01 uts -> uts:[4026532914]
lrwx------ 1 root root 0 Apr  1 10:01 user -> user:[4026532915]

# Compare to the host's namespaces:
$ ls -l /proc/self/ns/
lrwx------ 1 root root 0 Apr  1 10:02 pid -> pid:[4026531836]   # Different inode
lrwx------ 1 root root 0 Apr  1 10:02 net -> net:[4026531956]   # Different inode
lrwx------ 1 root root 0 Apr  1 10:02 mnt -> mnt:[4026531840]   # Different inode
...

# The inode numbers prove the namespaces are separate.

# You can "enter" a container's namespace and inspect it from the host:
$ sudo nsenter -t 12345 -a ps aux
PID   USER     TIME  COMMAND
1     root     0:00  sleep 1000
...
# (Same view as inside the container — nsenter temporarily joins the namespace)
```

**GOTCHA**

> **⚠ GOTCHA:**
> - PID namespace confusion: Inside the container, `echo $$` returns `1` (or low numbers). But from the host, `ps` shows the real PID. The two are not contradictory — they're just views in different namespaces. This frequently confuses developers when they `docker exec` and see a different PID than inside the container's `ps`.
> - NET namespace gotcha: Two containers can bind `:8080` because they each have isolated network stacks. But if you expose one to the host (e.g., `-p 8080:8080`), the host's network layer (NAT) makes that container's port reachable from outside. The container still thinks it owns `:8080` exclusively.
> - MNT namespace and `/proc`: When you `mount --bind` something in a container, it only affects that container's namespace. The host does not see the mount. But `/proc` inside a container must reflect the container's PID namespace, not the host's — this requires special handling and is why containers have their own `/proc` mount.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Namespaces are the kernel's fragmentation of global state — imagine a factory with shared machinery (kernel) but private break rooms (namespaces). Each container's process group lives in its own set of namespaces (PID, NET, MNT, IPC, UTS, USER), giving it a completely isolated view of processes, network, filesystem, and user IDs — while all containers rely on the same kernel underneath. When you run a container, the kernel assigns it to new namespace instances via `clone()`.

---

## 1.4 cgroups (Resource Management): CPU, Memory, I/O Limits

**The Analogy**

Imagine a shared apartment building where each tenant has a "utility budget" — they can use electricity and water, but there's a cap per tenant. If Tenant A runs a hair dryer continuously, they don't starve Tenant B of power; the circuit breaker just throttles Tenant A's draw. cgroups (control groups) work the same way: they cap the resources a process (or group of processes) can consume — CPU time, memory, disk I/O, network bandwidth. Without cgroups, a single buggy or malicious app could consume all RAM or spin all CPU cores, crashing the entire system and all other containers on it.

**The Why**

Namespaces solve the *isolation* problem: "I can't see your processes, files, or network." But isolation without limits is not enough. A container could still fork a thousand processes that collectively consume all available RAM, causing an out-of-memory killer (OOMkill) that terminates unrelated containers or the host itself. cgroups solve the *resource control* problem: they allow the kernel to track and limit memory, CPU, disk I/O, network bandwidth, and core counts *per process group*. This is what makes multi-tenant container deployments safe — you can guarantee that "Tenant A's containers will never exceed 4GB of RAM or use more than 2 CPU cores," and the kernel enforces it in hardware.

**The What**

cgroups (control groups) are a Linux kernel feature that organizes processes into hierarchical groups and has resource limits and accounting per group. When you `docker run`, Docker creates a cgroup hierarchy:

```
Host cgroup hierarchy:
├── /
│   ├── /docker/
│   │   ├── /docker/container-1-id/
│   │   │   ├── tasks (process list)
│   │   │   ├── memory.limit_in_bytes = 1024M
│   │   │   ├── cpu.shares = 1024
│   │   │   ├── cpuset.cpus = 0-1 (cores assigned)
│   │   │   └── blkio.* (disk I/O limits)
│   │   └── /docker/container-2-id/
│   │       ├── tasks (process list)
│   │       ├── memory.limit_in_bytes = 2048M
│   │       └── ...
│   └── /user.slice/ (user processes, separate limits)
```

Each cgroup has "controllers" (subsystems) that enforce limits:

- **memory**: Limits RAM usage. Can set hard limits (`memory.limit_in_bytes`), soft limits, and swap.
- **cpu** / **cpuacct**: Limits CPU time. Can set shares (relative weight) or a hard quota (max % of CPU time per period).
- **cpuset**: Pins processes to specific CPU cores.
- **blkio**: Limits disk I/O throughput (bytes per second) and IOPs.
- **pids**: Limits the number of processes in the group (prevents fork bombs).
- **net_cls / net_prio**: Tags network packets with class/priority for QoS.
- **devices**: Allows or denies access to specific block/char devices.
- **freezer**: Suspends/resumes all processes in the group.

**The How**

When you run a container with resource limits:

```bash
$ docker run --memory 512M --cpus 1.5 --name limited-app myapp
```

Docker translates this into cgroup limits:

```bash
# Docker writes to the cgroup filesystem (usually mounted at /sys/fs/cgroup):

# Find the container's cgroup path
$ docker inspect limited-app | grep Id | head -1
"Id": "a1b2c3d4e5f6..."

# Check the memory limit
$ cat /sys/fs/cgroup/memory/docker/a1b2c3d4e5f6.../memory.limit_in_bytes
536870912  # 512 * 1024 * 1024 bytes

# Check the CPU limit
$ cat /sys/fs/cgroup/cpu/docker/a1b2c3d4e5f6.../cpu.cfs_quota_us
150000     # 1.5 CPUs = 150% of one core period
$ cat /sys/fs/cgroup/cpu/docker/a1b2c3d4e5f6.../cpu.cfs_period_us
100000     # Standard period: 100ms

# See which processes are in this cgroup
$ cat /sys/fs/cgroup/cpu/docker/a1b2c3d4e5f6.../tasks
12345
12346
12347

# Watch the memory usage in real time
$ watch -n 1 'cat /sys/fs/cgroup/memory/docker/a1b2c3d4e5f6.../memory.usage_in_bytes'
```

If the container tries to exceed its memory limit:

```bash
# Inside the container, a leak or malicious process allocates too much memory
$ docker exec limited-app stress --vm 1 --vm-bytes 1G --vm-hang 0
# Kernel detects the cgroup limit violation
# OOMkill terminates the process (not the container, if more processes exist)
# Memory usage drops back below limit
```

The kernel tracks cgroup usage and enforces limits at allocation time:

```bash
# Continuously monitor a container's resource usage
$ docker stats limited-app
CONTAINER ID  CPU %   MEM USAGE / LIMIT   MEM %
a1b2c3d4e5f6  45.2%   256M / 512M         50%
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Memory ≠ RSS (Resident Set Size)**: cgroup memory limits apply to the working set + page cache. A container can appear to use less than it actually consumes if file caches are not accounted. This has been partly fixed in cgroup v2 with better accounting.
> - **CPU shares vs. CPU quota**: `--cpu-shares` sets *relative weight* (if two containers compete, they split CPU proportionally). `--cpus` sets *hard quota* (max CPU time). They interact confusingly if both are set.
> - **Swap and memory limits**: Setting a memory limit does NOT automatically limit swap. A process can be swapped out, degrading performance. Use `--memory-swap` to limit the total memory + swap, or disable swap in container by setting `--memory-swap` to equal `--memory`.
> - **OOMkill is not gentle**: When a container hits the memory limit, the kernel's OOMkiller chooses a process to terminate. It's not necessarily your app — it could be a critical sidecar. Set `--oom-kill-disable` only on truly essential processes, or use memory soft limits instead of hard limits for graceful degradation.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** cgroups are hierarchical resource partitions enforced by the kernel. When you set `--memory 512M`, Docker writes that limit to a cgroup file in `/sys/fs/cgroup/memory/`. The kernel then tracks allocations for that cgroup and kills processes (OOMkill) if they exceed the limit. Unlike namespaces (which fragment the view of what *exists*), cgroups enforce *how much* each process/group can consume. Together: namespaces isolate, cgroups limit.

---

## 1.5 UnionFS (Storage): OverlayFS, Layers, Copy-on-Write (CoW) Mechanics

**The Analogy**

Imagine a file with page overlays: someone hands you a book (the base layer — the OS libraries), you add sticky notes on top (the app layer — your custom binary), and you add bookmarks (the writer layer — files the app creates at runtime). Each layer is immutable except the top. If you want to "undo" the bookmarks, you just remove them. If you want to spawn a new book from the same template, you use the same base and app layers, then add fresh bookmarks. This is how container images work: immutable base layers (shared by thousands of containers) and a writable layer on top (unique to each running container).

**The Why**

Without union filesystems, each container image would be a complete copy of the filesystem — a 500MB Ubuntu OS duplicated once per running container. Running 100 containers would consume 50GB just for repetition. But most of that is static libraries and binaries that never change. Union filesystems (UnionFS, OverlayFS, AUFS, Btrfs) solve this by stacking layers: read-only base layers (shared by all containers from the same image) and a thin writable layer on top (per-container). When a container writes to a file, the filesystem copies the file from the read-only layer to the writable layer (copy-on-write), so other containers still see the original. This is why container images are so efficient — you can pull a 1GB image once, then spawn 1000 containers that collectively add only 1GB of actual writes (assuming modest I/O).

**The What**

A container image is a **stack of layers**. Each layer is a filesystem snapshot (tar archive) that represents the result of a Dockerfile instruction (`RUN`, `COPY`, `ADD`, `WORKDIR`, etc.). When you build a Dockerfile:

```dockerfile
FROM ubuntu:20.04           # Layer 1: base OS (~130MB)
RUN apt-get install nginx   # Layer 2: nginx binary (~10MB)
COPY app.js /app/           # Layer 3: app code (~1MB)
```

Docker creates three layers:
- **Layer 1** (from ubuntu:20.04): `/bin`, `/lib`, `/usr`, etc.
- **Layer 2** (RUN apt install): changes to `/usr/sbin/nginx`, `/etc/nginx/`, etc.
- **Layer 3** (COPY app.js): new file `/app/app.js`.

When a container starts, Docker does NOT copy all three layers. Instead:

```text
┌─────────────────────────────────────────────────────┐
│ Container Runtime (with OverlayFS)                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌────────────────────┐  Writable Layer (CoW)      │
│  │ Container ID: abc  │  ├─ /var/log/access.log   │
│  │ Size: ~50KB (only  │  ├─ /var/cache/... (new)  │
│  │       what it wrote)  └─ /app/generated.txt     │
│  └──────────────────────────────────────────────┘  │
│                       ↓ (layered, reads fall thru) │
│  ┌────────────────────────────────────────────┐    │
│  │ Layer 3: /app/app.js (immutable, read-only)   │
│  └────────────────────────────────────────────┘    │
│                       ↓ (layered, reads fall thru) │
│  ┌────────────────────────────────────────────┐    │
│  │ Layer 2: /usr/sbin/nginx (immutable)       │    │
│  └────────────────────────────────────────────┘    │
│                       ↓ (layered, reads fall thru) │
│  ┌────────────────────────────────────────────┐    │
│  │ Layer 1: /lib, /bin, /usr (immutable base) │    │
│  └────────────────────────────────────────────┘    │
│                                                     │
│ Total layers: 4 (3 image + 1 writable container)  │
│ Total disk: ~141MB (immutable layers) + ~50KB      │
│ 1000 containers: ~141MB + ~50GB writes              │
│                                                     │
└─────────────────────────────────────────────────────┘
```

The kernel's union filesystem (OverlayFS on modern Linux) makes this stack appear as a single coherent filesystem to the container process.

**The How**

OverlayFS works by maintaining two trees: `lowerdir` (read-only layer or stack of layers) and `upperdir` (writable layer):

```bash
# On the host, after running a container:
$ docker run -d --name myapp myimage

# Docker sets up:
$ ls -la /var/lib/docker/overlay2/

# Each running container has a unique writable layer:
container-writable-layer/
├── diff/              # Actual writable files (CoW copies)
├── work/              # Internal working directory for OverlayFS
└── merged/            # The unified mount point (what the container sees as /)

# The container's root filesystem is a union mount:
$ mount | grep overlay
overlay on /var/lib/docker/overlay2/.../merged type overlay2 (...)
```

When a container reads a file:

```bash
# Inside container: $ cat /bin/ls
# OverlayFS checks:
# 1. Is /bin/ls in upperdir (container's writable layer)? No.
# 2. Checks lowerdir (image layers, bottom-up):
#    - Layer 3: /app/app.js? No.
#    - Layer 2: /usr/sbin/nginx? No.
#    - Layer 1: /bin/ls? Yes! Read from here.
```

When a container **writes** to a file:

```bash
# Inside container: $ echo "log" >> /var/log/app.log
# (Assume /var/log/app.log exists in layer 1, read-only)

# OverlayFS copy-on-write (CoW):
# 1. Check upperdir: Does /var/log/app.log exist there? No.
# 2. File is in lowerdir (readonly). So:
#    - Copy /var/log/app.log from lowerdir to upperdir.
#    - Write to the copy in upperdir.
# 3. Future reads of /var/log/app.log come from upperdir.

# All other containers still read the original from lowerdir.
```

Inspecting layers:

```bash
# See the image's layers
$ docker image inspect myimage
...
"Layers": [
  "sha256:layer1hash...",  # ubuntu:20.04 base
  "sha256:layer2hash...",  # RUN apt install nginx
  "sha256:layer3hash..."   # COPY app.js
]

# See a running container's layer
$ docker inspect myapp
...
"GraphDriver": {
  "Name": "overlay2",
  "Data": {
    "LowerDir": "/var/lib/docker/overlay2/layer1/_/diff:/var/lib/docker/overlay2/layer2/_/diff:/var/lib/docker/overlay2/layer3/_/diff",
    "UpperDir": "/var/lib/docker/overlay2/container-abc/diff",
    "WorkDir": "/var/lib/docker/overlay2/container-abc/work",
    "MergedDir": "/var/lib/docker/overlay2/container-abc/merged"
  }
}

# Check actual size used by container's writable layer
$ docker ps -s
CONTAINER ID  NAMES  SIZE
abc123...     myapp  256M (image) / 50K (writable)
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Deleting a file is not free**: If a container deletes a file from the read-only layer, OverlayFS marks it as deleted in the writable layer (a "whiteout" file). The original data in the image layer is not freed. This is a common gotcha: your container writes 10GB, but 9GB of that is deleted files (whiteouts), and you don't gain the space back. The image's 10GB is still consumed.
> - **Performance penalty on first write**: The first write to a large file is slow (CoW copy). This is why Dockerfiles avoid unnecessary file modifications. If you must modify a 100MB file, do it in the same RUN instruction to avoid storing both versions.
> - **Performance of OverlayFS is not I/O transparent**: OverlayFS adds overhead on every filesystem operation. For write-heavy workloads, a single writable layer can bottleneck. This is why some systems use different storage drivers (Btrfs, aufs, devicemapper). For read-heavy containers (most), it's fine.
> - **Permissions and ownership strangeness**: When a file is CoW-copied from a read-only layer to the writable layer, its ownership/permissions are preserved. But if the container writes to a parent directory for the first time, permission checks can get confusing. This is a known footgun in container security.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Docker images are stacks of immutable layers; each running container has one mutable layer on top (OverlayFS). When you read a file, Linux searches from top (writable layer) down (immutable layers). When you write, it's copy-on-write: the file is copied to the writable layer, then modified. This allows thousands of containers to share base image layers with only tiny writable layers, saving disk space by up to 99%.

---

## 1.6 Image Architecture: Manifests, Configs, and Layer Metadata

**The Analogy**

A container image is like a shipping manifest plus a crate of supplies. The manifest lists what's inside, the weight, who signed it, and which crate it matches. The crate holds the actual layers (libraries, binaries, configs). When you push the image to a registry, you're sending both the manifest (metadata, small) and the crate (layers, large). Another machine pulls the manifest to verify integrity, then pulls only the layers it doesn't already have. The manifest is the contract; the layers are the cargo.

**The Why**

You cannot just send a pile of layers to a registry unsorted. You need metadata: what layers are in this image, in what order, what's the entry point, what environment variables are set, when was it built, who signed it. The manifest and config files serve this purpose. They also enable intelligent pulling: "I already have layers 1 and 2 of ubuntu:20.04, give me only layer 3." They enable image verification (cryptographic signatures) and multi-architecture images (one "image" that contains ARM64 and AMD64 variants, pulling the right one at runtime). Without manifests, Docker would be a glorified tarball distributor.

**The What**

A container image is composed of:

1. **Layers** (immutable filesystems): Tarballs representing the result of each build step.
2. **Image Config** (JSON metadata): Defines entry point, environment variables, working directory, labels, exposed ports, user, and volume mount points.
3. **Manifest** (JSON metadata): Maps layers to the config, specifies architecture/OS, includes cryptographic hashes.

Example structure for an image `myregistry.io/myapp:v1.0`:

```text
Image: myregistry.io/myapp:v1.0

├─ Manifest (manifest.json)
│  ├─ schemaVersion: 2
│  ├─ mediaType: "application/vnd.docker.distribution.manifest.v2+json"
│  ├─ config:
│  │   digest: sha256:abcd1234...  (points to image config below)
│  │   mediaType: "application/vnd.docker.container.image.v1+json"
│  │   size: 7520
│  └─ layers:
│      ├─ Layer 0 (digest: sha256:111aaa..., size: 50MB)
│      ├─ Layer 1 (digest: sha256:222bbb..., size: 10MB)
│      └─ Layer 2 (digest: sha256:333ccc..., size: 5MB)
│
├─ Image Config (JSON)
│  ├─ architecture: "amd64"
│  ├─ os: "linux"
│  ├─ config:
│  │  ├─ Env: ["PATH=/usr/bin:/bin", "VERSION=1.0"]
│  │  ├─ Entrypoint: ["/app/run.sh"]
│  │  ├─ Cmd: ["service", "start"]
│  │  ├─ WorkingDir: "/app"
│  │  ├─ User: "nobody"
│  │  ├─ ExposedPorts: {"8080/tcp": {}}
│  │  ├─ Volumes: {"/data": {}}
│  │  └─ Labels: {"version": "1.0", "maintainer": "team@example.com"}
│  └─ rootfs:
│      ├─ type: "layers"
│      └─ diff_ids: [sha256:layer0-diff, sha256:layer1-diff, ...]
│
├─ Layers (immutable tarballs)
│  ├─ sha256:111aaa... → layer.tar (uncompressed: 150MB, compressed: 50MB)
│  ├─ sha256:222bbb... → layer.tar
│  └─ sha256:333ccc... → layer.tar
```

**The How**

When you `docker run myapp:v1.0`:

```bash
# 1. Docker client requests the image
$ docker run myapp:v1.0

# 2. Docker daemon queries the registry for the image manifest
#    (The registry stores images in the OCI or Docker v2 format)
GET /v2/myapp/manifests/v1.0
# Returns:
{
  "schemaVersion": 2,
  "config": {
    "digest": "sha256:abcd1234...",
    "mediaType": "application/vnd.docker.container.image.v1+json",
    "size": 7520
  },
  "layers": [
    {
      "digest": "sha256:111aaa...",
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "size": 50000000
    },
    ...
  ]
}

# 3. Docker daemon downloads the image config
GET /v2/myapp/blobs/sha256:abcd1234...
# Returns config JSON

# 4. Docker daemon downloads each layer
GET /v2/myapp/blobs/sha256:111aaa...
GET /v2/myapp/blobs/sha256:222bbb...
GET /v2/myapp/blobs/sha256:333ccc...

# 5. Layers are stored in /var/lib/docker/image/overlay2/layerdb/sha256/
# 6. A union OverlayFS mount is created combining all layers
# 7. Container is spawned with that merged root filesystem
```

Inspecting the manifest and config locally:

```bash
# View the image's config
$ docker inspect myapp:v1.0 --format='{{json .}}'
{
  "Id": "sha256:abcd1234...",
  "Containers": 123,
  "Size": 65000000,     # Total compressed size of all layers
  "VirtualSize": 150000000,  # Total decompressed size
  "Config": {
    "Env": ["PATH=/usr/bin:/bin", "VERSION=1.0"],
    "Entrypoint": ["/app/run.sh"],
    "Cmd": ["service", "start"],
    "WorkingDir": "/app",
    "User": "nobody"
  }
}

# View raw manifest using crane (or registry API)
$ crane config myapp:v1.0
{
  "architecture": "amd64",
  "os": "linux",
  "config": {...},
  "rootfs": { "diff_ids": [...], "type": "layers" }
}

# View layer hashes
$ docker image inspect myapp:v1.0 | grep -A 10 '"Layers"'
"Layers": [
  "sha256:111aaa...",
  "sha256:222bbb...",
  "sha256:333ccc..."
]
```

Multi-architecture images (manifests of manifests):

```bash
# When you push myapp:v1.0 from both AMD64 and ARM64 builds
# The registry creates a "manifest list" that maps architecture → specific manifest

# User does: docker run myapp:v1.0 (on an ARM64 machine)
# 1. Registry returns the manifest list
# 2. Docker client looks up the ARM64 entry
# 3. Pulls the ARM64-specific manifest and its layers
# (All transparent to the user!)

$ docker buildx build --platform linux/amd64,linux/arm64 -t myapp:v1.0 --push .
# Creates two images (one per platform) and a manifest list pointing to both
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Config immutability vs. container mutability**: The image's config (env vars, entrypoint, user) is immutable. But a running container can override these: `docker run -e FOO=bar` or `docker run --entrypoint /bin/sh`. The container's *layers* are mutable (writable layer), but the image's config is not. This confuses people: they expect changing a config in a running container to persist in the image — it doesn't.
> - **Manifest digest != Layer digest != Config digest**: Each is a separate hash. The image ID (shown in `docker images`) is the hash of the config, not the manifest. The manifest references the config. The config references layer diff_ids. If you push the same layers but with different metadata, you get a different image ID.
> - **Platform mismatches at runtime**: If your image is built for `linux/amd64` but you try to run it on `linux/arm64`, Docker will fail (unless you used buildx to build multi-arch). The manifest is architecture-specific; you must build for each platform or use qemu emulation (slow).

**Mental Model Summary**

> **🧠 MENTAL MODEL:** A container image is a manifest (metadata + layer references) + a config (entry point, env vars, user, etc.) + immutable layers (filesystem snapshots). The manifest and config are tiny JSON files; the layers are tarballs. Registries store and distribute these separately, pulling only what's needed. The config is image-wide and immutable; a running container's writable layer is separate and can diverge arbitrarily from the image config.

---

## Part 1 Summary: The Foundations

We've now covered the Linux primitives that make containers possible:

- **Kernel (Chapter 1.2)**: The shared ring-0 firmware all containers depend on.
- **Namespaces (Chapter 1.3)**: Isolation by fragmenting the kernel's process tree, network, filesystem, hostnames, IPC, and user mappings.
- **cgroups (Chapter 1.4)**: Resource limits on memory, CPU, I/O, and process count to prevent one container from starving others.
- **UnionFS (Chapter 1.5 - 1.6)**: Layered, copy-on-write filesystems that allow efficient image distribution and per-container writable state.

**Together**, these four primitives compose the "container": a process namespace running inside a resource-limited cgroup on top of a union filesystem, all sharing the host kernel.

**Key Takeaway**: Containers are *not* lightweight VMs. They are processes with specialized kernel features (namespaces, cgroups) plus a filesystem abstraction layer (UnionFS/OverlayFS). This is why they are 10–100× lighter than VMs and why a single host can run thousands of containers. But it also explains the limitations: they share the kernel (so a kernel exploit affects all), they are not fully isolated (advanced attacks can break out), and writing to the writable layer has copy-on-write performance costs.

In **Part 2: The Engine**, we'll step up one level of abstraction: instead of kernel primitives, we'll explore the *software* that manages containers — the Docker daemon, containerd, runc, and the flow of a single `docker run` command from CLI to kernel.

---

# Part 2: The Engine (Architecture)

## 2.1 The Docker Daemon (dockerd): The API Server

**The Analogy**

Imagine a chef's kitchen where the head chef (Docker daemon) takes orders from waiters (the CLI) or through a phone system (the REST API). The chef doesn't cook. Instead, they manage sous chefs (containerd), assign them tasks, track what's cooking, and report back. The chef also manages ingredients (images), inventory (volumes), and the hot line (networking). You never interact directly with the sous chefs — you talk to the head chef, who orchestrates everything.

**The Why**

Docker is not a single monolithic program. It is a client-server architecture. The `docker` CLI you use is just a thin client that connects to a daemon (`dockerd`) — a long-running background service. This separation exists because:

1. **Privilege separation**: `dockerd` needs root to create namespaces and cgroups. The CLI can run as a regular user.
2. **State management**: Containers, images, networks, and volumes are stored centrally. A daemon ensures this state is consistent and queryable.
3. **Multi-user**: Multiple users (or remote machines) can connect to a single daemon and share images and storage.
4. **Delegation**: The daemon can offload runtime operations to specialized tools (containerd, runc) and focus on orchestration.

Without a daemon architecture, every `docker` command would need to do all the heavy lifting in-process, and managing shared state would be a nightmare.

**The What**

The Docker daemon (`dockerd`) is a REST API server that:

1. **Listens** on a Unix socket (default: `/var/run/docker.sock`) or a TCP port (usually 2375 for unencrypted, 2376 for TLS).
2. **Manages images**: Pulls, builds, stores, tags, and deletes images.
3. **Manages containers**: Creates, starts, stops, inspects, executes commands in containers.
4. **Manages networks**: Creates bridges, overlays, and manages DNS and service discovery.
5. **Manages volumes**: Creates and mounts persistent storage.
6. **Delegates runtime**: Offloads actual container execution to containerd.

The daemon exposes the Docker API, which the CLI consumes via HTTP/REST.

Architecture overview:

```text
┌─────────────┐       ┌──────────────────────────────┐
│ docker CLI  │       │ Kubernetes, Docker Compose   │
│ (libray?)   │       │ Other Docker API clients      │
└──────┬──────┘       └──────────────────┬───────────┘
       │                                 │
       │ HTTP/REST (unix socket)         │
       └────┬─────────────────────────────┘
            │
   ┌────────▼────────────────────────────────┐
   │  dockerd (Docker Daemon, runs as root)  │
   │                                         │
   │ ┌─────────────────────────────────────┐ │
   │ │ API Handler (image, container, etc) │ │
   │ │ State Manager (images, containers)  │ │
   │ │ Network Manager (bridges, NAT)      │ │
   │ │ Volume Manager (storage drivers)    │ │
   │ └─────────────────────────────────────┘ │
   │                    │                     │
   │ Delegates to:      │                     │
   │ ┌─────────────────────────────────────┐ │
   │ │ containerd (container lifecycle)    │ │
   │ │ (manages images, creates containers)│ │
   │ └─────────────────────────────────────┘ │
   │                    │                     │
   └────────────────────┼─────────────────────┘
                        │
   ┌────────────────────▼─────────────────────┐
   │ containerd (separate daemon process)     │
   │                                         │
   │ Manages:                                │
   │ ├─ Container process lifecycle          │
   │ ├─ Image storage & retrieval            │
   │ ├─ Snapshots (OverlayFS)               │
   │ └─ Delegates runtime to runc            │
   │                    │                     │
   └────────────────────┼─────────────────────┘
                        │
   ┌────────────────────▼─────────────────────┐
   │ runc (OCI container runtime)             │
   │                                         │
   │ Finally executes: clone(), mount(),     │
   │ execve() syscalls. Brings up namespaces,│
   │ cgroups. Spawns the actual process.     │
   │                                         │
   │ (runs briefly for each container start) │
   └─────────────────────────────────────────┘
```

**The How**

When you run `docker run -d nginx`:

```bash
# 1. Docker CLI (on your machine) connects to dockerd's socket
$ docker run -d nginx

# 2. CLI constructs JSON and sends HTTP request:
POST /containers/create HTTP/1.1
Content-Type: application/json

{
  "Image": "nginx:latest",
  "Tty": false,
  "OpenStdin": false,
  "Cmd": null,
  "Entrypoint": ["/bin/sh", "-c", "#(nop) CMD [\"nginx\", \"-g\", \"daemon off;\"]"],
  "Hostname": "a1b2c3d4",
  "Env": ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin", ...],
  "WorkingDir": "/",
  "User": "root"
}

# 3. dockerd receives request, validates, and calls containerd:
# Pseudo-code:
container = containerd.CreateContainer(
    id="a1b2c3d4e5f6",
    image="nginx:latest",
    rootfs="/var/lib/docker/overlay2/abc123/merged",
    process={cmd: ["nginx", "-g", "daemon off;"]},
    cgroups_limits={memory: "0", cpus: "0"}  // defaults: unlimited
)

# 4. containerd creates container and calls runc:
runc.CreateContainer(
    id="a1b2c3d4e5f6",
    bundle="/run/containerd/runc/a1b2c3d4e5f6"
)

# 5. runc executes the syscalls (fork, clone, mount, setns, etc.)

# 6. Container PID is returned all the way back to the CLI
"Warnings": null,
"Id": "a1b2c3d4e5f6..."

# 7. dockerd keeps the container state and returns to CLI
$ docker ps
CONTAINER ID  IMAGE  NAMES
a1b2c3d4e5f6  nginx  ...
```

You can interact with the daemon directly via its socket:

```bash
# Send HTTP request directly to daemon socket
$ curl --unix-socket /var/run/docker.sock http://localhost/v1.40/info
{
  "Containers": 5,
  "ContainersRunning": 3,
  "Images": 42,
  "MemoryLimit": true,
  "CpuCfsPeriod": true,
  ...
}

# List containers
$ curl --unix-socket /var/run/docker.sock http://localhost/v1.40/containers/json
[
  {
    "Id": "a1b2c3d4e5f6...",
    "Names": ["/nginx"],
    "Image": "nginx:latest",
    "ImageID": "sha256:...",
    "State": "running",
    "Status": "Up 2 hours",
    ...
  }
]
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **dockerd is a hotspot**: All container operations go through the single daemon. If `dockerd` is slow or crashes, you cannot start/stop containers (though running containers keep running — they are not killed). A runaway container cannot crash the daemon itself (it's a separate process in containerd), but a bug in the daemon affects orchestration.
> - **Socket permissions**: By default, `/var/run/docker.sock` is owned by root and readable by the `docker` group. Anyone in the `docker` group can effectively become root (they can mount the host filesystem into a container). This is a known security gotcha.
> - **Version conflicts**: The Docker daemon has a versioned API (e.g., v1.40, v1.41). If your CLI version is newer than the daemon, some commands may not work. You cannot downgrade the CLI once a daemon has been upgraded.
> - **Daemon restart loses in-flight state**: If `dockerd` crashes, all running containers keep running (they're managed by containerd/runc). But the daemon loses track of them temporarily until it re-scans and reattaches to the processes. During this time, `docker ps` returns nothing.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** The Docker daemon is a stateful REST API server that orchestrates container lifecycle. It listens on a Unix socket or TCP port and accepts commands from CLI clients. It does NOT actually run containers—it delegates to containerd. The daemon's job is to manage images, state, networking, and storage; containerd and runc handle the runtime.

---

## 2.2 containerd: The Industry-Standard Container Runtime

**The Analogy**

If `dockerd` is a hotel concierge (manages guests, bookings, amenities), then `containerd` is the housekeeping manager (manages rooms, linens, cleaning). The concierge tells housekeeping "I need a new room for Guest X," and housekeeping handles the details: preparing the room, stocking it, and later cleaning it. The concierge doesn't directly touch the rooms — housekeeping does all the work. Kubernetes uses the same housekeeping manager (containerd) but with a different concierge (kubelet instead of dockerd).

**The Why**

Originally, Docker was monolithic: `dockerd` did everything — API, image storage, container lifecycle, runtime. This was fine for a single-machine use case, but Kubernetes wanted to use Docker's runtime without Docker's daemon. So Docker refactored: they extracted containerd (image management + container lifecycle) as a separate, focused daemon. Now:

- **Docker** uses `dockerd` (API) + `containerd` (runtime) + `runc` (actual executor).
- **Kubernetes** uses `kubelet` (API equivalent) + `containerd` (runtime) + `runc` (actual executor).

This separation is why containerd is now the industry standard — it's decoupled from Docker, maintained by the OCI (Open Container Initiative), and is also used by Kubernetes, Podman, and many other tools.

**The What**

`containerd` is a container runtime daemon that manages:

1. **Container Lifecycle**: Creating, starting, pausing, stopping, and deleting containers.
2. **Image Management**: Pulling images from registries, decompressing layers, storing them locally.
3. **Snapshots**: Managing the union filesystem mounts (OverlayFS in most cases).
4. **Tasks (Processes)**: Spawning and monitoring individual processes inside containers (runc).

Unlike `dockerd`, containerd has no REST API (or a very limited one). It exposes a gRPC API primarily consumed by Docker and Kubernetes. containerd is designed to be lightweight and focused.

containerd's architecture:

```text
┌──────────────────────────table─────────────────────────┐
│ containerd (daemon process, usually runs as root)       │
│                                                        │
│ ┌──────────────────────────────────────────────────┐  │
│ │ Services:                                        │  │
│ │ ├─ Image Service (pull, verify, decompress)     │  │
│ │ ├─ Container Service (create, inspect)          │  │
│ │ ├─ Task Service (start, pause, delete tasks)    │  │
│ │ ├─ Snapshot Service (OverlayFS mounts)          │  │
│ │ └─ Metadata Store (RocksDB)                     │  │
│ └────────────────────┬─────────────────────────────┘  │
│                      │                                │
│ ┌────────────────────▼─────────────────────────────┐  │
│ │ shim processes (one per container)              │  │
│ │ ├─ Container 1 shim                             │  │
│ │ ├─ Container 2 shim                             │  │
│ │ └─ Container N shim                             │  │
│ │                                                 │  │
│ │ Each shim:                                      │  │
│ │ • Spawns runc to create the container           │  │
│ │ • Monitors the container's main process        │  │
│ │ • Keeps container alive even if containerd dies │  │
│ └──────────────────────────────────────────────────┘  │
│                                                        │
└────────────────────────────────────────────────────────┘
             │
             │ (delegates runtime)
             ▼
   ┌──────────────────────┐
   │ runc (per container) │
   │ Creates and abandons │
   │ the container.       │
   └──────────────────────┘
```

**The How**

When `dockerd` wants to create a container, it calls containerd:

```bash
# dockerd (via gRPC):
containerd.Create(
    container_id="a1b2c3d4e5f6",
    image="sha256:nginx-digest",
    rootfs="/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/123",
    spec={...runtime spec in OCI format...}
)

# containerd:
# 1. Checks if image is pulled; if not, pulls it from registry
# 2. Creates a snapshot (OverlayFS mount with CoW layer)
# 3. Spawns a shim process (containerd-shim-runc-v2)
# 4. Shim calls runc exec-bundle to start the container
# 5. runc forks, clone()s with namespaces, setups cgroups, execve()
# 6. runc exits; shim monitors the container process
# 7. Returns container PID back to containerd, then to dockerd

# containerd stores metadata (state, snapshots, etc.) in RocksDB
/var/lib/containerd/
├── io.containerd.snapshotter.v1.overlayfs/
│   ├── snapshots/
│   │   ├── 1/  (image layer 1)
│   │   ├── 2/  (image layer 2)
│   │   └── 123/  (container writable snapshot)
├── io.containerd.grpc.v1.containers/
│   └── a1b2c3d4e5f6/  (container metadata)
└── io.containerd.grpc.v1.tasks/
    └── a1b2c3d4e5f6/  (task state)
```

Interacting with containerd directly (bypassing Docker):

```bash
# ctr is the containerd CLI (like "docker" but for containerd)
$ ctr image pull docker.io/library/nginx:latest
# Pulls nginx image into containerd's local store

$ ctr container create docker.io/library/nginx:latest myapp
# Creates a container named "myapp"

$ ctr task start myapp
# Starts the container (spawns runc, which spawns the nginx process)

$ ctr task list
TASK    PID      STATUS
myapp   12345    RUNNING

# Even if containerd crashes, the shim keeps the container alive
# (The shim is orphaned but still monitoring the process)
```

Key insight: **containerd has no concept of "Stopped" containers** (like Docker does). Once you delete the task, the container is gone. Docker adds state management on top of containerd.

**GOTCHA**

> **⚠ GOTCHA:**
> - **Orphaned shims on containerd crash**: If `containerd` unexpectedly crashes, shim processes are orphaned but keep the containers alive. When containerd restarts, it re-scans and attaches to the orphaned shims. During the gap, the containers are invisible to tools. This is rare but has bitten operators.
> - **OverlayFS snapshots are refcounted**: Pulling the same image twice doesn't duplicates layers—containerd snapshots are shared. But the refcount is fragile; if you're not careful in cleanup, snapshots can leak.
> - **OCI Bundle differences**: containerd expects an OCI runtime spec bundle, not Docker's format. The spec includes mount points, environment variables, etc. Subtle differences can cause containers to fail to start.
> - **No API versioning on the wire**: containerd's gRPC API changes without backward compatibility guarantees (unlike Docker's REST API with versioning). If you're using containerd directly, version mismatches are more dangerous.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** containerd is a focused, industry-standard daemon that handles image storage, snapshots (OverlayFS), and container lifecycle. It doesn't have its own REST API—it works via gRPC, consumed by Docker (dockerd) and Kubernetes (kubelet). When you start a container, containerd creates a snapshot, spawns a shim process, and the shim calls runc. The shim runs independently—if containerd crashes, the containers keep running via the orphaned shims.

---

## 2.3 runc: The Low-Level OCI Runtime Executing the Process

**The Analogy**

If containerd is the housekeeping manager, then `runc` is a temporary worker who arrives with a blueprint, sets up the room according to spec (walls = namespaces, furniture = cgroups, utilities = mounts), and then leaves. The worker doesn't stick around. The housekeeping manager (containerd) keeps the shim in charge of the room for the duration of the guest's stay. The worker (runc) is ephemeral — it does the setup and walks away.

**The Why**

By design, the low-level container execution (forking, namespacing, mounting) is complex and error-prone. Docker and containerd wanted to decouple this complexity from their daemons. Enter the OCI (Open Container Initiative): a specification for container formats and runtimes. `runc` is OCI's reference implementation—a lightweight, single-purpose tool that takes an OCI bundle (a directory with a spec.json and a rootfs/) and creates a container. Nothing more.

This design allows:

1. **Upgrading runtime without restarting daemon**: You can upgrade runc, and new containers will use the new version. Old containers keep using their old shim/runc version.
2. **Alternative runtimes**: Others can implement the OCI spec. Kata Containers (lightweight VMs), gVisor (sandboxed), crun (Rust implementation), Firecracker (serverless) — all are OCI-compatible.
3. **Simplicity**: runc is ~100KB, focused, and doesn't need to know about Docker or Kubernetes. Less code = fewer bugs.

**The What**

`runc` is a command-line tool (not a daemon) that:

1. Takes an OCI bundle as input (directory with `config.json` + `rootfs/`).
2. Reads the config to learn what process to run, what namespaces/cgroups to set up.
3. Calls `clone()` with the appropriate namespace flags.
4. Sets cgroup limits.
5. Mounts the root filesystem.
6. Drops capabilities and switches user.
7. Calls `execve()` to start the actual process.
8. Exits (does not daemonize).

OCI Bundle structure:

```text
bundle/
├── config.json     (OCI Runtime Spec: container metadata)
├── rootfs/         (the container's root filesystem)
│   ├── bin/
│   ├── lib/
│   ├── usr/
│   └── ...
└── OPTIONAL: State files (used internally by runc)

# config.json example:
{
  "ociVersion": "1.0.0",
  "process": {
    "terminal": false,
    "user": {"uid": 0, "gid": 0},
    "args": ["nginx", "-g", "daemon off;"],
    "env": ["PATH=/usr/bin:/bin", "VERSION=1.0"],
    "cwd": "/"
  },
  "root": {
    "path": "rootfs",
    "readonly": false
  },
  "hostname": "mycontainer",
  "mounts": [
    {"destination": "/proc", "type": "proc", "source": "proc"},
    {"destination": "/sys", "type": "sysfs", "source": "sys"},
    ...
  ],
  "linux": {
    "namespaces": [
      {"type": "pid"},
      {"type": "network"},
      {"type": "mount"},
      {"type": "ipc"},
      {"type": "uts"},
      {"type": "cgroup"}
    ],
    "resources": {
      "memory": {"limit": 536870912},  # 512MB
      "cpu": {"quota": 150000, "period": 100000}  # 1.5 CPUs
    },
    "maskedPaths": [...],
    "readonlyPaths": [...]
  }
}
```

**The How**

When containerd's shim calls runc:

```bash
# Shim (containerd-shim-runc-v2) invokes:
$ runc --root /run/runc --log /dev/null create \
    --bundle /path/to/bundle \
    a1b2c3d4e5f6

# runc checks for config.json in /path/to/bundle
# Reads it, validates against OCI spec
# Executes:
#  1. clone(CLONE_NEWPID | CLONE_NEWNET | ... | SIGCHLD)
#  2. setns() to enter each namespace
#  3. setgid() / setuid() to switch user
#  4. setcaps() to drop unnecessary Linux capabilities
#  5. chroot() / pivot_root() to switch to bundle's rootfs
#  6. mount() to set up /proc, /sys, etc.
#  7. execve(args[0], args, ...) to start the process
#  8. exit(0) — runc is done, the shim is now the parent

# In the shim's console:
$ runc run mycontainer  # (or "runc exec" to run a second process)
# Container starts, process runs
# Shim waits on the process
# When container process exits, shim cleans up
```

You can use runc directly (for testing or educational purposes):

```bash
# Create a simple bundle (for educational purposes)
$ mkdir -p bundle/rootfs
$ docker export $(docker create alpine:latest) | tar -C bundle/rootfs -xf -
# (Extracts alpine's filesystem into bundle/rootfs)

# Create config.json (can use `runc spec` to generate a template)
$ cd bundle && runc spec

# Create the container (prepare it, but don't start)
$ runc create test-container

# Start the container
$ runc start test-container
/ # (now inside the container)

# Inspect running container
$ runc list
ID                                                  PID         STATUS      BUNDLE
test-container                                      12345       running     /path/bundle

# Execute another process in the container
$ runc exec test-container ps aux

# Stop and delete
$ runc kill test-container SIGTERM
$ runc delete test-container
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **runc is not idempotent**: If you call `runc create` twice with the same container ID, it fails (container already exists). You must `runc delete` first. This is why shim is necessary — it remembers the container state.
> - **Rootfs permissions and capabilities**: runc does NOT validate that the rootfs is safe. A process running with CAP_SYS_ADMIN can `mount` things from inside the container and potentially break out. The config.json can drop capabilities, but it's a tooling responsibility, not enforced by runc.
> - **No daemon = no recovery**: If runc crashes mid-setup (e.g., OOM during clone()), the namespace is half-created and orphaned. The shim is responsible for cleanup, but if the shim also crashes, you're stuck with orphaned namespaces. This is rare but can happen under extreme memory pressure.
> - **init process PID 1 gotcha**: runc spawns the process with PID 1 inside the namespace. If this process doesn't reap zombie children (orphaned processes), they linger. This is why `docker run --init` exists (it adds a tiny init supervisor).

**Mental Model Summary**

> **🧠 MENTAL MODEL:** `runc` is a stateless CLI tool that takes an OCI bundle and executes the container setup (fork, namespaces, cgroups, mounts, capabilities) and then exits. It does NOT keep the container alive—the container's process runs independently, and a parent process (the shim) monitors it. This is why runc is so small and focused: just bootstrap, then get out of the way.

---

## 2.4 containerd-shim: Keeping Containers Alive Without the Daemon

**The Analogy**

Imagine you call a taxi service (containerd) to request a cab. The dispatcher tells a driver (the shim) to pick you up. The driver waits with you in the taxi (the container). If the taxi service office burns down, the driver is still with you, still driving. The driver is your persistent liaison to the world outside the taxi.

**The Why**

runc is stateless and ephemeral. Once it sets up the container and calls `execve()`, it exits. But someone needs to:

1. **Daemonize** the container (keep it running in the background).
2. **Monitor** the main process (if it dies, decide what to do).
3. **Report status** back to containerd/Docker.
4. **Handle signals** (SIGTERM → gracefully stop, SIGKILL → forcefully kill).
5. **Survive daemon crash** (if containerd restarts, the shim stays alive and re-attaches).

This is the shim's job. For each running container, there's a **containerd-shim** process (one per container).

**The What**

The containerd-shim is a lightweight process that:

1. **Spawns runc** to set up and start the container.
2. **Monitors the container's main process** (via `wait4()` or eventfd).
3. **Stores container state** (PID, exit code, etc.).
4. **Communicates** with containerd via a socket.
5. **Survives** containerd crashes (it's a separate process).
6. **Exits** only when the container is explicitly deleted (after cleanup).

Process tree:

```text
init (PID 1)
├─ systemd / upstart / other init system
│  ├─ containerd (daemon, gRPC server)
│  │  └─ # containerd does NOT fork children directly
│  │
│  ├─ containerd-shim (PID 12345, one per container)
│  │  ├─ nginx (PID 12346, the actual app)
│  │  └─ (shim monitors nginx, collects exit code)
│  │
│  └─ containerd-shim (PID 54321, another container)
│     ├─ postgres (PID 54322, another app)
│     └─ (shim monitors postgres)
```

When containerd asks runc to start a container, it actually does:

```bash
# containerd internally:
$ fork()
# Parent (containerd) immediately returns to accept new requests

# Child process (becomes shim):
$ execve("containerd-shim-runc-v2", [
    "containerd-shim-runc-v2",
    "-namespace", "moby",
    "-id", "a1b2c3d4e5f6",
    "-address", "/run/containerd/containerd.sock",
    "/path/to/bundle"
])

# Shim now:
# 1. Calls runc create / runc start
# 2. Waits on the container's main process
# 3. Listens on a socket for containerd commands (pause, kill, etc.)
# 4. If containerd goes down, shim keeps running
# 5. When children exit, shim collects their exit codes
```

Inspecting shim processes:

```bash
# Running a container
$ docker run -d ubuntu:20.04 sleep 1000

# Check running processes on the host
$ ps aux | grep -E 'containerd|runc|nginx'
root     1234  containerd                    # The daemon
root     5678  containerd-shim-runc-v2       # Shim for container 1
root     5679  sleep 1000                    # The app inside container

# Each shim has a socket it listens on
$ ls /run/containerd/a1b2c3d4e5f6/
shim.sock   # The shim's communication endpoint
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Orphaned shims are invisible**: If containerd crashes, the shim becomes orphaned but keeps running. Its parent becomes `init` (PID 1). When containerd restarts, it rescans and re-attaches. During the gap, `docker ps` is blind, but the container is actually alive. This is a known gotcha in production: containers "disappear" when the daemon restarts.
> - **Shim resource leaks**: Each shim is a separate process consuming ~2-5MB of memory. If you create 10,000 containers, you'll have 10,000 orphaned shims consuming GBs of memory even if containerd is down. This has bitten large deployments.
> - **Zombie shims from runc crashes**: If runc crashes during container creation, the shim is half-initialized and orphaned. Cleaning it up requires manual `kill -9` of the shim PID. This is rare but possible under extreme resource pressure.
> - **Signal handling complexity**: Signals sent to the shim must be forwarded to the container process. If the shim doesn't handle signals correctly, a container cannot be gracefully stopped — only killed.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** The shim is a lightweight "babysitter" process: one per running container. When the container starts, runc exits, and the shim takes over—monitoring the process, reporting status, and handling signals. If containerd crashes, the shim is orphaned but keeps the container alive. When containerd restarts, it finds and re-attaches to the orphaned shims.

---

## 2.5 The Complete Flow of `docker run nginx`: From CLI to Kernel

**What We've Learned**

We've now met all the players:
- **dockerd**: The orchestrator (manages images, state, networks).
- **containerd**: The runtime (manages snapshots and container lifecycle).
- **runc**: The executor (sets up namespaces, cgroups, mounts).
- **shim**: The monitor (keeps the container alive, reports status).
- **Kernel primitives**: Namespaces, cgroups, OverlayFS (the actual magic).

Now let's trace a single command all the way from CLI invocation to a running process inside a kernel namespace.

**The Complete Trace**

```bash
$ docker run -d --name web1 --memory 512M -p 8080:80 nginx
```

**Step 1: CLI → dockerd (over Unix socket)**

```
User terminal:
┌─────────────────────────────────────────┐
│ $ docker run -d --name web1 ...         │
│                                         │
│ docker CLI binary:                      │
│ ├─ Parse flags                          │
│ ├─ Connect to /var/run/docker.sock      │
│ └─ Send HTTP POST request               │
└────────────────────┬────────────────────┘
                     │
                     │ HTTP/REST (unix socket)
                     │ POST /containers/create
                     │ { "Image": "nginx", "Memory": 536870912, ... }
                     ▼
   ┌─────────────────────────────────────────┐
   │ dockerd (single process, runs as root)  │
   │ ─────────────────────────────────────── │
   │ API Handler receives request            │
   ├─ Validates image, flags, limits        │
   ├─ Generates container ID: abc123def     │
   └─────────────────────┬───────────────────┘
                         │
```

**Step 2: dockerd → containerd (gRPC)**

```
   dockerd:
   ├─ Create a container structure
   │  └─ ID: abc123def
   │  └─ Image: nginx:latest
   │  └─ Memory limit: 512MB
   │  └─ Ports: 8080→80 (via iptables)
   │
   └─ Call containerd via gRPC
      └─ containerd.CreateContainer(
           id="abc123def",
           image="sha256:nginx-digest-here",
           resources={memory: 536870912, ...},
           ...
         )
          │
          ▼
   ┌──────────────────────────────────────────┐
   │ containerd (separate daemon process)     │
   │ ──────────────────────────────────────── │
   │ CreateContainer handler:                 │
   ├─ Check if image is available locally    │
   │  └─ If not, pull from registry          │
   ├─ Create snapshot (OverlayFS mount)      │
   │  ├─ Lower dirs: image layers            │
   │  └─ Upper dir: writable layer           │
   ├─ Write container metadata to RocksDB    │
   │  └─ State: "created" (not running yet)  │
   └────────────────────┬────────────────────┘
                        │
```

**Step 3: containerd → shim + runc (fork + exec)**

```
   containerd:
   ├─ Build OCI bundle in /var/lib/containerd/bundles/abc123def/
   │  ├─ config.json (OCI Runtime Spec)
   │  │  ├─ Namespaces: pid, net, mnt, ipc, uts, cgroup
   │  │  ├─ Resources: memory limit, CPU quota
   │  │  ├─ Process: ["nginx", "-g", "daemon off;"]
   │  │  ├─ Root fs: /var/lib/containerd/snapshots/123/fs
   │  │  └─ Env: ["PATH=/usr/bin:/bin", ...]
   │  └─ rootfs → OverlayFS snapshot
   │
   ├─ Fork a child process
   │  └─ Child exec's()'s into: containerd-shim-runc-v2
   │
   │     ┌─────────────────────────────────────────┐
   │     │ containerd-shim (new process, PID 5678) │
   │     ├─ Initialize socket for containerd      │
   │     ├─ Call runc create_bundle abc123def     │
   │     │
   │     └─ Shim exits bootstrap, waits for container start
   │
   └─→ containerd.Start(id="abc123def")
      │
      ▼
      Shim receives Start request:
      ├─ Call: runc --root /run/runc start abc123def
      │
      └─ runc (single invocation, exits after setup)
         │
         ├─ Read /var/lib/containerd/bundles/abc123def/config.json
         │
         ├─ Syscall: clone(
         │     CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS |
         │     CLONE_NEWIPC | CLONE_NEWUTS | CLONE_NEWCGROUP |
         │     SIGCHLD, NULL, ...
         │   )
         │  └─ Returns child PID (5679)
         │
         ├─ Child process (PID 5679, new PID namespace):
         │  ├─ setns() into each namespace  # already in them via clone flags
         │  ├─ setgid(0), setuid(0)  # become root in container
         │  ├─ setcap() to drop capabilities
         │  ├─ chroot/pivot_root to /var/lib/containerd/snapshots/123/fs
         │  ├─ mount("-t", "proc", "proc", "/proc")
         │  ├─ mount("-t", "sysfs", "sys", "/sys")
         │  ├─ mount("-t", "devtmpfs", "devtmpfs", "/dev")
         │  ├─ environ: set from config.json
         │  └─ execve("/usr/sbin/nginx", ["-g", "daemon off;"], ...)
         │     ┌─ Now inside container's init namespace
         │     │  BUT: the process is still nginx' at the kernel level
         │     │  BUT: it sees PID 1 (namespace isolation)
         │     │  BUT: it sees only eth0 (NET namespace)
         │     │  BUT: it sees only /proc, /sys mounted (MNT ns)
         │     └─ nginx process starts, binds :80 (port 80 inside container)
         │
         ├─ Parent process (runc, PID still in host namespace):
         │  └─ collect_child_exit_code() (waits on clone's SIGCHLD)
         │  └─ exit(0)  ← runc is done!
         │
         ├─ Shim (PID 5678) now the parent of nginx (PID 5679):
         │  ├─ Listen on shim.sock for containerd commands
         │  ├─ Monitor nginx with wait4()/eventfd
         │  └─ If nginx exits: collect exit code, keep shim alive
         │
         └─ containerd:
            ├─ Record container state: "running"
            ├─ Store container PID: 5679 (but it's really 5679 in host ns)
            └─ Return to dockerd: Container started, PID 5679
```

**Step 4: dockerd updates state & network/NAT**

```
   dockerd:
   ├─ Receive container started confirmation
   ├─ Update state: "running"
   │
   ├─ Setup networking:
   │  ├─ Create veth pair (virtual ethernet cable)
   │  │  └─ vethABC (host side) ↔ eth0 (container side)
   │  ├─ Connect vethABC to docker0 bridge (172.17.0.0/16)
   │  ├─ Assign IP to eth0 inside container: 172.17.0.2
   │  ├─ Setup iptables NAT rules:
   │  │  ├─ -p tcp -m tcp --dport 8080 -j DNAT --to-destination 172.17.0.2:80
   │  │  └─ This makes host :8080 redirect to container :80
   │  └─ Container now reachable at localhost:8080
   │
   ├─ Attach cgroups:
   │  ├─ Create /sys/fs/cgroup/memory/docker/abc123def/
   │  ├─ Write memory.limit_in_bytes = 536870912  (512MB)
   │  ├─ Attach container process 5679 to cgroup
   │  └─ Kernel now enforces limit: nginx can use max 512MB
   │
   └─ Return to CLI: Container started
      └─ docker CLI prints: "abc123def..."
```

**Step 5: What's running now?**

```
On the host (ps aux | head):
PID    PPID   CMD
1      0      /sbin/init
...
1234   1      /usr/bin/containerd
5678   1234   /usr/bin/containerd-shim-runc-v2 abc123def
5679   5678   nginx -g daemon off;

Let's check the container's view:
$ docker exec abc123def ps aux
PID    PPID   CMD
1      0      nginx -g daemon off;
```

Same process (nginx), two views:
- **Host perspective**: PID 5679, child of shim 5678, sees host's filesystems and all processes.
- **Container perspective**: PID 1 (namespace translation), no parent visible, sees only /proc, /sys, /bin, /etc (the snapshot), and /dev (pseudo-devices).

**Step 6: Final picture**

```text
┌─────────────────────── KERNEL (Shared by all) ──────────────────────┐
│                                                                     │
│  Namespaces and cgroups active:                                   │
│  ├─ PID namespace [4026532913]: nginx sees PID 1                  │
│  ├─ NET namespace [4026532912]: nginx sees eth0 on 172.17.0.2     │
│  ├─ MNT namespace [4026532911]: nginx sees /proc, /sys mounted    │
│  ├─ IPC namespace [4026532910]: nginx has isolated SysV IPC       │
│  ├─ UTS namespace [4026532914]: nginx hostname is "abc123def"     │
│  ├─ cgroup [memory, cpu, ...]: nginx limited to 512MB, 0 CPUs     │
│  │
│  Process tree (host view):
│  ├─ sh (your terminal)
│  │  └─ docker run -d ...       ← User typed this
│  │
│  └─ systemd (init)
│     ├─ containerd            ← The container runtime
│     │  └─ ... (no direct children, containerd daemonizes shims)
│     │
│     ├─ containerd-shim (PID 5678)  ← Monitors the container
│     │  └─ nginx (PID 5679)          ← The app (sees PID 1 inside)
│     │
│     └─ runc                  ← Already exited after setup
│
│  OverlayFS in action:
│  /var/lib/containerd/snapshots/123/
│  ├─ (Lower layers: Ubuntu base, nginx binary, etc. — read-only)
│  └─ (Upper layer: writable, `/var/log/nginx/`, `/etc/nginx/conf.d/`, etc.)
│
│  Network in action:
│  ├─ docker0 bridge (172.17.0.1)
│  │  └─ vethABC (host side) ↔ eth0 inside container (172.17.0.2)
│  ├─ iptables rules:
│  │  └─ Host traffic to :8080 → DNAT → container :80
│  │
│  cgroups in action:
│  /sys/fs/cgroup/memory/docker/abc123def/
│  ├─ memory.limit_in_bytes = 536870912
│  ├─ memory.usage_in_bytes = 25165824  (25MB, nginx is using 25MB)
│  └─ tasks: [5679]
│
└─────────────────────────────────────────────────────────────────────┘

From outside: $ curl localhost:8080
→ iptables NAT → 172.17.0.2:80 → nginx inside container
→ Returns HTML
```

**Key Insights from the Complete Flow**

1. **Daemon-based architecture**: The CLI never directly manages containers. It always goes through dockerd → containerd. This allows remote management, multi-user, and state persistence.

2. **Multi-layered responsibility**:
   - **dockerd**: Orchestration, image management, networking, storage.
   - **containerd**: Image storage, snapshots, container lifecycle.
   - **runc**: One-shot setup (fork, namespace, cgroup, mount, exec).
   - **shim**: Long-lived monitor (collects exit codes, reports status).
   - **Kernel**: Actual enforcement (namespaces, cgroups, mounts).

3. **Shim's critical role**: runc cannot stick around (it would be a parent of nginx, blocking signals). The shim is a lightweight bridge between containerd and the actual container process. Without it, containers would die when the daemon restarts.

4. **No single point of failure**: Even if dockerd crashes, the shim keeps the container alive. When dockerd restarts, it queries containerd → containerd queries shims → containers reattach. The container never stops.

5. **Efficient resource sharing**: All containers share the host kernel but have isolated namespaces. Image layers are shared (OverlayFS). Memory/CPU are partitioned (cgroups). This is why containers are 100× lighter than VMs.

---

## Part 2 Summary: The Engine

We've dissected the software architecture of Docker:

- **dockerd (2.1)**: The REST API server that orchestrates. Manages images, state, networking, volumes. Does NOT run containers—delegates to containerd.
- **containerd (2.2)**: The industry-standard container runtime. Manages image storage, snapshots, and container lifecycle. Does not spawn processes directly—uses shim + runc.
- **runc (2.3)**: The OCI runtime executor. Sets up namespaces, cgroups, mounts, and execs the process. Exits immediately after setup.
- **shim (2.4)**: The lightweight babysitter. Monitors the container process, reports status to containerd, and survives daemon crashes.
- **Complete flow (2.5)**: From `docker run` CLI to a process inside a kernel namespace, involving all components in orchestration.

**Key Insight**: Docker is not a monolith. It's a well-designed **composition** of tools:
- REST API (dockerd)
- gRPC daemon (containerd)
- CLI tool (runc)
- Process monitor (shim)
- Kernel features (namespaces, cgroups, OverlayFS)

This separation is why Docker is so flexible and why Kubernetes can use containerd directly.

In **Part 3: Mental Models & Flows**, we'll zoom back out and think about containers as dynamic systems: lifecycle state machines, networking, and storage — not as implementation details, but as concepts you need to reason about and debug.

---

# Part 3: Mental Models & Flows

## 3.1 Container Lifecycle State Machine: Created, Running, Paused, Stopped, Exited

**The Analogy**

A container's life is like a person's schedule. Born (created), awake working (running), napping (paused), asleep at night (stopped), or deceased (exited/deleted). At each state, you can only perform certain actions: you can't call someone who is asleep (paused) — you must wake them first (unpause). You can't wake someone who is dead — you can only remember them or delete the memory.

**The Why**

Containers are not simply "on" or "off." They have distinct states because:

1. **Transient creation**: You might create a container but not start it immediately (e.g., `docker create` for preparation).
2. **Suspension**: You might pause a container (freeze all processes) without stopping it, useful for checkpointing or freeing CPU while keeping memory state.
3. **Graceful shutdown**: You might stop a container (SIGTERM) to allow cleanup, vs. kill it (SIGKILL) for immediate termination.
4. **Post-mortem inspection**: After a container exits, you can still inspect its exit code, logs, and writable layer — so it's not immediately deleted.

Understanding state transitions helps you debug: "Why can't I start my container?" (It's already running or permanently exited with error.)

**The What**

The state machine for a Docker container:

```text
       docker create
            │
            ▼
     ┌───────────────┐         docker start
     │   Created     │◄─────────────────────┐
     │  (not running)│                      │
     └───────┬───────┘         docker restart
             │                       ▲
             │ docker start          │
             │                  docker stop (SIGTERM)
             ▼                       │
     ┌───────────────┐         ┌─────────────┐
     │   Running     │────────►│   Stopped   │
     │  (UID 1+,    │ SIGTERM  │ (no process)│
     │  process PID)│ or crash │             │
     └───────┬───────┘         └─────────────┘
             │                       │
             │ docker pause          │ docker restart
             │                       │
             ▼                       │
     ┌───────────────┐              │
     │   Paused      │              │
     │ (frozen, no   │              │
     │ CPU time)     │              │
     └───────┬───────┘              │
             │                       │
             │ docker unpause       │
             └──────┬────────────────┘
                    │
                    ▼
     ┌───────────────────────────────────┐
     │  Exited or Stopped                │
     │  (writable layer preserved,       │
     │   can still inspect logs,         │
     │   inspect /var/lib/docker/overlay)│
     └───────────┬───────────────────────┘
                 │
                 │ docker rm
                 │
                 ▼
        ┌──────────────────┐
        │ Deleted/Removed  │
        │ (writable layer  │
        │  cleaned up)     │
        └──────────────────┘
```

**The State Definitions**

1. **Created**: Container exists (metadata stored, snapshot created, rootfs ready), but no process is running. Useful for stage-managed startup or inspection before running.

2. **Running**: The container's main process is executing inside its namespace. The shim is monitoring it. It can receive signals, accept `docker exec` commands, and is discoverable via `docker ps`.

3. **Paused**: The container's process(es) are frozen via cgroups `freezer` controller (all receive SIGSTOP). CPU is not allocated. Memory is still reserved. Useful for live migration or checkpointing.

4. **Stopped**: The container's main process has exited (either by receiving SIGTERM → SIGKILL, or by crashing). The shim has collected the exit code. The writable layer is preserved. Metadata is still stored.

5. **Exited**: Synonym for stopped (state name varies by Docker version). The container is not running but is not deleted — you can still `docker logs`, `docker inspect`, `docker start` to restart it.

6. **Deleted/Removed**: The container's metadata, writable layer, and properties are permanently deleted. You cannot `docker start` it again.

**The How: State Transitions**

```bash
# 1. Create without running
$ docker create --name myapp nginx:latest
# State: Created
# Writable layer exists; process does not run yet
$ docker ps -a | grep myapp
CONTAINER ID  STATUS    NAMES
abc123        Created   myapp

# 2. Start the container
$ docker start myapp
# State: Running (transition: Created → Running)
# Shim spawns runc, nginx process starts (PID 1 inside container)
$ docker ps | grep myapp
CONTAINER ID  STATUS           NAMES
abc123        Up 2 seconds     myapp

# 3. Pause the container
$ docker pause myapp
# State: Paused (transition: Running → Paused)
# Kernel cgroups freezer: all processes frozen
$ docker ps | grep myapp
CONTAINER ID  STATUS         NAMES
abc123        Paused         myapp

# 4. Unpause
$ docker unpause myapp
# State: Running (transition: Paused → Running)
# Kernel unfreezes; processes resume where they left off
$ docker ps | grep myapp
CONTAINER ID  STATUS           NAMES
abc123        Up 5 seconds     myapp

# 5. Stop with SIGTERM (graceful)
$ docker stop myapp --time 10
# State: Stopped (transition: Running → Stopped)
# Container receives SIGTERM, has 10 seconds to cleanup
# After 10s, kernel sends SIGKILL if process still running
$ docker ps -a | grep myapp
CONTAINER ID  STATUS                   NAMES
abc123        Exited (137) 2 sec ago   myapp

# 6. Restart the stopped container
$ docker start myapp
# State: Running (transition: Stopped → Running)
# Writable layer is intact; process restarts fresh
$ docker ps | grep myapp
CONTAINER ID  STATUS           NAMES
abc123        Up 1 second      myapp

# 7. Delete the container
$ docker rm myapp
# State: Deleted
# Metadata, writable layer, properties are removed
# You cannot start myapp anymore
$ docker ps -a | grep myapp
(no output)
```

**Exit codes and status**

When a container stops, it has an exit code (stored in metadata):

```bash
# Run a command and exit with code 0 (success)
$ docker run alpine:latest echo "hello"
hello
# Implicit docker rm; container deleted (--rm flag)

# Exit with non-zero
$ docker run --name fail alpine:latest exit 42
# Container exits with code 42
$ docker inspect fail --format='{{.State.ExitCode}}'
42

# SIGKILL (signal 9) terminates a container that ignores SIGTERM
# Exit code is 128 + signal_number = 128 + 9 = 137
$ docker stop --time 0 fail  # Force kill immediately
$ docker inspect fail --format='{{.State.ExitCode}}'
137
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Paused containers are invisible in most tools**: `docker ps` shows paused containers, but many monitoring tools (Prometheus, cAdvisor) might skip them or count them as stopped. If you deploy a pause command by mistake, it's easy to miss.
> - **Stopped containers consume disk space**: A stopped container keeps its writable layer (even if it's gigabytes of logs or temporary data). You must `docker rm` to reclaim. This has caused production storage outages when containers crash repeatedly and are not cleaned up.
> - **SIGTERM grace period confusion**: `docker stop --time N` sends SIGTERM, waits N seconds, then SIGKILL. If your app ignores SIGTERM (e.g., doesn't have a signal handler), it will SIGKILL after N seconds without warning. This can cause data loss.
> - **Restart policies can restart from Stopped state**: If you set `--restart=always`, a container that stops (even via `docker stop`) will be restarted by Docker. This is useful for high-availability but confusing if you intended to stop it accidentally.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** A container moves through states: Created (exists, not running) → Running (process active) → Paused (frozen) → Stopped (exited, but writable layer preserved) → Deleted (fully removed). Each state allows certain operations. Understanding transitions helps you reason about container lifecycle and debug "why can't I do X?"

---

## 3.2 `docker inspect` as a Learning Tool: Reading Namespaces, Mounts, and Networks Live

**The Analogy**

Imagine a utility company database that records everything about a household's service: electrical connections, water pipes, gas lines, meter readings. `docker inspect` is that database for a container — it dumps all of Docker's recorded state about that container in JSON format. By reading this, you understand exactly what the container is seeing and how it's connected.

**The Why**

`docker inspect` is not just for troubleshooting — it's a learning tool. By inspecting containers and images, you can:

1. **Learn what namespaces a container is in** (and confirm they're isolated from the host).
2. **See how volumes and mounts are configured** (read-write vs. read-only, bind mounts vs. named volumes).
3. **Understand the network setup** (IP address, gateway, connected networks, exposed ports).
4. **Debug why a container won't start** (wrong image ID, invalid mount, permission error).
5. **Verify environment variables, entry points, working directories** (often the culprit in "it works on my machine").

**The What**

`docker inspect` returns a detailed JSON blob with container or image metadata. For a running container:

```bash
$ docker run -d --name demo \
    --memory 512m \
    -e APP_ENV=production \
    -v /data:/app/data \
    -p 8080:80 \
    nginx:latest

$ docker inspect demo
[
  {
    "Id": "abc123def456...",
    "Created": "2026-04-01T10:30:00.123456Z",
    "Path": "/docker-entrypoint.sh",
    "Args": ["nginx", "-g", "daemon off;"],
    
    "State": {
      "Status": "running",
      "Running": true,
      "Paused": false,
      "Restarting": false,
      "OOMKilled": false,
      "Dead": false,
      "Pid": 12345,           # ← Host-side PID
      "ExitCode": 0,
      "Error": "",
      "StartedAt": "2026-04-01T10:30:01.000Z",
      "FinishedAt": "0001-01-01T00:00:00Z"
    },
    
    "Mounts": [
      {
        "Type": "volume",
        "Name": "data",
        "Source": "/var/lib/docker/volumes/data/_data",
        "Destination": "/app/data",
        "Driver": "local",
        "Mode": "z",
        "RW": true,
        "Propagation": ""
      },
      {
        "Type": "bind",
        "Source": "/home/user/config",
        "Destination": "/etc/nginx/conf.d",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
      }
    ],
    
    "Config": {
      "Hostname": "abc123def456",
      "Image": "nginx:latest",
      "Env": [
        "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
        "APP_ENV=production"
      ],
      "Entrypoint": ["/docker-entrypoint.sh"],
      "Cmd": ["nginx", "-g", "daemon off;"],
      "WorkingDir": "/",
      "User": "root",
      "ExposedPorts": {"80/tcp": {}},
      "Volumes": {"/app/data": {}}
    },
    
    "NetworkSettings": {
      "Bridge": "docker0",
      "IPAddress": "172.17.0.2",
      "Gateway": "172.17.0.1",
      "Networks": {
        "bridge": {
          "IPAddress": "172.17.0.2",
          "Gateway": "172.17.0.1",
          "IPPrefixLen": 16,
          "MacAddress": "02:42:ac:11:00:02"
        }
      },
      "Ports": {
        "80/tcp": [
          {
            "HostIp": "0.0.0.0",
            "HostPort": "8080"
          }
        ]
      }
    },
    
    "GraphDriver": {
      "Name": "overlay2",
      "Data": {
        "LowerDir": "...:...:...",  # Image layer paths
        "UpperDir": "/var/lib/docker/overlay2/abc123/diff",  # Writable layer
        "WorkDir": "/var/lib/docker/overlay2/abc123/work",
        "MergedDir": "/var/lib/docker/overlay2/abc123/merged"
      }
    },
    
    "HostConfig": {
      "Memory": 536870912,          # 512MB limit
      "MemorySwap": 1073741824,     # Total memory + swap
      "CpuQuota": 0,                # No CPU limit
      "CpuPeriod": 100000,
      "CpusetCpus": "",             # No cpuset constraint
      "RestartPolicy": {
        "Name": "no",
        "MaximumRetryCount": 0
      },
      "PortBindings": {
        "80/tcp": [
          {
            "HostIp": "0.0.0.0",
            "HostPort": "8080"
          }
        ]
      },
      "Binds": [
        "/home/user/config:/etc/nginx/conf.d"
      ],
      "Volumes": {
        "/app/data": {}
      }
    }
  }
]
```

**The How: Reading and Interpreting Inspect Output**

Let's leverage `docker inspect` to understand a container's setup:

```bash
# 1. Which namespaces is the container in?
# (docker inspect doesn't show this directly, but you can cross-reference with /proc)

$ docker inspect demo --format='{{.State.Pid}}'
12345

# On the host, check the container's namespaces:
$ sudo ls -l /proc/12345/ns/
lrwx------ 1 root root 0 Apr  1 10:30 pid -> pid:[4026532913]
lrwx------ 1 root root 0 Apr  1 10:30 net -> net:[4026532912]
lrwx------ 1 root root 0 Apr  1 10:30 mnt -> mnt:[4026532911]
...
# Different inode numbers = isolated namespaces

# 2. What is the container's IP and how is it networked?
$ docker inspect demo --format='{{.NetworkSettings.IPAddress}}'
172.17.0.2

$ docker inspect demo --format='{{.NetworkSettings.Gateway}}'
172.17.0.1

$ docker inspect demo --format='{{json .NetworkSettings.Ports}}'
{"80/tcp":[{"HostIp":"0.0.0.0","HostPort":"8080"}]}

# 3. What volumes/mounts does it have?
$ docker inspect demo --format='{{json .Mounts}}'
[
  {
    "Type": "volume",
    "Name": "data",
    "Source": "/var/lib/docker/volumes/data/_data",
    "Destination": "/app/data",
    "RW": true
  },
  {
    "Type": "bind",
    "Source": "/home/user/config",
    "Destination": "/etc/nginx/conf.d",
    "RW": true
  }
]

# 4. What's the actual root filesystem (OverlayFS)?
$ docker inspect demo --format='{{json .GraphDriver.Data}}'
{
  "LowerDir": "...",   # Image layers
  "UpperDir": "...",   # Writable layer (where writes go)
  "MergedDir": "..."   # Union mount (what container sees as /)
}

# 5. What environment variables are set?
$ docker inspect demo --format='{{json .Config.Env}}'
[
  "PATH=/...",
  "APP_ENV=production"
]

# 6. What is the entry point and command?
$ docker inspect demo --format='{{json .Config.Entrypoint}}'
["/docker-entrypoint.sh"]

$ docker inspect demo --format='{{json .Config.Cmd}}'
["nginx", "-g", "daemon off;"]

# 7. What are the resource limits?
$ docker inspect demo --format='Memory: {{.HostConfig.Memory}} bytes'
Memory: 536870912 bytes  (512MB)

$ docker inspect demo --format='CPU: {{.HostConfig.CpuQuota}} / {{.HostConfig.CpuPeriod}}'
CPU: 0 / 100000  (0 = no limit)
```

**Learning Through Inspection: Comparing Host vs. Container Perspective**

```bash
# Inside the container, what PID is the main process?
$ docker exec demo ps -o pid,cmd
PID   CMD
1     nginx -g daemon off;    ← Container sees PID 1

# On the host, what PID is it really?
$ docker inspect demo --format='{{.State.Pid}}'
12345  ← Host sees PID 12345

# Namespace isolation proven: same process, two different PIDs!

# Inside the container, what network interfaces exist?
$ docker exec demo ip link show
1: lo: <LOOPBACK,UP,...>
2: eth0: <BROADCAST,RUNNING,...>  ← Only eth0 (virtual, in NET namespace)

# On the host, what network interfaces are there?
$ ip link show | grep -E '^[0-9]+.*veth'
456: veth1a2b3c4d: <BROADCAST,RUNNING,...>  ← veth pair connected to container

# Different views: container thinks it has eth0, host sees the veth half

# Inside the container, what disk mounts exist?
$ docker exec demo mount | grep -E '/app/data|/etc/nginx'
/dev/... on /app/data type ... (read-write)
/home/user/config on /etc/nginx/conf.d type ... (read-write)

# On the host, where are these physically?
$ ls /var/lib/docker/volumes/data/_data/
(nginx data files)

$ ls /home/user/config/
(nginx config files)

# Mount points are the same physical paths, different views
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **`docker inspect` lies about some fields**: For example, `HostConfig.Memory` is what was *requested*, not necessarily what's enforced. The actual limit is in `/sys/fs/cgroup/memory/docker/container-id/memory.limit_in_bytes`. If limits changed after container creation, inspect doesn't reflect that.
> - **`docker inspect` doesn't show security options deep**: It lists `SecurityOpt`, but the actual AppArmor profile, seccomp filter, or capabilities drop is stored separately. You must inspect the runtime bundle.json to see the full picture.
> - **Inspecting stopped containers is stale**: If you `docker inspect` a stopped container, you're reading the *last-known state*. If you manually edited cgroups or mounts on the host, inspect won't reflect that.
> - **No live resource usage in inspect**: `docker inspect` shows *configuration* (memory limit), not *actual usage* (current RSS). Use `docker stats` for live usage. This confuses people: they set a 512MB limit and think the container is using 512MB, but it might only be using 50MB.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** `docker inspect` is the definitive record of a container's configuration: its isolation (namespace inode numbers via /proc), mounts, network setup, environment, entry point, and resource limits. By reading inspect output and comparing it to the host's perspective (via /proc, ip link, mount, /sys/fs/cgroup), you can verify that containers are truly isolated and understand exactly what the container sees.

---

## 3.3 Networking Deep Dive: veth Pairs, Bridges, Host, None, and Overlay Networks

**The Analogy**

Imagine a network of phone lines. The **host network** is the company's internal phone system—everyone uses the same lines. A **container's bridge network** is a private office building with its own phone exchange; calls between offices work, but the building is isolated from the outside. An **overlay network** is an encrypted VPN tunnel connecting multiple offices. A **none network** is a soundproof room—no communications in or out. A **host network container** is someone sitting at the receptionist's desk—they can answer the company phones directly.

**The Why**

By default, containers are isolated by the NET namespace, but they still need to communicate — with each other, the host, and the outside world. Docker provides multiple networking modes (bridge, host, none, overlay, macvlan) to suit different use cases:

1. **Bridge (default)**: Containers on the same bridge network can communicate; external traffic is NAT'd via the host.
2. **Host**: Container uses the host's network stack directly (no isolation). Fastest, but risky.
3. **None**: No network interface. Useful for batch jobs that don't need networking.
4. **Overlay**: Multi-host networking (Docker Swarm, Kubernetes). Encrypted tunnel across machines.
5. **Macvlan**: Container gets its own MAC address, appears as a separate device on the network.

Each mode is a tradeoff between isolation, performance, and functionality.

**The What**

### Bridge Network (Default)

When you `docker run` without specifying `--network`, it connects to the default `bridge` network:

```bash
# Default bridge network details
$ docker network ls
NETWORK ID    NAME      DRIVER   SCOPE
a1b2c3d4e5f6  bridge    bridge   local
...

# All containers on this bridge can communicate by IP:
$ docker run -d --name web1 nginx
$ docker run -d --name web2 curl https://172.17.0.2  # IP of web1

# But DNS resolution? By default, you must use IP. For user-defined bridges:
$ docker network create my-bridge
$ docker run -d --name web1 --network my-bridge nginx
$ docker run -d --name web2 --network my-bridge curl http://web1  # Uses embedded DNS!
```

How bridge networking works:

```text
┌──────────────────────────────── HOST ──────────────────────────────┐
│                                                                     │
│ ┌─────────────────────────────────────────────────────────────┐   │
│ │ Docker Bridge (docker0, IP: 172.17.0.1/16)                │   │
│ │ ├─ Container 1 (web1): 172.17.0.2/16                      │   │
│ │ │  └─ veth1a2b (host side) ↔ eth0 (container side)       │   │
│ │ └─ Container 2 (db1): 172.17.0.3/16                       │   │
│ │    └─ veth2c3d (host side) ↔ eth0 (container side)       │   │
│ │                                                             │   │
│ │ iptables NAT rules:                                        │   │
│ │ ├─ DNAT :8080 → 172.17.0.2:80 (web1 exposed)             │   │
│ │ └─ MASQUERADE outbound (container ← external)            │   │
│ └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│ eth0 (host primary interface, 10.0.0.5/24)                         │
│ (can reach external network)                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Communication paths:
• Container-to-container (same bridge): Direct (172.17.0.2 → 172.17.0.3)
• Container-to-host: Via bridge (172.17.0.2 → 172.17.0.1 → 10.0.0.5)
• External-to-container: Host receives external traffic on eth0,
  iptables DNAT redirects to container IP on bridge
```

### Host Network

```bash
$ docker run --network host nginx
# Container's eth0 is the host's eth0
# Container can bind any port (e.g., :80) and external traffic hits it directly
# NO isolation, but fastest (no NAT overhead)

# Inspect:
$ docker inspect --format='{{.NetworkSettings}}'
# No IPAddress; Network is empty or shows "host"
```

### None Network

```bash
$ docker run --network none alpine sh
# Container has no network interface (except loopback)
# Cannot communicate with anything
# Useful for batch jobs, offline processing
```

### Overlay Network (Multi-Host, Docker Swarm/Kubernetes)

```bash
$ docker network create --driver overlay my-overlay
# Creates an encrypted tunnel between hosts
# Containers on different hosts can communicate via the overlay

$ docker run --network my-overlay nginx  # On host A
$ docker run --network my-overlay nginx  # On host B
# Both ports can reach each other via the overlay tunnel
```

**The How: veth Pairs and iptables**

When you start a container on a bridge network:

```bash
$ docker run -d --name web1 -p 8080:80 nginx

# 1. Docker creates a veth pair:
$ ip link show | grep veth
456: veth1a2b3c4d@if457: <BROADCAST,RUNNING,...>

# 2. One end (vethXXXX) connected to docker0 bridge:
$ brctl show docker0
bridge name    docker0
interfaces     veth1a2b3c4d
               veth2c3d5e6f

# 3. Other end (eth0 inside container) connected via namespace:
$ docker exec web1 ip link show
1: lo: <LOOPBACK,...>
457: eth0: <BROADCAST,...>

# 4. IP address assigned to veth pair:
$ docker inspect web1 --format='{{.NetworkSettings.IPAddress}}'
172.17.0.2

# 5. iptables rules set up NAT:
$ sudo iptables -t nat -L -n
Chain DOCKER (1 references)
target  PROT OPT SOURCE DEST
DNAT    tcp  --  0.0.0.0/0  0.0.0.0/0  tcp dpt:8080 to:172.17.0.2:80
MASQUERADE  all  --  172.17.0.0/16  0.0.0.0/0

# When external traffic hits host :8080, iptables rewrites packet:
# Original: SRC=external_ip DEST=host:8080
# Rewritten: SRC=external_ip DEST=172.17.0.2:80
# When response comes back from container, MASQUERADE rewrites return:
# Response from container: SRC=172.17.0.2 DEST=external_ip
# Rewritten: SRC=host:8080 DEST=external_ip

# This makes the traffic appear to originate from the host
```

Tracing network communication:

```bash
# Start two containers
$ docker run -d --name web1 nginx
$ docker run -d --name web2 busybox sleep 1000

# From web2, ping web1 (by IP)
$ docker exec web2 ping -c 2 172.17.0.2

# Trace inside container:
# eth0 packets go to 172.17.0.2
# Kernel routing in container: destination is on the local bridge (172.17.0.0/16)
# ARP: "Who has 172.17.0.2?" broadcast
# veth1a2b3c4d (web1's veth) responds
# Packet delivered via veth pair to web1

# Trace from host perspective:
$ sudo tcpdump -i docker0 -n icmp
# ICMP packets crossing docker0 bridge visible here
```

**User-Defined Bridge vs. Default Bridge**

Default bridge lacks features; user-defined bridges have DNS:

```bash
# Default bridge: NO DNS between container hostnames
$ docker run -d --name web1 nginx
$ docker run -d --name web2 curl http://web1  # FAILS: unknown host

# User-defined bridge: built-in DNS resolver
$ docker network create mynet
$ docker run -d --name web1 --network mynet nginx
$ docker run -d --name web2 --network mynet busybox nslookup web1
# OUTPUT: Name: web1, Address: 172.18.0.2  ← Resolved!

# DNS is handled by an embedded resolver (127.0.0.11:53 inside container)
$ docker exec web2 cat /etc/resolv.conf
nameserver 127.0.0.11
options ndots:0
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Bridge isolation is not namespace isolation**: Two containers on different bridges (not connected) can still reach each other via the host's IP, or via external routes. True isolation requires the `none` network or advanced firewalling.
> - **Port 53 (DNS) conflict**: If a container binds :53, it blocks Docker's embedded DNS resolver. Other containers on the same bridge cannot resolve hostnames. This has caused production debugging headaches.
> - **Overlay networks and routing complexity**: Overlay networks create encrypted VXLAN tunnels, which add latency. If you have 100 containers on an overlay network, the routing table grows; performance degrades. This is why Kubernetes uses CNI plugins instead — more flexible routing.
> - **Container-to-host communication via gateway**: A container cannot use localhost:8000 to reach a service on the host's :8000. The container sees 127.0.0.1 as itself, not the host. You must use the gateway IP (172.17.0.1) or the host's IP (10.0.0.5, inspectable via docker inspect). This is a common gotcha.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Docker provides multiple network modes. Bridge (default) isolates containers in a virtual network via veth pairs and iptables NAT. Each container gets a virtual NIC (eth0) connected to the bridge; traffic is rewritten by iptables. User-defined bridges add DNS. Host mode removes isolation—container uses the host's network directly. None mode disables networking. Overlay mode encrypts traffic across hosts.

---

## 3.4 Storage Deep Dive: Bind Mounts, Volumes, tmpfs, Persistence

**The Analogy**

Imagine a factory with supply closets. A **bind mount** is like a shared clipboard where both the factory and a worker's desk reference the exact same document — changes on one side show instantly on the other. A **named volume** is like a storage locker assigned to a worker; the factory owns the locker, but the worker can use it; when the worker leaves, the locker stays (the data persists). **tmpfs** is a whiteboard in the worker's pocket — it's fast, erasable, and gone when they leave. The **image layer** is the factory's permanent blueprint (read-only). The **writable layer** is the worker's personal notepad (volatile, deleted when they leave).

**The Why**

Containers are ephemeral by default: the writable layer is deleted when a container is removed. But applications need persistent data (databases, logs, configuration). Docker provides three storage mechanisms:

1. **Bind mounts**: Mount a host directory directly into a container. Changes on the host appear in the container and vice versa. Useful for development but risky in production (host filesystem exposure).
2. **Volumes**: Managed by Docker. Abstract away host paths. Persist even if the container is deleted. Can be backed by different drivers (local, NFS, cloud storage).
3. **tmpfs**: Ephemeral in-memory filesystem. Useful for temporary caches, secrets (avoid writing to disk). Lost when container exits.

Each addresses different use cases.

**The What**

### Bind Mounts

A bind mount directly mounts a host path into a container:

```bash
$ docker run -v /home/user/data:/app/data nginx
# Host /home/user/data is now accessible in container as /app/data
# Changes in both directions are visible immediately

# Read-only version:
$ docker run -v /home/user/config:/etc/nginx/conf.d:ro nginx
# Container can read but not write to the mount
```

Bind mount characteristics:

```text
Host filesystem:       Container filesystem:
/home/user/data/       /app/data/
├─ file1.txt  ◄────────► (same inode, same file)
└─ file2.txt

Changes to /home/user/data/file1.txt are instantly visible in /app/data/file1.txt.
Deleting /home/user/data/file1.txt makes it disappear from /app/data/.
```

Gotchas:

```bash
# Gotcha 1: Host path must exist (or Docker creates it as a directory)
$ docker run -v /nonexistent:/app/data nginx
# Docker creates /nonexistent on the host (if permissions allow)
# This is a security risk; always pre-create sensitive paths

# Gotcha 2: Permissions mismatch
$ docker run -v /root/secret:/app/secret:ro ubuntu cat /app/secret
# Container runs as root by default and can read /root/secret
# But if container runs as a different user (unprivileged), it may not have permission

# Gotcha 3: Symlinks in bind mounts
$ ln -s /home/user/actual /home/user/link
$ docker run -v /home/user/link:/app/link nginx
# Container sees the symlink or the target? Depends on how symlinks are followed.
# Risky for security.
```

### Named Volumes

A named volume is Docker-managed storage:

```bash
# Create a volume
$ docker volume create mydata

# Use it in a container
$ docker run -v mydata:/app/data nginx

# The actual data is stored at:
$ docker volume inspect mydata
[
  {
    "Name": "mydata",
    "Driver": "local",
    "Mountpoint": "/var/lib/docker/volumes/mydata/_data"
  }
]

# If the container exits, the volume persists:
$ docker rm -v <container>  # -v flag deletes volumes
$ docker rm <container>     # without -v, volume stays
```

Named volume characteristics:

```text
Volume Lifecycle:
┌────────────────────────────┐
│ $ docker volume create     │
│   mydata                   │
│         ▼                  │
│ /var/lib/docker/volumes   │
│ └─ mydata/_data/           │
│    (empty, managed by      │
│     Docker)                │
│         ▼                  │
│ $ docker run -v mydata     │
│   Container writes to      │
│   /app/data → mounted to   │
│   /var/lib/docker/...      │
│         ▼                  │
│ $ docker stop <container>  │
│ /var/lib/docker/volumes/   │
│ mydata/_data/ still exists │
│         ▼                  │
│ $ docker start <container> │
│ (same container or new)    │
│ sees the same data         │
│         ▼                  │
│ $ docker volume rm mydata  │
│ Data is deleted            │
└────────────────────────────┘
```

### tmpfs Mounts

Ephemeral in-memory filesystem (not on disk):

```bash
$ docker run --tmpfs /app/cache:size=256m nginx
# /app/cache is a tmpfs mount (RAM-backed)
# Extremely fast (no disk I/O)
# Lost when container exits
# Useful for caches, temp files, secrets (avoid disk exposure)

# Can also mount /run/secrets or /dev/shm for passing secrets
$ docker run --mount type=tmpfs,destination=/secrets,tmpfs-size=64m nginx
```

tmpfs characteristics:

```text
Container Memory:
┌─────────────────────────────────────┐
│ Container process (nginx)           │
│ Uses /app/cache (tmpfs mount)       │
│ ├─ Backed by HOST RAM, not disk     │
│ └─ Survives container crash (RAM   │
│    is not cleared)                  │
│                                     │
│ When container stops/exits:         │
│ └─ RAM is freed, data lost          │
└─────────────────────────────────────┘

Use case: Store secrets in tmpfs
$ docker run --tmpfs /run/secrets:size=1m alpine sh
# Inside: echo "MY_SECRET" > /run/secrets/token
# Secret never touches disk
# When container exits, RAM is freed and secret is gone
# If host crashes, RAM data is lost anyway
```

### Container Image Layers vs. Writable Layer

Recap from Part 1:

```text
Container Storage Model:

Read-Only Image Layers (OverlayFS lowerdir):
┌─────────────────────────────────────┐
│ Layer 1: Ubuntu base                │
│ Layer 2: nginx binary               │
│ Layer 3: app code                   │
└─────────────────────────────────────┘
         △ (immutable)
         │
         │ (CoW on write)
         ▼
┌─────────────────────────────────────┐
│ Writable Container Layer (upperdir) │
│ ├─ /var/log/nginx/access.log       │
│ ├─ /var/cache/nginx/               │
│ └─ (only files written after start) │
└─────────────────────────────────────┘
         △
         │ (union mount)
         ▼
Container sees merged /:
/bin → image layers
/var/log/nginx → writable layer
/var/cache → image layers (until written)
```

Writable layer persistence:

```bash
# The writable layer is preserved until container rm
$ docker run -d --name myapp nginx

# Inside container, app writes logs:
$ docker exec myapp sh -c 'echo "log" >> /var/log/app.log'

# Stop the container:
$ docker stop myapp

# Inspect the writable layer (it still exists):
$ docker inspect myapp --format='{{.GraphDriver.Data.UpperDir}}'
/var/lib/docker/overlay2/abc123/diff

$ ls /var/lib/docker/overlay2/abc123/diff/var/log/
app.log  (still there!)

# If you docker rm:
$ docker rm myapp
# The OverlayFS unmount cleans up

# But if you want to recover, do it BEFORE rm:
$ docker cp myapp:/var/log/app.log ./backup/
```

### Storage Drivers (OverlayFS, Btrfs, Devicemapper)

Different backends for images and writable layers:

```bash
# Check current storage driver:
$ docker info | grep 'Storage Driver'
Storage Driver: overlay2

# Common drivers:
# 1. overlay2 (default on most Linux): OverlayFS, fast, stable
# 2. btrfs: Filesystem-level snapshots, good for CoW, slower
# 3. devicemapper: Block device snapshots, older, less efficient
# 4. aufs: Stack-based union filesystem, legacy
# 5. zfs: Advanced snapshots and compression

# Storage drivers affect image/layer efficiency:
# overlay2: Layers are directories; hardlinks efficient
# btrfs: Native snapshots; very fast but complex
```

**The How: Mounting and Persistence**

```bash
# 1. Bind mount: host directory to container
$ mkdir -p /var/data
$ docker run -d --name app1 -v /var/data:/app/data nginx
# Both paths point to same inode; changes visible immediately

# 2. Named volume: Docker-managed
$ docker volume create vol1
$ docker run -d --name app2 -v vol1:/app/data nginx
# Docker writes to /var/lib/docker/volumes/vol1/_data/
# Persists across container deletions

# 3. tmpfs: Memory-backed
$ docker run -d --name app3 --tmpfs /app/cache nginx
# /app/cache is in host RAM; fast, ephemeral

# 4. Multi-stage storage
$ docker run -d \
    -v /config:/etc/config:ro \
    -v data:/app/data \
    --tmpfs /app/cache \
    myapp
# Bind mount (config, read-only) + volume (persistent) + tmpfs (ephemeral)
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Volume driver mismatches**: If you `docker run -v vol1:/data` on one host and migrate the container to another host, the volume doesn't follow (unless it's an NFS driver). Named volumes are host-specific by default. For multi-host, you must use external drivers (NFS, cloud storage).
> - **Bind mount host traversal**: A malicious container with `-v /:/host` can read/write the entire host filesystem (if the container has access). Always audit what paths are bind-mounted into containers. Use read-only (`:ro`) where possible.
> - **tmpfs and memory consumption**: If you allocate `--tmpfs /tmp:size=1gb` but the container's memory limit is 512MB, the tmpfs can still use up to 1GB. This is a resource accounting gotcha: tmpfs comes from the host's memory pool, not the container's cgroup limit.
> - **Volume orphans after crash**: If a container that mounted a volume crashes and you don't clean it up, the volume remains. Over time, volumes accumulate and consume disk space. Docker doesn't auto-GC orphaned volumes.
> - **Permissions and UID mapping**: If the host owns a file as UID 1000 and a container runs as root (UID 0), the container can read/write it. But if the container runs as a non-root UID, permissions are checked. This causes mysterious permission errors when moving containers across systems.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Container storage comes in layers. The image layers (OverlayFS lowerdir) are immutable and shared; the writable layer (upperdir) is per-container and deleted on `docker rm`. To persist data beyond container deletion, use volumes (Docker-managed) or bind mounts (direct host paths). tmpfs provides fast, ephemeral storage in RAM. Each mechanism is a tradeoff: bind mounts are simple but expose the host; volumes are abstracted but less flexible; tmpfs is fast but disappears on exit.

---

## Part 3 Summary: Mental Models & Flows

We've now explored Docker as a **dynamic system**:

- **Container Lifecycle (3.1)**: State machine (Created → Running → Paused → Stopped → Exited → Deleted). Each state allows certain operations. Exit codes and graceful shutdown are critical for production stability.

- **`docker inspect` (3.2)**: The definitive source of container configuration. By reading its JSON, you understand isolation (namespace inodes), networking, mounts, and resources. Compare with `/proc` and `/sys` on the host to verify the container is truly isolated.

- **Networking (3.3)**: Containers use veth pairs connected to bridges; iptables rewrites traffic. User-defined bridges add DNS. Other modes (host, none, overlay) trade isolation for performance or functionality. Understanding veth/NAT helps you debug networking issues.

- **Storage (3.4)**: Images use OverlayFS (layers) with a writable layer per container. To persist beyond deletion, use volumes or bind mounts. tmpfs provides fast ephemeral storage. Each mechanism has security and performance tradeoffs.

**Key Patterns Across Part 3**:

1. **Everything is inspectable**: `docker inspect`, `docker logs`, `docker exec`, `/proc`, `/sys/fs/cgroup` all reveal what containers are actually doing.

2. **Isolation is not impenetrable**: Namespaces fragment the view, but they're not VMs. Advanced attacks can break out. Properly configure user namespaces, drop capabilities, and use read-only filesystems for defense.

3. **Stateless is better**: Containers should be ephemeral. Persistent data belongs in volumes/databases. Cattle, not pets.

4. **Networking and storage complexity grows with scale**: Single-host bridge networking is simple. Multi-host, multi-service networks need service discovery and load balancing. Volumes without external storage backends don't scale.

---

We've now covered:
- **Part 1: Foundations** — Kernel primitives (namespaces, cgroups, UnionFS).
- **Part 2: The Engine** — Software architecture (dockerd, containerd, runc, shim).
- **Part 3: Mental Models** — Dynamic container systems (lifecycle, inspection, networking, storage).

**Remaining:**
- **Part 4: DevOps Pragmatism** — Dockerfiles, multi-stage builds, image optimization, security best practices.
- **Part 5: Advanced Scenarios** — Debugging in production, performance profiling, limitations and alternatives.

This handbook now provides a complete, deep understanding of Docker. Readers have moved from "I know how to run `docker run`" to "I understand every component, syscall, and tradeoff."

---

# Part 4: DevOps Pragmatism

## 4.1 Crafting the Perfect Dockerfile: The Art of Caching

**The Analogy**

Think about baking a cake. The first time, you gather flour, sugar, eggs, mix them, and bake. The second time you want the same cake, the flour and sugar are still in the same spot, the mixing bowl is clean — you can reuse what you've already prepared. But if someone dumps all your ingredients on the floor, you must start over. A Dockerfile is the recipe. Docker's build cache is the pantry optimization: if nothing has changed, reuse the pre-mixed batter.

**The Why**

Building Docker images from scratch is slow. A typical `docker build` downloads base images, installs packages, compiles code, and copies files — all sequential I/O. In modern CI/CD, you rebuild frequently (once per git commit). Without caching, you waste time redoing identical work: installing system packages, downloading dependencies, compiling binaries. Docker's layer caching is the game-changer: each `RUN`, `COPY`, and `ADD` instruction creates a layer. Docker checks if an identical layer exists in cache (same base + same instruction + same file contents). If yes, it reuses the cached layer instantly. If no, it executes and stores the result. This can reduce build time from minutes to seconds. Mastering the cache is the difference between a 5-minute CI pipeline and a 30-second one.

**The What**

A Dockerfile is a sequence of instructions. Each instruction (`RUN`, `COPY`, `ADD`, `ENV`, etc.) creates a new layer stacked on the previous one. Docker builds by reading line-by-line:

1. For each instruction, compute a cache key (base layer ID + instruction text + checksums of any referenced files).
2. Check if a layer with this key exists.
3. **Cache hit**: reuse the layer.
4. **Cache miss**: execute the instruction, store the result as a new layer.

Critically: **If ANY instruction misses the cache, all downstream instructions must rebuild**. The cache chain breaks.

**The How**

Here's a naive Dockerfile:

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 pip build-essential
RUN pip install numpy pandas scikit-learn
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
ENTRYPOINT ["python3", "main.py"]
```

Problem: Every time your source code changes (even one line in one file), the `COPY . /app` instruction invalidates the cache. Docker must rebuild `RUN pip install -r requirements.txt` — even though `requirements.txt` itself didn't change. Slow.

Optimized (cache-aware) Dockerfile:

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 pip build-essential
RUN pip install numpy pandas scikit-learn
COPY requirements.txt /app/requirements.txt
WORKDIR /app
RUN pip install -r requirements.txt
COPY . /app
ENTRYPOINT ["python3", "main.py"]
```

Strategy: **Copy dependencies first, then application code**. Why? System packages rarely change. Python libraries change less often. Source code changes every commit. By copying `requirements.txt` separately and installing before copying the app, you allow Docker to cache the expensive `pip install` step. Only source code changes trigger a rebuild of that step.

**First build:**

```bash
$ docker build -t myapp:1.0 .
Step 1/7 : FROM ubuntu:22.04
Step 2/7 : RUN apt-get update && apt-get install ...
 ---> Running in <...>
 ---> <hash-A>
Step 3/7 : RUN pip install numpy pandas scikit-learn
 ---> Running in <...>
 ---> <hash-B>
Step 4/7 : COPY requirements.txt /app/requirements.txt
 ---> <hash-C>
Step 5/7 : RUN pip install -r requirements.txt
 ---> Running in <...>
 ---> <hash-D>
Step 6/7 : COPY . /app
 ---> <hash-E>
Step 7/7 : ENTRYPOINT ...
Successfully tagged myapp:1.0
```

**Second build** (only source code changed):

```bash
$ docker build -t myapp:1.1 .
Step 1/7 : FROM ubuntu:22.04
 ---> Using cache <hash-0>
Step 2/7 : RUN apt-get update ...
 ---> Using cache <hash-A>
Step 3/7 : RUN pip install ...
 ---> Using cache <hash-B>
Step 4/7 : COPY requirements.txt ...
 ---> Using cache <hash-C>
Step 5/7 : RUN pip install -r requirements.txt
 ---> Using cache <hash-D>
Step 6/7 : COPY . /app
 ---> <hash-E-new> (rebuilds; source changed)
Step 7/7 : ENTRYPOINT ...
Successfully tagged myapp:1.1
```

Notice: Step 2–5 hit cache. Only Step 6–7 rebuild. **Build time: ~1 second instead of minutes.**

**GOTCHA**

> **⚠ GOTCHA:**
> - **`RUN apt-get update` must share a layer with `apt-get install`**: If you do `RUN apt-get update` in one instruction and `RUN apt-get install` in a later one, the update layer can become stale and cached. On rebuild, a `docker run` from an old layer will have an outdated package list, causing install failures. **Always use `RUN apt-get update && apt-get install -y <packages>`** in a single instruction.
> - **Build context leaks performance**: `docker build` sends your entire build context (working directory) to the daemon. If you have a massive `node_modules/`, `.git/`, or `venv/`, builds are slow before any RUN executes. Use `.dockerignore` (like `.gitignore`) to exclude junk.
> - **COPY/ADD invalidates cache on file content change**: If you `COPY . /app` and a single byte changes anywhere, the cache misses. This is by design — you want accurate rebuilds. But it means moving code around or reformatting causes unnecessary cache misses.
> - **Beware `COPY . .` in monorepos**: If multiple services share a repo and a small change in Service A occurs, all services with `COPY . .` miss cache and rebuild. Use COPY with specific subdirectories instead.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Docker layer caching is **stability-driven ordering**. Structure your Dockerfile so that your most frequently-changing content (application source code) comes *last*, and your least-changing content (OS packages, language runtimes) comes *first*. Each layer is independent cache; breaking the chain early wastes time. Organize by: (1) base image, (2) OS packages, (3) language runtime/libraries, (4) build tools, (5) application dependencies, (6) application code. This way, during development, a rebuild pays only the cost of copying/running new application code — not re-downloading Debian packages or reinstalling pip dependencies.

```text
Dockerfile Layer Cache Strategy:

┌─────────────────────────────────────────────┐
│ FROM ubuntu:22.04              (rarely changes)
├─────────────────────────────────────────────┤
│ RUN apt-get install ...        (rarely changes)
│ → cached after first build                  │
├─────────────────────────────────────────────┤
│ RUN pip install libs...        (sometimes changes)
│ → cached unless requirements.txt changes    │
├─────────────────────────────────────────────┤
│ COPY requirements.txt /app/    (sometimes changes)
│ → cache key depends on file hash           │
├─────────────────────────────────────────────┤
│ RUN pip install -r req.txt     (sometimes changes)
│ → cache bypass if requirements.txt changed │
├─────────────────────────────────────────────┤
│ COPY . /app                    (frequently changes)
│ → cache almost always misses in dev        │
│ → but prior layers are cached              │
├─────────────────────────────────────────────┤
│ ENTRYPOINT / CMD               (rarely changes)
└─────────────────────────────────────────────┘

Result on code change:
Only this instruction and downstream layers rebuild.
All layers above are reused instantly.
```

---

## 4.1.1 ENTRYPOINT vs CMD: The Interaction Model

**The Analogy**

Imagine a restaurant kitchen. A recipe is written on the wall: "Make pasta carbonara." The head chef might say: "Actually, let's make risotto instead, but keep the same techniques." The written recipe is the default instruction (`CMD`). The chef's override is the launch-time argument (`ENTRYPOINT`). If you specify the recipe (CMD), it's used unless overridden. If you only give a chef instruction (`ENTRYPOINT`), everything else is parameters to that instruction.

**The Why**

When you `docker run`, you need to know: what process should start inside the container? And what arguments should that process receive? Docker needs a way to specify both a default command AND allow callers to override or modify it without rebuilding the image. `ENTRYPOINT` and `CMD` exist to solve this, but their interaction is the **most misunderstood** Docker feature. Many developers think they're interchangeable; they're not. Understanding their relationship is the leap from "I can barely run a container" to "I can craft professional, reusable images."

**The What**

There are two forms of each instruction: **shell form** and **exec form**.

**Shell form** (runs inside `/bin/sh -c`):
```dockerfile
CMD python app.py
ENTRYPOINT python app.py
```

**Exec form** (direct; no shell):
```dockerfile
CMD ["python", "app.py"]
ENTRYPOINT ["python", "app.py"]
```

**The critical interaction**:

1. **`ENTRYPOINT`** = the main executable to run. Its default is `/bin/sh -c`.
2. **`CMD`** = arguments to pass to `ENTRYPOINT`, or (if ENTRYPOINT is not set) the command to run.

When Docker starts a container:
- If `ENTRYPOINT` is set (exec form), it runs that, and `CMD` becomes its arguments.
- If `ENTRYPOINT` is not set, `CMD` runs as the main process.
- Command-line arguments (`docker run <image> <args>`) **override `CMD`** entirely (if ENTRYPOINT is not set) or **append to ENTRYPOINT** (if ENTRYPOINT is set in exec form).

**The How**

Let's walk through scenarios.

**Scenario 1: No ENTRYPOINT, only CMD (default behavior)**

```dockerfile
FROM ubuntu:22.04
CMD ["python", "app.py"]
```

```bash
$ docker run myapp
# Runs: python app.py

$ docker run myapp bash
# Runs: bash (CMD was overridden)

$ docker run myapp python app.py arg1 arg2
# Runs: python app.py arg1 arg2 (CMD was overridden)
```

**Scenario 2: ENTRYPOINT set (exec form), CMD provides default arguments**

```dockerfile
FROM ubuntu:22.04
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
```

```bash
$ docker run myapp
# Runs: python app.py --port 8080 (ENTRYPOINT + CMD)

$ docker run myapp --port 9000
# Runs: python app.py --port 9000 (ENTRYPOINT + CLI override)

$ docker run myapp --help
# Runs: python app.py --help (ENTRYPOINT + CLI override)
```

**Scenario 3: Shell form ENTRYPOINT (gotcha)**

```dockerfile
FROM ubuntu:22.04
ENTRYPOINT python app.py
CMD ["--port", "8080"]
```

```bash
$ docker run myapp
# Runs: /bin/sh -c "python app.py" (shell form; CMD ignored!)

$ docker run myapp --port 9000
# Still runs: /bin/sh -c "python app.py"
# The --port 9000 is LOST. This is the gotcha.
```

Shell form `ENTRYPOINT` ignores `CMD` and any CLI args. Avoid it.

**Scenario 4: Professional pattern (entrypoint script)**

Many production Dockerfiles use a wrapper script:

```dockerfile
FROM ubuntu:22.04
COPY entrypoint.sh /
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
CMD ["python", "app.py"]
```

Where `entrypoint.sh` might handle initialization:

```bash
#!/bin/bash
set -e

# Initialize, set env vars, etc.
export APP_PATH=/app
export LOG_LEVEL=${LOG_LEVEL:-INFO}

# Run the CMD (or arguments)
exec "$@"
```

```bash
$ docker run myapp
# Runs: /entrypoint.sh python app.py

$ docker run myapp python app.py --debug
# Runs: /entrypoint.sh python app.py --debug

$ docker run myapp bash
# Runs: /entrypoint.sh bash
```

The `exec "$@"` in the script replaces the shell with the passed command. This is a professional pattern: initialize the environment, then run the user-specified command or default CMD.

**GOTCHA**

> **⚠ GOTCHA:**
> - **Shell form ENTRYPOINT breaks CLI arguments**: If you use shell form `ENTRYPOINT python app.py`, any arguments from `docker run` or `CMD` are ignored. **Always use exec form: `ENTRYPOINT ["python", "app.py"]`**.
> - **`CMD` is ignored if ENTRYPOINT is shell form**: Only exec-form ENTRYPOINT reads CMD as arguments. If you use shell form, CMD becomes a dangling orphan.
> - **Docker run args override CMD, append to ENTRYPOINT**: If you do `docker run myapp arg1 arg2` and ENTRYPOINT is set, arg1/arg2 append to ENTRYPOINT. If ENTRYPOINT is not set, arg1/arg2 *replace* CMD entirely. This asymmetry trips people up.
> - **No signal forwarding in shell form**: If ENTRYPOINT is shell form and you `docker stop <container>`, the stop signal doesn't reach your app — it reaches the shell. The shell might not forward it. Use exec form and the entrypoint wrapper pattern for proper signal handling (PID 1 issue — deeper in 4.6).

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Think of `ENTRYPOINT` as "the fixed entry point" and `CMD` as "default arguments." In exec form, `ENTRYPOINT` defines the executable, and `CMD` provides default arguments that can be overridden. If ENTRYPOINT is not set, CMD is the executable. Always use exec form for both. For initialization or complex logic, wrap in a shell script, set that as ENTRYPOINT, and put your actual command in CMD—that way, initialization runs before signal access to clean shutdown.

---

## 4.2 Multi-stage Builds: Leaving the Build Tools Behind

**The Analogy**

Think of building a physical product. You need a workshop full of tools (saws, drills, welders) to manufacture it. But the customer receives the finished product without the workshop — just the usable item. If you tried to ship the entire workshop along with the product, it would be huge and expensive. Multi-stage Docker builds are the same: use the first stage (heavy with compilers, build tools) to create the artifact, then copy just the artifact into a second stage with no build tools.

**The Why**

Consider a Go application. You install Go, download dependencies, and compile a static binary. The binary is 15MB. But the `golang:1.22` image is 900MB (it includes the entire Go toolchain, git, version control systems, build caches, etc.). If you build your app in a single Dockerfile, your final image is 900MB + dependencies + OS. You ship 900MB of tools that your app will never use at runtime. Multi-stage builds solve this: compile in one stage with tools, then copy just the binary into a minimal second stage. Result: 20MB final image instead of 900MB+. This is not just about storage; it's about deployment speed, security surface area, and maintainability.

**The What**

Multi-stage builds allow you to define multiple `FROM` instructions in a single Dockerfile. Each stage is independent and can have its own base image. You build intermediate artifacts in heavy stages and copy final products into lightweight stages. Stages can be named (e.g., `FROM golang:1.22 as builder`) and referenced in `COPY --from=<stage>` instructions.

Basic structure:

```dockerfile
# Stage 1: Builder (with tools)
FROM golang:1.22 as builder
WORKDIR /build
COPY . .
RUN go build -o app .

# Stage 2: Runtime (minimal)
FROM alpine:latest
WORKDIR /app
COPY --from=builder /build/app .
ENTRYPOINT ["./app"]
```

Only the final stage (or explicitly specified stages with `--target`) is included in the final image. All intermediate stages are discarded after copying artifacts.

**The How**

Let's compare three approaches to building a Go app.

**Approach 1: Single-stage (naive; huge image)**

```dockerfile
FROM golang:1.22
WORKDIR /app
COPY . .
RUN go build -o app .
ENTRYPOINT ["./app"]
```

```bash
$ docker build -t myapp:naive .
# Final image size: ~900MB (includes Go toolchain, git, build cache, etc.)
```

**Approach 2: Multi-stage (clean separation)**

```dockerfile
# Stage 1: Compile
FROM golang:1.22 as builder
WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o app .

# Stage 2: Runtime
FROM alpine:3.19
RUN apk add --no-cache ca-certificates
WORKDIR /app
COPY --from=builder /build/app .
ENTRYPOINT ["./app"]
```

```bash
$ docker build -t myapp:multi .
# Final image size: ~20MB (alpine base + static binary + certs)
```

The build cache still applies: if your source code changes, only stage 1 rebuilds. Stage 2 reuses cached layers if `COPY --from=builder` hasn't changed. But the final image is 45× smaller.

**Approach 3: Multi-stage with shared base (advanced)**

For more complex builds, you might have multiple builder stages:

```dockerfile
# Stage 1: Download dependencies (reusable cache)
FROM golang:1.22 as deps
WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download

# Stage 2: Build for Linux
FROM deps as builder-linux
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o app-linux .

# Stage 3: Build for macOS (for CI testing)
FROM deps as builder-macos
COPY . .
RUN CGO_ENABLED=0 GOOS=darwin go build -o app-macos .

# Stage 4: Runtime (final)
FROM alpine:3.19
WORKDIR /app
COPY --from=builder-linux /build/app-linux ./app
ENTRYPOINT ["./app"]
```

You can build specific stages with `docker build --target builder-linux -t myapp:linux . ` or use all stages in CI/CD pipelines.

**Why this matters for layer caching**: Each stage inherits the cache from previous stages. If `deps` layer is cached, `builder-linux` starts with that cache. If neither source code nor dependencies change, builds are instant.

```text
Multi-stage Build Flow:

┌─────────────────────────┐
│ Stage 1: deps           │
│ FROM golang:1.22        │
│ COPY go.mod/go.sum      │ (cache key includes hashes)
│ RUN go mod download     │
│ → Cached after first build
└─────────────────────────┘
         ↓ (referenced by)
┌─────────────────────────┐
│ Stage 2: builder-linux  │
│ FROM deps (same layer)  │
│ COPY . .                │
│ RUN go build ...        │
│ → Inherits cache; rebuilds if code changes
└─────────────────────────┘
         ↓ (COPY --from=builder-linux)
┌─────────────────────────┐
│ Stage 3: Runtime        │
│ FROM alpine:3.19        │
│ COPY --from=builder     │ (copies artifact, not entire layer)
│ /build/app-linux /app   │
│ → Tiny final image
└─────────────────────────┘

Final image ships only Stage 3's base + copied artifact.
Stages 1 and 2 are build-time (discarded).
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **`COPY --from` does NOT cache dynamically**: Docker caches the `COPY --from` instruction based on the source file hash. If the builder stage produces a different binary (e.g., different Go version, compile flags), Docker re-executes the COPY (and downstream instructions). You must rebuild explicitly if you change build flags; Docker won't auto-detect.
> - **Unused stages consume build time**: If you define 10 stages but only use 3 in the final image, all 10 still build (unless you use `docker build --target`). This can slow down builds unnecessarily. Consider conditionally using stages or splitting into separate Dockerfiles.
> - **No variable sharing between stages**: Variables set in stage 1 (ARG, ENV) are not visible in stage 2 unless explicitly passed. If you need a version string in multiple stages, declare it as a global `ARG` outside any `FROM`.
> - **Base image selection matters per stage**: Each stage can have a different base. Choosing a lightweight base for the final stage is critical; a 500MB base ruins the multi-stage benefit. Use `alpine`, `distroless`, or minimal bases for the final stage.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Multi-stage builds let you separate *build-time* and *runtime* concerns. Compile with heavy toolchains in early stages, extract only the final artifact, and copy it into a minimal runtime base. This reduces image size by 10–100×, speeds deployment, and shrinks your attack surface. Each stage is a build-time cache boundary; dependencies you download once are reused across stages unless explicitly invalidated.

---

## 4.3 Image Size Optimization & Distroless

**The Analogy**

A Swiss Army knife is useful for camping: knife, can opener, tweezers, everything. But if you're a chef at a restaurant, carrying a full Swiss Army knife is wasteful. You carry exactly the knife you need. Linux base images come in sizes: Ubuntu (80MB+ bloat), Alpine (5MB), or distroless (2–5MB, no shell, no package manager). A distroless image is like carrying only the knife blade—it works, but you sacrifice flexibility for size and security.

**The Why**

Every byte in your image is downloaded to every machine running your containers. If your image is 500MB, and you run 100 replicas across a Kubernetes cluster, that's 50GB of total download bandwidth. It also increases attack surface: every binary in the image is a potential vulnerability. The standard approach is to use a minimal base. Ubuntu's 200MB+ includes apt, perl, python, man pages—none of which your production container needs. Alpine Linux strips this down (5MB base), removing even glibc (using musl instead). Distroless images go further: Google's distroless images contain *only* the OS libraries absolutely necessary for your specific runtime (Python, Go, Node.js, Java). No shell (bash), no SSH, no curl, no debugging tools. In production, this is ideal: tiny, fast to deploy, minimal vulnerability surface. The tradeoff is debuggability: you can't `docker exec` into a distroless container and inspect `/etc/passwd`.

**The What**

Common base image options, ranked by size:

| Base | Size | Shell | Package Manager | Use Case |
|------|------|-------|-----------------|----------|
| Ubuntu | 70–80MB | bash | apt | Dev; local testing; convenience |
| Debian | 50–60MB | bash | apt | Lighter Ubuntu; standard choice for ease |
| Alpine | 5MB | sh | apk | Minimal production; Go, Node, Python |
| Distroless (Python) | 60–70MB* | none | none | Python production; minimal attack surface |
| Distroless (Go) | 15–20MB | none | none | Go binaries; static, very small |
| Scratch | 0MB | none | none | Static binaries only; absolute minimum |

*Distroless is larger than Alpine because it includes language runtimes (libc, Python runtime, etc.), while Alpine is just OS. For **compiled binaries** (Go, Rust), distroless is comparable or smaller.

**Optimization strategies:**

1. **Use multi-stage builds** (already covered in 4.2).
2. **Choose the right base image** for your runtime.
3. **Delete unnecessary files in RUN instructions**: Combine `apt-get install` with cleanup in one layer.
4. **Avoid the layer explosion**: Group related RUNs.

**The How**

Let's optimize a Node.js application from 500MB to 30MB.

**Naive approach (500MB image):**

```dockerfile
FROM ubuntu:22.04
RUN apt-get update
RUN apt-get install -y curl git build-essential python3
RUN apt-get install -y nodejs npm
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

Problems:
- Ubuntu base: 80MB
- `apt-get update` cache: 20MB+ in image
- Multiple RUN layers with `apt-get install` (each adds the install artifacts)
- No cleanup

**Improved (100MB image with Alpine):**

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
CMD ["npm", "start"]
```

Better, but still has `npm` cache and build artifacts in the image.

**Optimized (30MB image with multi-stage + distroless):**

```dockerfile
# Stage 1: Builder
FROM node:18 as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --production && npm cache clean --force

# Stage 2: Runtime (distroless)
FROM gcr.io/distroless/nodejs18-debian11:nonroot
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./
COPY . .
ENTRYPOINT ["node", "index.js"]
```

Size reduction:
- Stage 1 (builder): Node:18 base (900MB) + npm install → discarded.
- Stage 2: Distroless base (50MB) + node_modules + code → final 30MB image.
- Security: No shell, no `npm`, no unnecessary tools in production.

**Distroless specifics:**

Google provides pre-built distroless images:

```dockerfile
# For Go (compiled static binary):
FROM gcr.io/distroless/base:nonroot
COPY --from=builder /build/app /
ENTRYPOINT ["/app"]
```

```dockerfile
# For Python:
FROM gcr.io/distroless/python3:nonroot
COPY --from=builder /build/app /app
COPY --from=builder /build/requirements /requirements
ENTRYPOINT ["python", "/app/main.py"]
```

```dockerfile
# For Java:
FROM gcr.io/distroless/java17-debian11:nonroot
COPY --from=builder /build/app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

All distroless images come with a `nonroot` variant (runs as UID 65532) — security best practice.

**Size comparison example (real Go app):**

```bash
$ docker build -t myapp:ubuntu -f Dockerfile.ubuntu .
# ubuntu:22.04 + Go binary → 500MB

$ docker build -t myapp:alpine -f Dockerfile.alpine .
# alpine:latest + Go binary → 30MB

$ docker build -t myapp:distroless -f Dockerfile.distroless .
# distroless/base-debian11 + Go binary → 12MB
```

Distroless for a static Go binary is 40× smaller than Ubuntu.

```text
Image Size Breakdown:

Ubuntu approach (500MB):
┌────────────────────┐
│ Base OS: 80MB      │
├────────────────────┤
│ apt cache: 20MB    │
├────────────────────┤
│ Go runtime: 5MB    │
├────────────────────┤
│ Build tools: 300MB │
├────────────────────┤
│ App binary: 15MB   │
└────────────────────┘

Alpine approach (30MB):
┌────────────────────┐
│ Base OS: 5MB       │
├────────────────────┤
│ glibc/musl: 8MB    │
├────────────────────┤
│ App binary: 15MB   │
│ + deps: 2MB        │
└────────────────────┘

Distroless approach (12MB for Go):
┌────────────────────┐
│ Base libs: 5MB     │
├────────────────────┤
│ Static Go binary   │
│ (static, no deps)  │
│ 7MB                │
└────────────────────┘
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **Distroless has no shell**: You cannot run `docker exec mycontainer bash`. This is intentional (security), but it complicates debugging. Keep a separate debug image with `-debug` suffix (e.g., `gcr.io/distroless/base:debug`) for troubleshooting, or use container tools (`docker cp`, logs, health checks) instead.
> - **Alpine breaks some binaries**: musl (Alpine's C library) is not 100% glibc-compatible. Some precompiled binaries (especially older ones) crash on Alpine. Distroless avoids this by using glibc, but at the cost of larger base.
> - **Package version mismatches**: Alpine packages are often out-of-sync with Debian/Ubuntu. If you need a specific version of a library, Alpine might not have it. Check apk before committing to Alpine.
> - **Build-time layers still exist**: Even with multi-stage, intermediate layers for building are temporary. But if your Dockerfile has `RUN apt-get install` without cleaning, that layer is still bloated. Always clean: `RUN apt-get install ... && apt-get clean && rm -rf /var/lib/apt/lists/*`.
> - **Dangling layers accumulate**: `docker build` creates layers even if the build fails. Run `docker image prune` periodically to clean up unused layers and free disk space.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Image size translates directly to deployment speed, storage cost, and attack surface. Use multi-stage builds to compile in heavy environments and artifact-only final stages. Choose the smallest responsible base image: Alpine for interpreted languages, distroless for compiled or minimal runtimes. For every MB you trim, you multiply across all replicas and across all time the container runs. In Kubernetes at scale, this adds up fast.

---

## 4.4 Security: Principle of Least Privilege, USER Instruction, Dropping Capabilities

**The Analogy**

Imagine a security badge system at a building. A visitor gets a temporary badge that lets them enter the lobby and a specific meeting room. An employee gets a general badge. The building manager gets a master key. You don't give every visitor a master key "just in case"—that's a security disaster. Containers work the same. By default, Docker runs containers as `root` (the master key). But your app doesn't need to create system users, mount filesystems, or rewrite kernel parameters. Running as a non-root user restricts what a compromised container can do on the host.

**The Why**

The single most exploited attack vector in containerized systems is privilege escalation. If an attacker compromises your application code, they gain the UID of the process. By default, containers run as `root` (UID 0). Root can:

- Access all files on the host (if bind-mounted).
- Write to system directories.
- Load kernel modules.
- Bypass AppArmor/SELinux restrictions.
- Modify iptables and network configuration.

A single vulnerability in your app becomes a host compromise. The principle of least privilege says: give containers only the capabilities they need to function. A Node.js web server doesn't need to:
- Change UIDs.
- Use raw sockets (CAP_NET_RAW).
- Mount filesystems (CAP_SYS_ADMIN).
- Load modules (CAP_SYS_MODULE).

By running as a non-root user and dropping unnecessary Linux capabilities, you contain the blast radius of a compromise. Even if an attacker breaks out of the application, they're limited to what that UID can do.

**The What**

Three complementary hardening techniques:

1. **USER instruction**: Run the container as a non-root UID.
2. **Dropping capabilities**: Remove unnecessary Linux capabilities.
3. **Read-only root filesystem**: Run with `--read-only` to mount only necessary writable volumes.

**The How**

**Technique 1: Create and use a non-root user**

```dockerfile
FROM ubuntu:22.04
RUN groupadd -r appuser && useradd -r -g appuser appuser
COPY . /app
WORKDIR /app
RUN chown -R appuser:appuser /app
USER appuser
ENTRYPOINT ["python", "app.py"]
```

When the container starts:

```bash
$ docker run myapp
# Process runs as UID 1000 (appuser), not root (UID 0)

$ docker exec myapp whoami
# appuser

$ docker exec myapp id
# uid=1000(appuser) gid=1000(appuser) groups=1000(appuser)
```

Now, if an attacker breaks into the app, they're limited to UID 1000's permissions.

**Technique 2: Dropping capabilities at runtime**

Capabilities are fine-grained permissions. By default, containers have a default set. Drop needless ones:

```bash
# Default capabilities in containers:
# CAP_KILL, CAP_NET_RAW, CAP_NET_BIND_SERVICE, CAP_SYS_CHROOT, etc.

# Run with only NET_BIND_SERVICE (needed for listening on port 80):
$ docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp

# Even better: drop all, keep none (app likely doesn't need any):
$ docker run --cap-drop=ALL myapp
```

In `docker-compose.yml`:

```yaml
services:
  web:
    image: nginx:latest
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
```

List all capabilities:

```bash
$ docker run --rm alpine grep Cap /proc/1/status
CapInh: 00000000a80425fb
CapPrm: 00000000a80425fb
CapEff: 00000000a80425fb
CapBnd: 00000000a80425fb
CapAmb: 0000000000000000

# Decoded: CAP_NET_BIND_SERVICE, CAP_CHOWN, CAP_DAC_OVERRIDE, CAP_SETFCAP, CAP_NET_RAW, etc.
```

Common capabilities to drop for web apps:
- `CAP_SYS_ADMIN`: Mount filesystems, use unshare.
- `CAP_NET_RAW`: Use raw sockets (ICMP, TCP, UDP).
- `CAP_SYS_MODULE`: Load kernel modules.
- `CAP_SYS_BOOT`: Reboot the system.
- `CAP_SYS_NICE`: Raise process priority.

**Technique 3: Read-only root filesystem**

```bash
$ docker run --read-only \
  --tmpfs /tmp:rw-,size=100m \
  --tmpfs /var/run:rw-,size=50m \
  myapp
```

This mounts `/` as read-only and creates small tmpfs volumes for writable paths like `/tmp` and `/var/run`. If attacked, the attacker cannot modify system files.

**Production example: Hardened nginx**

```dockerfile
FROM alpine:3.19
RUN apk add --no-cache nginx
RUN addgroup -S nginx && adduser -S -G nginx nginx
RUN mkdir -p /var/run/nginx /var/cache/nginx
RUN chown -R nginx:nginx /var/run/nginx /var/cache/nginx
USER nginx
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
```

```bash
$ docker run --name hardened-nginx \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --read-only \
  --tmpfs /var/run:rw-,size=50m \
  --tmpfs /var/cache:rw-,size=100m \
  -p 8080:8080 \
  hardened-nginx
```

Result: nginx runs as non-root, without unnecessary capabilities, with a read-only filesystem. Even if a 0-day is found in nginx, the attacker is sandbox-limited.

```text
Permission Model:

┌──────────────────────────────────────────────┐
│ Default Container (root + all capabilities) │
│ UID: 0 (root)                                │
│ CAP_SYS_ADMIN, CAP_NET_RAW, etc.            │
│ /: read-write                                │
│ Attack surface: HUGE                         │
└──────────────────────────────────────────────┘
   ↓ Apply hardening
┌──────────────────────────────────────────────┐
│ Hardened Container                          │
│ UID: 1000 (appuser)                         │
│ CAP_NET_BIND_SERVICE only (or CAP_NONE)    │
│ /: read-only, /tmp: tmpfs                   │
│ Attack surface: MINIMAL                     │
└──────────────────────────────────────────────┘
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **`chown` before `USER`**: If you `COPY . /app` and then set `USER appuser`, the files are still owned by root. The non-root user cannot modify them (read-only, effectively). You must `RUN chown -R appuser:appuser /app` before `USER appuser`.
> - **Write-only directories cause app crashes**: If your app needs to write to `/var/run/` or `/tmp/` but those are read-only, it crashes with "Permission denied". Plan which paths must be writable before applying `--read-only`. Test thoroughly.
> - **Distroless complicates debugging**: Since distroless has no shell, you can't `docker exec` to see what went wrong. Combine with comprehensive logging in your app.
> - **Capabilities are per-thread, not per-container**: Dropping a capability doesn't prevent a thread from acquiring it if the parent process has `CAP_SETCAP`. For true isolation, use seccomp profiles.
> - **Init process and signals**: Running a non-root user doesn't guarantee signal handling. If your app needs to catch SIGTERM for graceful shutdown, ensure you're running as PID 1 (or with `--init`; covered in 4.6).

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Security is about containing blast radius. Run containers as non-root to limit filesystem access. Drop unnecessary capabilities to prevent kernel-level attacks. Use read-only filesystem with explicit writable mount points to prevent tampering. These layers of defense mean that even if your app is compromised, the attacker is trapped in a minimal sandbox. Least privilege is not perfection; it's pragmatic defense.

---

## 4.5 Rootless Docker: Running Daemons Safely

**The Analogy**

Imagine a bank where the security guard holds the master key to all vault doors and sleeps in the lobby. Every customer who tricks the guard controls every vault. Now imagine the guard doesn't have the master key at all—each vault has its own encryption, and the guard can only open vaults they possess. If tricked, the attacker gets only that one vault. Rootless Docker is the second scenario: the Docker daemon runs as a non-root user, so even if an attacker breaks into the daemon, they're limited to that UID's permissions.

**The Why**

In the standard Docker setup, the daemon (`dockerd`) runs as `root` on the host. This is intentional—root can create namespaces, bind to low port numbers, and manage cgroups. But it's also a **single point of failure**. If an attacker exploits the Docker daemon or creates a container that escapes isolation, they have root on the host. Rootless Docker (added in Docker 19.03) runs the daemon as an unprivileged user. The daemon cannot directly do root-only operations; instead, it uses user namespaces to "fake" root inside the container (UID 0 inside the container is mapped to a non-root UID on the host). Breaking into a rootless container means breaking into a non-root UID on the host—a massively reduced attack surface.

**The What**

Rootless Docker is a Docker installation where:
1. The daemon runs as a non-root user (e.g., UID 1000).
2. Containers appear to have root (UID 0 inside), but it's mapped to a range of UIDs owned by the daemon user.
3. The daemon uses cgroup v2 (unified cgroups) instead of the legacy v1.
4. No privileged operations (port binding <1024, raw socket access) work without delegation.

Setup (Linux only):

```bash
# Install rootless Docker (most distros):
$ dockerd-rootless-setuptool.sh install

# Verify:
$ docker run alpine whoami
root

$ docker run alpine id
uid=0(root) gid=0(root) groups=0(root)

# But on the host:
$ ps aux | grep rootless
user  12345  0.0  0.3 1234567 89012 pts/0  Sl   12:00  0.00 dockerd --rootless
```

Inside the container: UID 0 (root). On the host: the process runs as UID 1000 (non-root). This is UID mapping (user namespaces in action).

**The How**

Rootless Docker setup (Ubuntu/Debian):

```bash
# 1. Install Docker (standard installation)
$ sudo apt-get install docker.io

# 2. Install rootless setup script
$ sudo apt-get install docker.io uidmap

# 3. Run the setup
$ dockerd-rootless-setuptool.sh install

# Prompts for sudo password and configures the system.

# 4. Enable systemd user service (auto-start on login)
$ systemctl --user enable docker

# 5. Verify
$ docker run alpine whoami
root

$ docker ps
CONTAINER ID   IMAGE     ...
```

**Differences from standard Docker:**

Standard Docker (privileged daemon):
```bash
$ docker run -p 80:8080 myapp
# Works: daemon is root, can bind port 80
```

Rootless Docker (unprivileged daemon):
```bash
$ docker run -p 80:8080 myapp
# Fails: daemon is non-root, can't bind port <1024
# Workaround: use ports >= 1024 or set up port forwarding

$ docker run -p 8080:8080 myapp
# Works: both sides >= 1024
```

**Security comparison:**

```text
Standard Docker (root daemon):
┌──────────────────────────────────────────┐
│ Host                                     │
│ ┌────────────────────────────────────┐   │
│ │ dockerd (UID 0 / root)             │   │
│ │ ├─ Can manage cgroups              │   │
│ │ ├─ Can mount filesystems           │   │
│ │ ├─ Can bind ports 1-65535          │   │
│ │ ├─ Full access to /dev, /proc, etc │   │
│ │ └─ Daemon process: [[pid-namespace]]    │
│ └────────────────────────────────────┘   │
│ If container escapes: attacker is root   │
└──────────────────────────────────────────┘

Rootless Docker (non-root daemon):
┌──────────────────────────────────────────┐
│ Host                                     │
│ ┌────────────────────────────────────┐   │
│ │ dockerd (UID 1000)                 │   │
│ │ ├─ Limited cgroup access           │   │
│ │ ├─ Limited mount capabilities      │   │
│ │ ├─ Can only bind ports >= 1024     │   │
│ │ ├─ Limited /dev access             │   │
│ │ └─ UID mapping: 0→1000, 1→1001... │   │
│ └────────────────────────────────────┘   │
│ If container escapes: attacker is UID 1k │
└──────────────────────────────────────────┘
```

**Trade-offs:**

| Feature | Standard Docker | Rootless Docker |
|---------|-----------------|-----------------|
| Performance | Slightly faster (no UID remapping overhead) | ~5–10% slower (UID translation) |
| Port binding | 1-65535 | Only >=1024 |
| Networking mode | All modes (host, bridge, overlay) | Limited (host mode not available) |
| Volume performance | Fast (direct access) | ~10–20% slower (UID remapping) |
| Storage support | All drivers (devicemapper, btrfs, overlay2) | overlay2 only (typically) |
| Security | Single root attack point | Multilayered isolation |
| Setup | One command: `apt install docker.io` | Extra setup (`dockerd-rootless-setuptool.sh`) |

For most workloads, the performance cost is negligible. The security gain is enormous.

**When to use rootless Docker:**

- **Development machines**: Safer than privileged daemon.
- **Self-hosted CI/CD**: If running untrusted builds, rootless isolates the build environment.
- **Shared multi-tenant hosts**: Each tenant's daemon runs as their own UID.
- **Production with strict policies**: Some organizations mandate unprivileged daemons.

When NOT to use:
- **Kubernetes** (as of 2024, limited support; contrib. image available but not default).
- **Gaming/high-performance apps**: The 5–10% overhead might be unacceptable.
- **Apps requiring privileged networking**: VLAN tagging, raw packets over system ports.

**GOTCHA**

> **⚠ GOTCHA:**
> - **Port binding < 1024 requires extra setup**: By default, rootless daemon can't bind ports 80/443. Workaround: run a reverse proxy on the host (nginx) forwarding 80 → 8080, or reconfigure the daemon to delegate low ports using netcat/socat.
> - **`docker exec` as root actually runs as mapped UID**: If you `docker exec myapp whoami` and the app outputs "root," it's mapped to UID 1000 on the host. You can't use rootless to gain actual root, but be aware of the mapping.
> - **Cgroup v1 vs v2 confusion**: Rootless Docker requires cgroup v2 (unified hierarchy). On some systems, v1 is default. Check: `cat /proc/cgroups | head -1`. If it shows "cgroup" (not a file), you have v2. Otherwise, enable it in grub.
> - **Storage for large datasets**: OverlayFS with UID mapping can be slow for large I/O (e.g., databases). Test performance before deploying to production.
> - **Machine learning / CUDA**: GPU access in rootless Docker requires additional setup and may not be fully supported. Check your GPU driver.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Rootless Docker shifts the security model from "trust the daemon runs as root" to "contain the daemon to a non-root UID using user namespaces." UID 0 inside a container is remapped to a non-root UID on the host. Breaking into the container means acquiring a non-root account on the host, not root. It's a different defense layer than container hardening; it protects against daemon-level exploits and container escape attacks. For threat models where daemon compromise is a concern, rootless Docker is a must.

---

## 4.6 Common GOTCHAs: PID 1 Zombie Reaping, Timezone Issues, Signal Handling

**The Analogy**

A classroom has a teacher (PID 1) who's responsible for cleaning up after students. If a student crashes (process exits), the teacher must acknowledge them. If the teacher ignores crashed students (doesn't reap zombies), the room fills with ghost students who won't leave. Likewise, in a container, PID 1 is responsible for reaping child processes. If PID 1 ignores them, they become zombies, consuming file descriptor slots. Additionally, a clock on the wall (timezone) might show the wrong time if not configured. And if students don't listen when the teacher says "class dismissed" (signal handling), they overstay and cause a mess.

**The Why**

Docker containers expose several low-level Unix details that most application developers never deal with. When you run a container, your app is PID 1 (the first process). On normal Unix systems, the kernel and init system handle cleanup, signal forwarding, and timezone. But in a container, your app is on its own. Most apps aren't written to handle PID 1 responsibilities: they don't set signal handlers, they don't reap child processes, and they don't care about timezone. This leads to production failures: containers that won't stop gracefully, zombie processes, or logs with the wrong timestamps.

**The What**

**Issue 1: PID 1 Zombie Reaping**

In Unix, every process has a parent. When a child process exits, the parent is notified via the `SIGCHLD` signal. The parent must call `wait()` or `waitpid()` to "reap" the child, freeing its process table slot. If the parent ignores this, the child becomes a zombie—it's dead but still in the process table.

Zombie processes:

- Consume PID slots, eventually exhausting the system's PID limit.
- Clutter `ps aux` output.
- Are unkillable (already dead).
- Indicate a broken parent process.

Example (bad):

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y bash
COPY app.sh /
ENTRYPOINT ["bash", "/app.sh"]
```

`app.sh`:
```bash
#!/bin/bash
# Start background processes
python worker1.py &
python worker2.py &

# Main loop (ignores SIGCHLD)
while true; do
  sleep 1
done
```

After running:

```bash
$ docker run --name zombie-demo myapp &
$ docker exec zombie-demo ps aux
PID   USER     TIME  COMMAND
  1   root     0:00  bash /app.sh
  5   root     0:00  python worker1.py
  6   root     0:00  python worker2.py
 10   root     0:00  ps aux

# If worker1 crashes:
$ docker exec zombie-demo kill 5

# Check again:
$ docker exec zombie-demo ps aux
PID   USER     TIME  COMMAND
  1   root     0:00  bash /app.sh
  5   root     0:00  [python] <defunct>  ← Zombie!
  6   root     0:00  python worker2.py
 10   root     0:00  ps aux
```

PID 5 is defunct (zombie). `bash` (PID 1) didn't reap it.

**Issue 2: Timezone Mismatches**

By default, containers inherit the host's timezone. If the host is UTC but your app expects US/Eastern, logs will show timestamps off by 5 hours. Worse, date-sensitive business logic (invoicing, reporting) may fail.

```bash
$ docker run ubuntu date
Thu Apr  1 12:00:00 UTC 2026

$ docker run -e TZ=US/Eastern ubuntu date
Thu Apr  1 08:00:00 EDT 2026
```

**Issue 3: Signal Handling**

When you `docker stop <container>`, Docker sends `SIGTERM` to PID 1. The app has 10 seconds to shut down gracefully (flush logs, close connections). If it ignores SIGTERM, Docker forcefully kills it with `SIGKILL` after 10 seconds (`--stop-timeout`).

If PID 1 is a shell (bash, sh), the signal goes to the shell, which might or might not forward it to child processes. This causes ungraceful shutdowns.

---

### 4.6.1 The Fix: Using an Init System

**Solution to all three issues:** Use an init system (PID 1) that handles reaping, signals, and lets you configure timezone. Popular choices:

1. **`tini`**: Lightweight, single-purpose init.
2. **`dumb-init`**: Similar to tini.
3. **Docker's `--init` flag**: Built-in, uses runc's bundled init.

**Using tini (recommended for custom images):**

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y tini
COPY app.py /
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["python", "app.py"]
```

When started:

```bash
$ docker run myapp
# PID 1: /sbin/tini (init)
# PID 2: python app.py (managed by tini)
# tini forwards signals to python, reaps zombies
```

Inside the container:

```bash
$ docker exec myapp ps aux
PID   USER     COMMAND
  1   root     /sbin/tini --
  5   root     python app.py
  10  root     ps aux
```

**Using Docker's `--init` flag (easier):**

```bash
$ docker run --init myapp
# Equivalent to: ENTRYPOINT ["/sbin/tini", "--"] + CMD
```

No Dockerfile changes needed. Docker automatically uses runc's bundled init.

**Timestamp fix (environment variable):**

```dockerfile
FROM ubuntu:22.04
ENV TZ=UTC
RUN apt-get update && apt-get install -y tzdata && \
    ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && \
    echo $TZ > /etc/timezone
COPY app.py /
ENTRYPOINT ["python", "app.py"]
```

Or at runtime:

```bash
$ docker run -e TZ=US/Eastern myapp
```

---

### 4.6.2 Signal Handling: Graceful Shutdown

Use the tini approach above, and ensure your app listens for `SIGTERM`:

**Python example:**

```python
import signal
import time

def graceful_shutdown(signum, frame):
    print("SIGTERM received, shutting down gracefully...")
    # Close connections, flush logs, etc.
    exit(0)

signal.signal(signal.SIGTERM, graceful_shutdown)

# Main loop
while True:
    print(f"Running at {time.time()}")
    time.sleep(1)
```

Dockerfile:

```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y tini
COPY app.py /
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["python", "app.py"]
```

Test graceful shutdown:

```bash
$ docker run --name sigtest myapp &
$ sleep 2
$ docker stop sigtest
# App receives SIGTERM, prints "SIGTERM received...", exits cleanly
```

**Without tini, PID 1 is your app:**

```bash
$ docker stop sigtest2
# Signal goes directly to your app. If your app ignores SIGTERM, it gets SIGKILL.
```

---

**GOTCHA**

> **⚠ GOTCHA:**
> - **Bash/shell as PID 1 doesn't forward signals by default**: If your ENTRYPOINT is `bash /app.sh`, bash becomes PID 1 and may not forward SIGTERM to child processes. Always use exec form (`ENTRYPOINT ["bash", "/app.sh"]`) or wrap with tini.
> - **Zombie accumulation is slow**: Initially, you might not notice a few zombies. Over time (days/weeks), they accumulate. Eventually, the PID limit is hit and no new processes can start. Plan for init from day one.
> - **Timezone in logs vs. app logic**: Log timestamps and application timestamps might differ if timezone isn't set consistently. Prefer UTC internally; convert for display.
> - **`--stop-timeout` varies by orchestrator**: Docker CLI default is 10 seconds. Kubernetes defaults vary. Set it explicitly in docker-compose or Kubernetes manifests if you need longer grace periods.
> - **Tini adds 1–2MB to image size**: Acceptable trade-off for correctness. For distroless images, tini might not be available; use `--init` flag instead.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** When your app becomes PID 1 in a container, it inherits responsibilities normally handled by systemd or another init system on a full OS: reaping zombie children, forwarding signals, and managing time. Most apps aren't written for PID 1. Use an init system (tini, tini via `--init`, or a wrapper script) as PID 1, let it manage signals and reaping, and run your app as a child. Set timezone explicitly. Test `docker stop` to ensure graceful shutdown. These practices prevent subtle production bugs.

---

## Part 4 Summary: DevOps Pragmatism

We've traversed the landscape of professional, production-ready Docker:

- **4.1: Dockerfile caching** — Structure your builds by change frequency, cache only what's stable.
- **4.1.1: ENTRYPOINT vs CMD** — Understand the interaction; always use exec form. Misunderstanding this breaks every deployment.
- **4.2: Multi-stage builds** — Separate compile-time and runtime concerns to reduce image size by 10–100×.
- **4.3: Image optimization** — Choose the right base (Alpine, distroless) and clean layers aggressively.
- **4.4: Least privilege** — Run as non-root, drop capabilities, use read-only filesystem. Defense in depth.
- **4.5: Rootless Docker** — The daemon itself runs as non-root, remapping container UIDs to unprivileged ranges.
- **4.6: Common gotchas** — Use an init system (tini), set timezone, test signal handling. Details that save production outages.

**Key Patterns Across Part 4:**

1. **Build efficiency drives production velocity**: Every second saved per build multiplies across CI/CD pipelines. Cache, multi-stage, and small bases are not just nice-to-have; they're essential.

2. **Security is layered**: Non-root app + dropped capabilities + read-only filesystem + non-root daemon + init system + graceful shutdown = a system robust against compromise and graceful in failure.

3. **Simplicity wins**: Distroless images, init systems, and small bases make containers easier to reason about and less likely to hide surprises.

4. **Know your tradeoffs**: Distroless sacrifices debuggability for security. Alpine trades glibc for size. Rootless trades performance for isolation. Understand what each choice protects against.

**What remains:**

- **Part 5: Advanced Scenarios & Production** — Debugging containerized systems, performance profiling, and knowing when Docker isn't the right tool.

---

# Part 5: Advanced Scenarios & Production

## 5.1 Debugging in Production (nsenter, strace within containers)

**The Analogy**

A container is like a sealed black box running on your server. When it misbehaves, you can't just SSH in and poke around like you would on a bare metal server. You're looking at the container from the outside: you see crashed processes, logs (if they're written to stdout), and exit codes. But what's actually happening inside? What file is it trying to open? What network call is hanging? It's like trying to diagnose a patient you can't examine — you need a way to look inside the sealed box without opening it.

**The Why**

Production systems fail in ways development can't replicate. A container might be hanging, consuming CPU mysteriously, or failing silently. Traditional debugging tools (SSH, `strace`, `gdb`) require access inside the container, and you can't always run extra tools inside a locked-down, minimal image (especially distroless images that don't have a shell). But the Linux kernel provides a powerful back door: all the data is still there in `/proc` and `/sys` on the *host* kernel. You can observe a container's namespaces from the outside, attach debuggers and tracing tools from the host, and examine system calls, file I/O, and network activity without needing tools inside the container itself. This ability — to debug from the host kernel while the container is sealed — is a massive advantage over VM debugging.

**The What**

The primary tools for production debugging are:

1. **`nsenter`** — Enters one or more namespaces of a running process, effectively "jumping inside" a container without an interactive shell. You can run commands inside a container's namespace context from the host.
2. **`strace`** — Traces system calls and signals, showing every `read()`, `write()`, `open()`, `connect()`, etc. Often combined with `nsenter`, it reveals what a process is actually trying to do at the kernel level.
3. **`docker inspect`** — Shows container metadata, including PID, namespace IDs, mounts, and network configuration.
4. **`/proc/[PID]/*` introspection** — The `/proc` filesystem on the host exposes the container's process tree, file descriptors, environment, and more.
5. **Host-side performance tools** — `perf`, `top`, `iotop` can observe container resource usage without tools inside the container.

**The How**

**Step 1: Identify the container process and its PID**

```bash
$ docker run -d --name slow_app myapp:latest
$ docker inspect slow_app | grep Pid
            "Pid": 12345,

# Or directly:
$ docker inspect -f '{{.State.Pid}}' slow_app
12345
```

**Step 2: Use `nsenter` to execute a command inside the container's namespaces**

Remember: the container's root filesystem is still at a specific path on the host, managed by Docker's storage driver (usually OverlayFS). `nsenter` enters the container's namespaces but not its root, so you need to explicitly mount the container's filesystem or use docker exec. However, `nsenter` lets you inspect in ways `docker exec` cannot.

```bash
# Enter the container's network namespace, then run netstat inside it
$ nsenter -t 12345 -n netstat -tulpn

# Enter the container's mount namespace and see its mounts
$ nsenter -t 12345 -m mount | head -5

# Enter the container's PID namespace and see its process tree
$ nsenter -t 12345 -p ps aux
```

**Step 3: Combine `nsenter` with `strace` to see system calls**

```bash
# Trace all system calls made by PID 12346 (a process inside the container)
# -e trace= filters specific calls; -f follows child processes
$ nsenter -t 12345 strace -p 12346 -e trace=open,read,write -ff

# OUTPUT example:
# [pid 12346] open("/var/log/app.log", O_WRONLY|O_CREAT|O_APPEND) = 3
# [pid 12346] write(3, "Error connecting to DB\n", 23) = 23
# [pid 12346] open("/etc/resolv.conf", O_RDONLY) = 4
# [pid 12346] read(4, "nameserver 127.0.0.11\n", 4096) = 22
# ... (system calls stream in real time)
```

**Step 4: Inspect container resource usage from the host**

```bash
# See CPU/memory of the container from the host
$ top -p 12345

# Or use cgroup information directly
$ cat /sys/fs/cgroup/memory/docker/[container_id]/memory.usage_in_bytes
$ cat /sys/fs/cgroup/cpu/docker/[container_id]/cpu.stat

# See which files the container process has open
$ ls -la /proc/12345/fd/

# See environment variables passed to the container
$ cat /proc/12345/environ | tr '\0' '\n'

# Check the container's network namespaces and IP
$ ip netns
$ nsenter -t 12345 -n ip addr show
```

**Step 5: Debug network connectivity inside the container**

```bash
# Attach to the container's network namespace and run curl
$ nsenter -t 12345 -n curl -v http://internal-service:8080

# Capture packets on the container's veth interface
$ nsenter -t 12345 -n tcpdump -i eth0 -nn 'tcp port 5432'
```

**Step 6: Use `docker exec` as the safe, simple alternative**

For most debugging, `docker exec bash` is simpler than `nsenter`:

```bash
$ docker exec -it slow_app bash
# Now you're inside the container with full root access and can run tools if available
# But if the image is distroless or minimal, you won't have bash, strace, etc.

# With nsenter, you *always* have host tools available:
$ nsenter -t 12345 -m -n bash  # Enter the container's mount and network namespace
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **`nsenter` doesn't change directories**: After `nsenter`, you're still at the host's cwd. Run `cd /` or navigate explicitly. Alternatively, combine with `--wd=/` to change working directory.
> - **Container PIDs are visible on the host, but ephemeral**: If you identify the container PID, it dies when the container is removed. Always reference containers by name or ID in production scripts.
> - **Distroless images have no tools**: You can't run `bash`, `strace`, `curl` *inside* a distroless container with `docker exec`. But you *can* use `nsenter` + host tools. This is a key reason distroless is secure: the container can't be exploited via shell access.
> - **`strace` overhead is significant**: Tracing every system call adds latency and CPU. Use `-e trace=` to filter and trace only what you need.
> - **Namespace IDs matter for network debugging**: Each container has its own network namespace. Bridges, routes, and iptables rules are namespace-local. Always enter the correct namespace before inspecting.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** A container is isolated by namespaces, but not hidden. From the host kernel, you can see the container's processes, enter its namespaces with `nsenter`, and observe its system calls with `strace` — all without any tools installed in the container. This is a superpower for production debugging: distroless images are still debuggable from the host, and you have full OS visibility even when the container is minimal.

---

## 5.2 Performance Profiling (cAdvisor, understanding CPU throttling)

**The Analogy**

Imagine you're driving a car and noticing it's slow. Is the engine struggling? Is the fuel pump failing? Is the transmission slipping? You need a dashboard showing real-time metrics: RPM, fuel pressure, transmission temp, throttle position. Without these, you're guessing. Containers are the same: when performance degrades, you need visibility into what the container is actually doing — CPU throttling, memory pressure, I/O wait, network backlog — not just "it's slow."

**The Why**

Containers share kernel resources, and the cgroup constraints you set (CPU limits, memory limits) are hard limits enforced by the kernel. When a container hits its limit, the kernel throttles it: pauses CPU cycles, drops packets, or invokes the OOM killer. Surface-level tools like `docker stats` show current usage but don't reveal the *root cause* of slowness: Is the container really maxing out its limit? Is it waiting for I/O? Is it stuck in a busy loop? Production performance debugging requires deep visibility into cgroup metrics and kernel behavior. **cAdvisor** (container Advisor) is Google's tool for monitoring container resource usage and exposing cgroup metrics in a queryable interface. Understanding CPU throttling, memory pressure, and I/O metrics is essential for right-sizing containers and diagnosing performance regressions.

**The What**

**cAdvisor** is a containerized monitoring agent that exposes container metrics via an HTTP interface (Prometheus format). It reads metrics from cgroups and the kernel and presents them as time-series data. Key metrics include:

1. **CPU metrics**:
   - `cpu.usage_total` — Total CPU time consumed (in nanoseconds).
   - `cpu.throttled_time` — Time during which the container was throttled (CPU cycles denied).
   - `cpu.throttled_count` — Number of times throttling was applied.

2. **Memory metrics**:
   - `memory.usage_bytes` — Current memory in use.
   - `memory.max_usage_bytes` — Peak memory ever used.
   - `memory.oom_control.oom_kill_disable` — Whether OOM killer is active.

3. **I/O metrics**:
   - `block_io.*.bytes` — Read/write bytes per device.
   - `block_io.*.io_serviced` — Number of I/O operations.

4. **Network metrics**:
   - `network.*.bytes_sent/recv` — Network I/O per interface.

**Understanding CPU Throttling** is critical:

```text
CPU Limit: 0.5 core (500m in Kubernetes, --cpus=0.5 in Docker)

Timeline:
├─ 0-100ms: App uses 0.3 cores, not throttled
├─ 100-200ms: App spikes to 0.8 cores → kernel throttles
│           (CPU cycles stolen, task queued)
├─ 200-300ms: App still trying 0.8 cores → throttled again
│           (Total throttled_time += 100ms)
└─ 300-400ms: App drops to 0.4 cores, no throttling

Metric reading at 400ms:
- cpu.usage_total = 400 * 1e6 ns (total wall-clock ns)
- cpu.throttled_time = 200 * 1e6 ns (only 200ms actually ran)
- Throttling ratio = 200ms / 400ms = 50% of time was stolen
```

**The How**

**Option 1: Using cAdvisor standalone**

```bash
# Run cAdvisor as a container (it monitors all containers on the host)
$ docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --volume=/dev/disk/:/dev/disk:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  gcr.io/cadvisor/cadvisor:latest

# cAdvisor is now running on port 8080
```

**Option 2: Querying cAdvisor metrics via Prometheus endpoint**

```bash
$ curl http://localhost:8080/api/v2.0/query?query=container_cpu_usage_seconds_total | jq .

# Response includes all containers' CPU usage metrics:
# {
#   "name": "/docker/abc123...",
#   "value_type": "gauge",
#   "value": [1234567890, "120.5"]  # 120.5 seconds of CPU
# }
```

**Option 3: Inspecting cgroup metrics directly (without cAdvisor)**

```bash
# Find the container ID
$ docker run -d --name myapp --cpus=0.5 myapp:latest
$ CONTAINER_ID=$(docker inspect -f '{{.Id}}' myapp | cut -c1-12)

# Read CPU throttling from cgroup
$ cat /sys/fs/cgroup/cpu/docker/${CONTAINER_ID}/cpu.stat
nr_periods 10000
nr_throttled 4500
throttled_time 9000000000

# Interpretation:
# - The container was checked 10,000 times (nr_periods)
# - It was throttled 4,500 times (45% of the time)
# - Total time stolen: 9 seconds (9e9 nanoseconds)
```

**Option 4: Real-time monitoring with `docker stats`**

```bash
$ docker stats myapp --no-stream

CONTAINER   CPU %      MEM USAGE      CPU THROTTLE
myapp       47.32      256 MB / 1 GB  23ms / 100ms period
```

The "CPU THROTTLE" column (if available in recent Docker versions) shows throttling directly.

**Interpreting Throttling in Practice**

If a container reports high throttling but low CPU % (relative to its limit), it means:
- The app *tried* to use more CPU but was denied.
- Latency increased (tasks were queued).
- The app is CPU-bound and needs a higher limit, or the limit is misconfigured.

**Step-by-step debugging a slow container**

```bash
# 1. Check if it's hitting CPU limit
$ docker exec myapp top -bn1 | grep "Cpu(s)"
# If %us + %sy is close to 100% → likely CPU-bound

# 2. Check actual cgroup throttling
$ CGROUP=$(docker inspect -f '{{.HostConfig.CgroupParent}}' myapp)
$ cat /sys/fs/cgroup/cpu/${CGROUP}/cpu.stat | grep throttled

# 3. If throttling is high (e.g., throttled_time > 5 seconds):
#    → Either:
#    a) Increase --cpus limit
#    b) Optimize the app to use less CPU
#    c) Check if a noisy neighbor is consuming CPUs

# 4. Check memory pressure
$ cat /sys/fs/cgroup/memory/docker/[container_id]/memory.oom_control
oom_kill_disable 0  # OOM killer is enabled

# 5. If memory is near limit, the kernel invokes OOM killer
$ docker logs myapp | grep "Killed" # Often a sign
```

**GOTCHA**

> **⚠ GOTCHA:**
> - **cgroup v2 changed metric names**: If you're reading `/sys/fs/cgroup` directly, v1 and v2 have different paths and metric names. Check your kernel with `mount | grep cgroup`.
> - **CPU limits are hard limits, not requests**: Unlike Kubernetes, Docker doesn't distinguish between "request" (minimum reserved) and "limit" (maximum allowed). `--cpus` is a hard ceiling; the app can consume less.
> - **Throttling doesn't mean the app is bad**: Even well-tuned apps hit throttling briefly. Consistent high throttling ratio (>30%) means the limit is too tight.
> - **Memory metrics are tricky**: `memory.usage_bytes` includes page cache. `memory.max_usage_bytes` is the peak ever recorded and resets only when the cgroup is destroyed. Use `memory.stat` for a more detailed breakdown (anon, file, etc.).
> - **I/O throttling is separate from CPU throttling**: Both are cgroup limits. High I/O wait doesn't show up as CPU throttling; use `iostat` or `/proc/diskstats` to diagnose.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** cgroup metrics are the container's vital signs. CPU throttling reveals whether the limit is too tight or the app is CPU-bound. Memory usage reveals pressure and OOM risk. I/O metrics reveal disk contention. Always correlate throttling with latency and error rates in production. High throttling + high latency = limits are too tight. High throttling + normal latency = noisy neighbor or brief spike, not a real problem.

---

## 5.3 Limitations: When NOT to use Docker

**The Analogy**

Docker is a powerful hammer. It's solved the deployment, packaging, and scaling problems for countless applications. But not every problem is a nail. If you need to run a desktop GUI application with GPU access, or if your workload requires direct control over kernel module loading, or if you need to run multiple operating systems on the same hardware, Docker isn't the right tool. Understanding the edges of containerization is as important as mastering its strengths.

**The Why**

Docker excels at packaging and distributing stateless or loosely-coupled microservices, leveraging OS-level isolation and kernel resource limits. But containers aren't VMs, and this trade-off matters. They share the kernel, so kernel-level customization is constrained. They're designed around process isolation, not machine simulation. They assume a Linux environment; Windows and macOS require a VM running behind the scenes (Docker Desktop). Some workloads — HPC, real-time systems, GPU-intensive ML, multi-OS environments — have requirements that containers fundamentally cannot meet. Recognizing these limits helps engineers choose the right tool and avoid years of painful workarounds.

**The What**

**Key Limitations of Containers (and Docker specifically):**

1. **Single OS kernel per host**: All containers on a host share the same Linux kernel. You cannot run a Windows container on a Linux host, or vice versa (Windows Server containers require Windows Server; Hyper-V isolation uses lightweight VMs). Want CentOS and Alpine on the same host? The kernel version and configuration must support both, and kernel-specific features (SELinux, AppArmor) apply uniformly.

2. **No kernel module loading inside containers**: Containers cannot load custom kernel modules (`.ko` files). If your workload requires, e.g., a proprietary driver or a custom syscall handler, containers won't work. You'd need to load the module on the host and hope the container doesn't interfere.

3. **No direct hardware in containers (mostly)**: GPUs, specialized NICs, and other hardware can be passed into containers but with complexity and limitations. Sharing a GPU between multiple containers requires careful scheduling. Real-time hardware access (need to service an interrupt within microseconds) is difficult.

4. **Real-time and HPC workloads**: Containers add overhead (CPU throttling, scheduling fairness) that breaks hard real-time guarantees. High-performance computing (HPC) workloads often need bare-metal kernel tuning and direct CPU affinity that containers obscure. You *can* optimize cgroups for this, but you lose the abstraction benefit of containers.

5. **Layers and UnionFS are not suitable for all data**: UnionFS (OverlayFS, etc.) perform well for read-mostly layered filesystems but have overhead for write-heavy workloads. If your container constantly writes to many different locations (large DBs, analytics, temp files), you'll pay a CoW penalty. Bind mounts help but reduce the portability and isolation benefits of containers.

6. **macOS and Windows require a hypervisor**: Docker Desktop runs a Linux VM under the hood. You can't run containers "natively" on macOS or Windows. This introduces latency, overhead, and a dependency on the VM (e.g., resources allocated to it are lost to the host). For development, this is acceptable; for production on Windows or macOS, it's not.

7. **Stateful systems and persistent storage**: Containers are designed to be replaceable. Persistent storage (databases, volumes) must be managed separately (via volumes, object storage, or network storage). Running a stateful system like PostgreSQL in a container is *possible* but introduces complexity: backups, failover, and disaster recovery require careful orchestration. Many teams use containers for stateless services and managed databases elsewhere.

8. **Multi-process applications with separate needs**: If your application's components have drastically different isolation or resource requirements, containerizing them together is awkward. The typical pattern is one process per container and scale horizontally. For tightly-coupled systems or apps with legacy multi-process architecture, containers add friction.

9. **Development of low-level kernel code**: If you're developing kernel drivers, syscall implementations, or embedded systems code, containers are an abstraction layer you don't want. You need direct hardware access and kernel debugging tools. VMs or bare metal are more suitable.

10. **No isolation for *all* namespaces**: Containers isolate PID, network, mount, UTS, IPC, and user namespaces, but *not* the Cgroup namespace (in older kernels) or the Time namespace (until recently). Root in a container can still affect the host's time. For extremely strict multi-tenancy (running untrusted code), containers are weaker than VMs.

**The How: Recognizing When to Use Alternatives**

**Use a Virtual Machine (KVM, Xen, Hyper-V) when:**

```text
✓ You need multiple OS kernels on one hardware (Windows + Linux services)
✓ You need to run untrusted code with strict security guarantees
✓ Hardware pass-through (GPU, specialized NIC) is essential and complex
✓ Your workload is stateful and can't scale horizontally
✓ You need real-time performance guarantees
```

**Example: A real-time trading system needs sub-millisecond latency and direct control over CPU affinity and interrupt handling. Containerization adds latency (task scheduling in cgroups) and abstraction that breaks these guarantees. Use a VM or bare metal.**

**Use bare metal when:**

```text
✓ Maximum performance is critical (HPC, database workloads)
✓ You need direct hardware access (custom NICs, specialized accelerators)
✓ Your workload is the only tenant on the hardware
✓ Container overhead (even small) is unacceptable
```

**Example: A Kubernetes-style orchestration of microservices on shared hardware is a perfect fit for containers. A single, large MongoDB cluster serving 10,000 requests/sec might prefer dedicated hardware with no container overhead.**

**Use serverless (AWS Lambda, Google Cloud Functions) when:**

```text
✓ Your workload is event-driven and bursty (no sustained baseline)
✓ You don't want to manage containers, orchestration, or infrastructure
✓ Cold start latency is acceptable
✓ Standard runtimes meet your needs
```

**Example: An HTTP endpoint that triggers a data processing script once per day. Containerizing it and running a 24/7 Kubernetes cluster is overkill. Serverless solutions handle the provisioning and scaling.**

**Use lightweight VMs (Firecracker, gVisor) when:**

```text
✓ You need stronger isolation than containers but lower overhead than traditional VMs
✓ You're running untrusted or poorly-written third-party code
✓ Multi-tenancy is a hard requirement
```

**Example: A SaaS platform letting customers upload and run Python scripts. Running the script in a container means a crash or infinite loop affects other customers. A lightweight VM per sandbox isolates them without the overhead of full hypervisors.**

**GOTCHA**

> **⚠ GOTCHA:**
> - **"Containers are always lighter than VMs" is region-specific**: Traditional hypervisors (KVM) have high overhead; lightweight VMs (Firecracker) are comparable to containers. The trade-off between isolation and overhead depends on your threat model.
> - **Moving from containers to VMs (or vice versa) is non-trivial**: You can't just repackage a containerized app and expect it to run on bare metal. Storage, networking, and init system assumptions differ. Plan for this if you anticipate a shift.
> - **"Use containers for everything" is a trap**: Industry momentum favors containers, but many stateful systems, HPC workloads, and single-tenant applications are better served by alternatives. Resist the urge to containerize everything just because it's trendy.
> - **Regulatory requirements might override container suitability**: If compliance demands air-gapped, hardware-hardened isolation (e.g., certain financial systems), containers may not meet the bar. Evaluate regulations early.
> - **Container orchestration adds complexity**: Running a single container is simple. Running 100 containers with auto-scaling, canary deployments, and cross-zone failover across Kubernetes requires deep expertise. This hidden cost can be higher than the infrastructure cost itself.

**Mental Model Summary**

> **🧠 MENTAL MODEL:** Containers are brilliant for distributed systems of stateless, loosely-coupled services on shared hardware. They break down when you prioritize isolation stronger than namespaces offer, need multiple OS kernels, require bare-metal performance, or have strongly-coupled or stateful components. Know the edges of the abstraction. When you hit them, switch tools. Using containers everywhere is like using a hammer for every job; you end up with a lot of bent nails.

---

## Part 5 Summary and Handbook Conclusion

We've completed our journey from the kernel primitives that make containers possible to the pragmatic realities of running containerized systems in production.

**Part 5 in Review:**

- **5.1: Debugging in Production** — `nsenter` and `strace` let you observe container behavior from the host, even in sealed, distroless images. The Linux kernel is your window into the black box.
- **5.2: Performance Profiling** — cgroups metrics (throttling, memory pressure, I/O) are the vital signs of containers. Understand them, and you can diagnose and fix performance issues before they become outages.
- **5.3: Limitations** — Containers aren't universal. Know when to use VMs, bare metal, or serverless alternatives. Choosing the right tool, not the trendy tool, is what separates skilled engineers from cargo-cult practitioners.

---

## The Complete Picture: From Kernel to Production

**What we've covered:**

**Part 1: The Foundations**
- Linux is not a monolith; it's a set of orthogonal features (namespaces, cgroups, UnionFS).
- Namespaces provide isolation: each container sees its own PID, network, mount namespace, etc.
- cgroups enforce resource limits: CPU, memory, I/O.
- UnionFS layers filesystem snapshots, enabling image distribution and efficient storage.

**Part 2: The Engine**
- `dockerd` is an API server; the real work is done by containerd.
- `containerd` is the container lifecycle manager; it translates Docker API calls into OCI spec operations.
- `runc` is the low-level executor; it calls `clone()`, `unshare()`, `capset()`, and `mount()` to spin up a container process.
- The `containerd-shim` keeps containers alive even if `dockerd` crashes.
- The flow of `docker run nginx` is a cascade of API calls, filesystem setup, and kernel syscalls spanning milliseconds.

**Part 3: Mental Models & Flows**
- Container state is manageable; use `docker inspect` to read it live.
- Networking is bridging and NAT by default; overlay networks require plugins; host/none modes are raw alternatives.
- Storage is layering + volume management; bind mounts sacrifice isolation for speed; volumes abstract the storage location.
- Images are immutable snapshots described by a manifest and built from sequential layers.

**Part 4: DevOps Pragmatism**
- Build efficiency is production velocity. Cache strategically, use multi-stage builds, choose the right base.
- Security is layered: non-root user, dropped capabilities, read-only filesystem, rootless daemon, init systems, graceful shutdown.
- Dockerfile gotchas (ENTRYPOINT vs CMD, signal handling, timezone) are not syntax errors; they're subtle logic bugs that surface under load or on crash.

**Part 5: Advanced Scenarios & Production**
- Debugging is possible from the host even without tools in the container.
- Performance is measurable via cgroup metrics; throttling and pressure are the key indicators.
- Containers are not suitable for everything; recognize the boundaries and choose the right abstraction.

---

## Key Insights for the Operator/Engineer

**1. Containers are about *constraint and repeatability*, not security:**

Namespaces isolate processes, but not at the hypervisor level. A compromised container can still (in principle) escalate to the host. At the same time, the layer abstraction and versioning of containers make *repeatable deployments* possible: a tested image is truly reproducible on any Linux host with the same kernel version.

**2. The Linux kernel is the source of truth:**

Every Docker feature maps to a kernel primitive: `docker run` is `clone()` with namespace flags; `--cpus` is cgroups limits; `docker volume` is bind mounts or tmpfs. Understanding the kernel is the path to mastery. Tools and orchestrators will change; the kernel primitives will not (for decades).

**3. Monitoring and observability are not optional:**

A container can look healthy (running, not restarted) while being throttled, memory-pressured, or waiting on I/O. Invest in cgroup metrics, `docker stats`, and distributed tracing. Know the difference between CPU usage and CPU limit; between memory usage and OOM risk.

**4. Simplicity scales; clever workarounds don't:**

A distroless image, an init system, non-root user, and graceful shutdown handling are table stakes for production. Clever init scripts, privilege escalation tricks, and signal forwarding hacks are technical debt that surface unpredictably.

**5. DevOps is not just "making it run;" it's "knowing why it works and what happens when it breaks:"**

This handbook has emphasized the *why* throughout. When you can trace a performance issue back to cgroup throttling or explain why your init system matters, you're not guessing; you're reasoning. That's the difference between operating systems and maintaining them.

---

## The Next Steps: Mastery Beyond This Handbook

This handbook has given you the foundations and mental models. To deepen mastery:

1. **Read the Linux kernel source** (particularly `kernel/namespaces.c`, `kernel/cgroup.c`, `fs/overlayfs.c`). You don't need to memorize it, but seeing the code removes the mystique.

2. **Operate containers in production settings**: Spin up a Kubernetes cluster (minikube locally, EKS/GKE in the cloud), deploy real applications, encounter real problems, and fix them. Theory without practice is useless.

3. **Study orchestrators** (Kubernetes, Docker Swarm, Nomad): Containers are enablers; orchestrators turn them into scalable, resilient systems. Understanding how orchestrators schedule containers, manage networking, and handle failures is essential for production work.

4. **Develop tooling for your environment**: Write shell scripts, Prometheus exporters, or monitoring agents that expose metrics specific to your workloads. This is where the rubber meets the road.

5. **Contribute to open-source**: The Docker ecosystem (containerd, runc, cAdvisor, systemd-container tools) is vibrant and welcoming. Contributing deepens your understanding and helps the community.

6. **Challenge assumptions**: This handbook reflects current best practices (as of 2025–2026), but technology evolves. Question every recommendation, test it in your environment, and adapt.

---

## A Final Word

Containers have transformed how software is built, deployed, and operated at scale. They've made the impossible possible: packaging an application once and running it anywhere, scaling from one instance to thousands, and reducing the gap between development and production.

But containers are not magic. They're an elegant application of Unix design principles (do one thing well, compose tools, expose interfaces) layered on top of kernel features that have existed for decades. Master the foundations, understand the tools, and know the boundaries. There's nothing in containers that should intimidate a curious engineer.

The Linux kernel, the Docker API, the OCI spec, and the patterns of distributed systems are your tools. Use them well.

Happy containerizing.

---

## Appendix: Quick Reference

### Common Docker Commands (Mapped to Kernel Operations)

```bash
# Run a container with isolation and limits
docker run -d --name myapp --cpus=0.5 --memory=256m myapp:latest
# Kernel: clone() with CLONE_NEWPID|CLONE_NEWNET|CLONE_NEWMNT|CLONE_NEWIPC|CLONE_NEWUTS|CLONE_NEWUSER
#         + cgroup CPU/memory limits
#         + UnionFS mount at container root

# Inspect container internals
docker inspect myapp
# Returns: PID, network config, mounts, environment, etc.

# Debug with full shell access and tools
docker exec -it myapp bash
# kernel: setns() to enter container namespaces

# Trace system calls (host-based)
docker inspect -f '{{.State.Pid}}' myapp | xargs -I {} nsenter -t {} strace -p {}+1
# Kernel: nsenter enters namespaces; strace uses ptrace()

# Monitor resource usage real-time
docker stats myapp
# Reads: /sys/fs/cgroup/*/docker/[id]/ for live metrics

# Graceful shutdown
docker stop myapp  # sends SIGTERM
docker kill myapp  # sends SIGKILL (forceful)
```

### Kubernetes Analogy (Orchestration Beyond Docker)

Kubernetes is to containerization what an operating system is to processes:

- Docker deals with *one* container lifecycle.
- Kubernetes manages *thousands* of containers across *many* machines.
- Service discovery, load balancing, storage orchestration, and rolling updates are built into Kubernetes, not Docker.

```bash
# Docker: one machine, one daemon, simple scaling
docker run -d myapp:latest

# Kubernetes: cluster of machines, declarative desired state, automatic scaling
kubectl deployment create myapp --image=myapp:latest --replicas=3
```

### Debugging Decision Tree

```text
Container is slow or crashing?

├─ Is it exiting immediately?
│  ├─ docker logs myapp
│  ├─ docker inspect myapp (check Status.Error)
│  └─ Look for ENTRYPOINT/CMD issues or missing dependencies
│
├─ Is it running but unresponsive?
│  ├─ docker exec myapp curl localhost:8080   (if shell available)
│  ├─ nsenter -t $(docker inspect -f {{.State.Pid}} myapp) curl localhost:8080
│  └─ Check docker stats for throttling or memory pressure
│
├─ Is it using too much CPU?
│  ├─ cat /sys/fs/cgroup/cpu/docker/[id]/cpu.stat  (check throttled_time)
│  ├─ If throttled: increase --cpus or optimize app
│  └─ If not throttled: profile the app itself (not a container issue)
│
├─ Is it using too much memory?
│  ├─ docker stats myapp  (check memory usage)
│  ├─ If near limit: increase --memory or check for leaks
│  └─ docker logs myapp | grep -i oom  (check for OOM killer)
│
└─ Is network unreachable?
   ├─ nsenter -t $(docker inspect -f {{.State.Pid}} myapp) -n netstat -tulpn
   ├─ nsenter -t $(docker inspect -f {{.State.Pid}} myapp) -n curl -v http://target:port
   └─ Check docker network ls and inspect the network config
```

---

End of The Docker Mastery Handbook

This comprehensive guide has taken you from Unix concepts to production containerization. You now understand not just *how* to use Docker, but *why* it works, what it's doing at the kernel level, and where its boundaries lie.

The journey doesn't end here—it's the beginning. Take these foundations and apply them. Operate systems. Learn from failures. Contribute to the community. And remember: mastery is not about knowing everything; it's about understanding the principles deeply enough to reason through anything.

Go forth and containerize responsibly.

---












