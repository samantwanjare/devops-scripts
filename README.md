# devops-scripts# 🛠️ devops-scripts

> A toolkit of Bash and Python scripts for automating routine DevOps tasks — log rotation, health checks, backup automation, AWS resource cleanup, and more.

---

## 📁 Folder Structure

```
devops-scripts/
├── bash/
│   ├── health-check.sh
│   ├── disk-cleanup.sh
│   ├── log-rotate.sh
│   └── service-restart.sh
├── python/
│   ├── aws-s3-backup.py
│   ├── aws-ec2-cleanup.py
│   └── k8s-pod-monitor.py
├── aws/
│   └── ec2-start-stop.sh
└── README.md
```

---

## 🔵 Bash Scripts

### health-check.sh — Monitor services and alert on failure

```bash
#!/bin/bash
# health-check.sh — Check if critical services are running

SERVICES=("nginx" "docker" "kubelet")
ALERT_EMAIL="devops@company.com"
LOG_FILE="/var/log/health-check.log"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"; }

for SERVICE in "${SERVICES[@]}"; do
  if systemctl is-active --quiet "$SERVICE"; then
    log "✅ $SERVICE is running"
  else
    log "❌ $SERVICE is DOWN — attempting restart..."
    systemctl restart "$SERVICE"
    sleep 5
    if systemctl is-active --quiet "$SERVICE"; then
      log "✅ $SERVICE restarted successfully"
    else
      log "🚨 CRITICAL: $SERVICE failed to restart — sending alert"
      echo "ALERT: $SERVICE is down on $(hostname)" | mail -s "Service Down Alert" "$ALERT_EMAIL"
    fi
  fi
done
```

---

### disk-cleanup.sh — Auto clean old logs and Docker images

```bash
#!/bin/bash
# disk-cleanup.sh — Free up disk space automatically

THRESHOLD=80
USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
LOG="/var/log/disk-cleanup.log"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG"; }

if [ "$USAGE" -ge "$THRESHOLD" ]; then
  log "⚠️  Disk usage at ${USAGE}% — starting cleanup"

  # Remove logs older than 7 days
  find /var/log -name "*.log" -mtime +7 -delete
  log "🗑️  Old logs removed"

  # Clean Docker
  docker system prune -af --volumes 2>/dev/null
  log "🐳 Docker cleanup done"

  # Clean apt cache
  apt-get autoremove -y && apt-get clean
  log "📦 APT cache cleaned"

  NEW_USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
  log "✅ Disk usage reduced from ${USAGE}% to ${NEW_USAGE}%"
else
  log "✅ Disk usage at ${USAGE}% — no action needed"
fi
```

---

## 🟡 Python Scripts

### aws-s3-backup.py — Automated S3 backup with retention

```python
#!/usr/bin/env python3
"""aws-s3-backup.py — Backup directories to S3 with retention policy"""

import boto3
import os
import tarfile
import logging
from datetime import datetime, timedelta

logging.basicConfig(level=logging.INFO, format='%(asctime)s %(levelname)s %(message)s')
logger = logging.getLogger(__name__)

BUCKET       = "your-backup-bucket"
BACKUP_DIRS  = ["/etc", "/var/www", "/home"]
RETENTION    = 7   # days to keep backups
REGION       = "ap-south-1"

s3 = boto3.client("s3", region_name=REGION)

def create_archive(directory: str) -> str:
    name  = directory.strip("/").replace("/", "-")
    stamp = datetime.now().strftime("%Y%m%d-%H%M%S")
    path  = f"/tmp/backup-{name}-{stamp}.tar.gz"
    with tarfile.open(path, "w:gz") as tar:
        tar.add(directory)
    logger.info(f"📦 Archive created: {path}")
    return path

def upload_to_s3(file_path: str) -> None:
    key = f"backups/{os.path.basename(file_path)}"
    s3.upload_file(file_path, BUCKET, key)
    logger.info(f"☁️  Uploaded to s3://{BUCKET}/{key}")
    os.remove(file_path)

def delete_old_backups() -> None:
    cutoff = datetime.now() - timedelta(days=RETENTION)
    resp   = s3.list_objects_v2(Bucket=BUCKET, Prefix="backups/")
    for obj in resp.get("Contents", []):
        if obj["LastModified"].replace(tzinfo=None) < cutoff:
            s3.delete_object(Bucket=BUCKET, Key=obj["Key"])
            logger.info(f"🗑️  Deleted old backup: {obj['Key']}")

if __name__ == "__main__":
    for directory in BACKUP_DIRS:
        if os.path.exists(directory):
            archive = create_archive(directory)
            upload_to_s3(archive)
    delete_old_backups()
    logger.info("✅ Backup completed successfully")
```

---

### k8s-pod-monitor.py — Monitor pod health and alert on CrashLoopBackOff

```python
#!/usr/bin/env python3
"""k8s-pod-monitor.py — Alert on unhealthy Kubernetes pods"""

from kubernetes import client, config
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

UNHEALTHY = {"CrashLoopBackOff", "OOMKilled", "Error", "ImagePullBackOff"}

def check_pods(namespace="default"):
    config.load_kube_config()
    v1 = client.CoreV1Api()
    pods = v1.list_namespaced_pod(namespace)

    for pod in pods.items:
        for cs in (pod.status.container_statuses or []):
            state = cs.state.waiting
            if state and state.reason in UNHEALTHY:
                logger.warning(
                    f"🚨 Pod={pod.metadata.name} "
                    f"Container={cs.name} "
                    f"Reason={state.reason}"
                )

if __name__ == "__main__":
    check_pods(namespace="production")
```

---

## ⏰ Cron Schedule Example

```bash
# Add to crontab (crontab -e)
0 2  * * * /opt/scripts/bash/disk-cleanup.sh
*/5  * * * * /opt/scripts/bash/health-check.sh
0 3  * * * python3 /opt/scripts/python/aws-s3-backup.py
*/10 * * * * python3 /opt/scripts/python/k8s-pod-monitor.py
```

---

## 🏷️ Tech Stack

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=FF9900)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes)

---

> 💡 **Author:** Samant Wanjare | [GitHub](https://github.com/samantwanjare) | [LinkedIn](https://linkedin.com/in/samantwanjare)
