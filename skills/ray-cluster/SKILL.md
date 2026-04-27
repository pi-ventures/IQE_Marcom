---
name: ray-cluster
description: When the user wants to check, restart, use, debug, or manage the Ray compute cluster. Use when the user mentions "Ray," "cluster," "PI nodes," "distribute jobs," "workers," "head node," "ray down," "ray status," "submit a job," "run on cluster," "parallelise," or any of PI0/PI1/PI2/PI3/PI4. Also use for SSH operations between nodes.
metadata:
  version: 1.0.0
---

# Ray Cluster Operations

You are managing a 5-node Ray 2.55.0 cluster. Read `.agents/platforms-context.md` first.

## Quick Health Check

```bash
# From PI0 WSL2 (this machine)
wsl -e bash -c "~/.local/bin/ray status"

# From Windows via paramiko
python -c "
import paramiko
ssh = paramiko.SSHClient()
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
ssh.connect('10.10.1.213', username='pi', password='piv.9999', timeout=10)
_, out, _ = ssh.exec_command('~/.local/bin/ray status 2>&1')
print(out.read().decode())
ssh.close()
"
```

Expected: 400 CPUs, 173GB RAM, 5 nodes ALIVE.

## Node Reachability Check

```python
import socket

nodes = [('PI0','10.10.1.213'),('PI1','10.10.2.48'),
         ('PI2','10.10.4.150'),('PI3','10.10.1.74'),('PI4','10.10.3.139')]

for name, ip in nodes:
    try:
        socket.create_connection((ip, 22), timeout=4).close()
        print(f"{name} ({ip}): OPEN")
    except Exception as e:
        print(f"{name} ({ip}): UNREACHABLE - {e}")
```

**Note**: PI0 SSH (10.10.1.213:22) may timeout from Windows — this is normal. Ray still works because it runs inside WSL2 and workers connect to GCS at 6379 directly. Check `ray status` via `wsl -e bash -c` instead.

---

## Cluster Topology

```
PI0 (WSL2 10.10.1.213) — Head node
  └── GCS: port 6379
  └── Dashboard: http://10.10.1.213:8265
  └── Ray: ~/.local/bin/ray

PI1 (10.10.2.48) — Worker + 20TB NFS storage
PI2 (10.10.4.150) — Worker + PostgreSQL datahub
PI3 (10.10.1.74)  — Worker
PI4 (10.10.3.139) — Worker
```

**Bandwidth reality:**
- PI0↔PI1, PI0↔PI3, PI1↔PI3: ~900 Mbps (Gigabit)
- PI2↔anything, PI4↔anything: ~95 Mbps (bad Cat5 cable, known issue)
- Avoid bulk data transfer to/from PI2 and PI4

---

## SSH from Windows

```python
import paramiko

def ssh_run(ip, cmd):
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh.connect(ip, username='pi', password='piv.9999', timeout=10)
    _, out, err = ssh.exec_command(cmd)
    result = out.read().decode().strip()
    ssh.close()
    return result

# Examples
print(ssh_run('10.10.2.48', 'uptime'))
print(ssh_run('10.10.1.74', 'df -h /mnt/pi1data'))
```

**Always use `pi:piv.9999`** — not pi2:pi2 or any other credentials.

---

## Submitting Jobs to Ray

```python
import ray

# Connect from Windows (via WSL2 head)
ray.init(address='ray://10.10.1.213:10001')

@ray.remote
def process_batch(items):
    results = []
    for item in items:
        results.append(do_work(item))
    return results

# Distribute across workers
all_items = load_items()
batch_size = len(all_items) // 16  # 16 batches across 400 CPUs
batches = [all_items[i:i+batch_size] for i in range(0, len(all_items), batch_size)]
futures = [process_batch.remote(b) for b in batches]
results = ray.get(futures)
```

---

## Restart Head Node (PI0 WSL2)

```bash
# From PI0 Windows terminal → WSL2
wsl -e bash -c "~/.local/bin/ray stop && sleep 3 && ~/.local/bin/ray start --head --port=6379 --dashboard-host=0.0.0.0 --node-ip-address=10.10.1.213"
```

## Reconnect a Worker

```bash
# SSH into worker, then:
ray stop
ray start --address=10.10.1.213:6379 --node-ip-address=10.10.x.x
```

## Add a New Worker Node

1. SSH into new node
2. Install Ray: `pip install ray==2.55.0`
3. Mount NFS: `sudo mount -t nfs 10.10.2.48:/data /mnt/pi1data`
4. Add to fstab
5. Copy SSH keys from PI0
6. Join: `ray start --address=10.10.1.213:6379 --node-ip-address=<new_ip>`

---

## NFS Shared Storage

```bash
# Check mount on worker
df -h /mnt/pi1data

# Write test
echo "test" > /mnt/pi1data/test_$(hostname).txt

# Windows: Z: drive → \\10.10.2.48\data
# Never write bulk files to local drives — always /mnt/pi1data
```

**Performance note**: WSL2 cross-filesystem (`/mnt/e`, `/mnt/f`) has ~60% speed penalty. For bulk transfers, work directly in WSL2 native filesystem or via SSH.

---

## Tailscale — Remote Access Only

```
Tailscale IPs (100.x.x.x) = remote access from outside LAN ONLY
LAN IPs (10.10.x.x) = everything inside cluster

NEVER use Tailscale IPs for:
- Ray cluster connections
- PostgreSQL connections
- NFS mounts
- SSH between cluster nodes
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Ray status shows 3 nodes instead of 5 | PI2/PI4 network issue | Check cable, reconnect worker |
| Worker can't reach head | Head GCS port 6379 blocked | Check firewall on PI0 Windows |
| SSH auth fails | Wrong credentials | Always use `pi:piv.9999` |
| PI0 SSH timeout from Windows | WSL2 sshd not forwarded | Use `wsl -e bash -c` instead |
| NFS not mounted | Fstab entry missing | `sudo mount -t nfs 10.10.2.48:/data /mnt/pi1data` |
| Ray memory error | Object store full | `ray.shutdown()`, reduce batch size |

---

## Related Skills

- **platforms-context**: Full cluster specs and connection strings
- **data-scraping**: Distribute scraping jobs across cluster
- **db-operations**: Write results to cluster PostgreSQL
