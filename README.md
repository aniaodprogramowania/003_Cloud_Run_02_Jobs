# Google Cloud Run Jobs - Practical Guide with GACE Certification Preparation

## Table of Contents
1. [Introduction to Cloud Run Jobs](#introduction)
2. [Cloud Run Jobs vs Services](#jobs-vs-services)
3. [Cloud Run Jobs in GACE Certification](#gace-context)
4. [Demo 1: Basic Cloud Run Job](#demo-1)
5. [Demo 2: Advanced Cloud Run Job with IAM and Storage](#demo-2)
6. [Scheduling Jobs](#scheduling)
7. [gcloud Commands Reference](#gcloud-commands)
9. [Troubleshooting](#troubleshooting)
10. [GACE Exam Preparation](#exam-preparation)

---

## Introduction to Cloud Run Jobs {#introduction}

### What are Cloud Run Jobs?

Cloud Run Jobs are designed to run **batch workloads** that need to perform a task and then exit. Unlike Cloud Run Services (which handle HTTP requests), Jobs:

- Run to completion and then stop
- Can run multiple parallel tasks
- Are ideal for data processing, batch operations, and scheduled tasks
- Don't serve HTTP traffic
- Are billed only for the time they run

### Key Concepts

**Job:** A template that defines how to run your container  
**Execution:** A single run of a job  
**Task:** An instance of your container that runs as part of an execution  
**Task Index:** Unique identifier for each task (0 to N-1)

```
┌─────────────────────────────────────────┐
│            Cloud Run Job                │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │        Job Execution              │ │
│  │                                   │ │
│  │  ┌──────┐  ┌──────┐  ┌──────┐   │ │
│  │  │Task 0│  │Task 1│  │Task 2│   │ │
│  │  │      │  │      │  │      │   │ │
│  │  │Exit 0│  │Exit 0│  │Exit 0│   │ │
│  │  └──────┘  └──────┘  └──────┘   │ │
│  │                                   │ │
│  │  Status: Completed                │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### Use Cases for Cloud Run Jobs

✅ **Data Processing:**
- ETL (Extract, Transform, Load) operations
- Log processing
- Data migration
- Report generation

✅ **Batch Operations:**
- Image/video processing
- PDF generation
- Bulk email sending
- Database backups

✅ **Scheduled Tasks:**
- Nightly cleanup jobs
- Daily report generation
- Weekly data synchronization
- Monthly billing runs

✅ **Machine Learning:**
- Model training
- Batch predictions
- Data preprocessing
- Feature engineering

---

## Cloud Run Jobs vs Services {#jobs-vs-services}

### Comparison Table

| Feature | Cloud Run Jobs | Cloud Run Services |
|---------|---------------|-------------------|
| **Purpose** | Batch processing | HTTP request handling |
| **Execution** | Run to completion | Always running (or scale to 0) |
| **Trigger** | Manual, scheduled, API | HTTP requests |
| **Scaling** | Parallel tasks | Concurrent requests |
| **Timeout** | 24 hours max | 60 minutes per request |
| **Network** | Egress only | Ingress + Egress |
| **Billing** | Task execution time | Request processing time |
| **Exit Code** | Required (0 = success) | N/A |
| **Parallelism** | Multiple tasks | Multiple instances |

### When to Use Jobs vs Services

**Use Cloud Run Jobs when:**
- You need to process data in batches
- Tasks run to completion and exit
- You don't need to respond to HTTP requests
- You want parallel processing of independent tasks
- Tasks can run for hours

**Use Cloud Run Services when:**
- You need to respond to HTTP requests
- Application should be always available
- You need request-based autoscaling
- You're building APIs or web applications
- Tasks complete in under 60 minutes

---

## Cloud Run Jobs in GACE Certification {#gace-context}

### GACE Exam Coverage

Cloud Run Jobs are part of the Associate Cloud Engineer certification exam:

**Section 3: Deploying and Implementing Cloud Solutions**
- 3.3 Deploying and implementing Cloud Run and Cloud Functions resources
- Understanding when to use Jobs vs Services
- Configuring job parameters (tasks, timeout, parallelism)
- Managing service accounts for jobs

**Section 4: Ensuring Successful Operation**
- 4.3 Managing Cloud Run resources
- Executing and monitoring jobs
- Viewing job execution logs
- Troubleshooting failed tasks

### Key Topics for the Exam

1. **Job Configuration:**
   - Understanding tasks and executions
   - Setting task counts and parallelism
   - Configuring timeouts and retries

2. **IAM and Security:**
   - Service accounts for jobs
   - Granting permissions to access other services
   - Principle of least privilege

3. **Integration:**
   - Cloud Storage access
   - Cloud Scheduler integration
   - Pub/Sub triggers
   - Eventarc integration

4. **Monitoring:**
   - Viewing execution status
   - Checking logs for specific tasks
   - Understanding exit codes

---

## Demo 1: Basic Cloud Run Job {#demo-1}

### Overview

This demo creates a simple Cloud Run Job that runs 10 parallel tasks, each printing information about its task index.

### Prerequisites

```bash
# Set project and region
PROJECT_ID="ania-levelup"
REGION="us-central1"

gcloud config set project $PROJECT_ID
gcloud config set run/region $REGION

# Verify configuration
gcloud config list

# Enable required APIs
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com
```

### Step 1: Create Basic Cloud Run Job (Console)

**Using Google Cloud Console:**

1. Navigate to **Cloud Run** → **Jobs** → **Create Job**
2. Configure the job:
   - **Container Image URL:** `docker.io/aniaodprogramowania/YOUR-BASIC-JOB:1.0.0`
   - **Job Name:** `basic-job-demo1`
   - **Region:** `us-central1`
   - **Number of Tasks:** `10`
   - **Task timeout:** `5m` (default)
   - **Maximum retries:** `3` (default)
3. Leave all other settings as defaults
4. Click **CREATE**

### Step 2: Create Basic Job using gcloud

```bash
# Create a basic Cloud Run Job
gcloud run jobs create basic-job-demo1 \
  --image=docker.io/aniaodprogramowania/YOUR-BASIC-JOB:1.0.0 \
  --tasks=10 \
  --max-retries=3 \
  --task-timeout=5m \
  --region=$REGION

# Expected output:
# Creating job...done.
# Job [basic-job-demo1] has been created.
```

### Step 3: Execute the Job

```bash
# Execute the job
gcloud run jobs execute basic-job-demo1 --region=$REGION

# Expected output:
# Executing job...done.
# Execution [basic-job-demo1-abc12] is running.

# Alternative: Execute with custom name
gcloud run jobs execute basic-job-demo1 \
  --region=$REGION \
  --execute-now \
  --async
```

### Step 4: Monitor Job Execution

```bash
# List all executions
gcloud run jobs executions list --region=$REGION

# Output example:
# EXECUTION              STATUS     AGE
# basic-job-demo1-abc12  Running    1m
# basic-job-demo1-xyz89  Succeeded  1h

# Get execution details
EXECUTION_NAME="basic-job-demo1-abc12"
gcloud run jobs executions describe $EXECUTION_NAME --region=$REGION

# Watch execution in real-time (wait for completion)
gcloud run jobs executions describe $EXECUTION_NAME \
  --region=$REGION \
  --format="value(status.conditions[0].type,status.conditions[0].status)"
```

### Step 5: View Logs

```bash
# View logs for all tasks
gcloud logging read "resource.type=cloud_run_job \
  AND resource.labels.job_name=basic-job-demo1" \
  --limit=50 \
  --format=json

# View logs for specific execution
gcloud logging read "resource.type=cloud_run_job \
  AND resource.labels.job_name=basic-job-demo1 \
  AND labels.execution_name=$EXECUTION_NAME" \
  --limit=50

# View logs for specific task
gcloud logging read "resource.type=cloud_run_job \
  AND resource.labels.job_name=basic-job-demo1 \
  AND labels.task_index=0" \
  --limit=10
```

### Step 6: Review Tasks

```bash
# List all tasks in an execution
gcloud run jobs executions tasks list \
  --execution=$EXECUTION_NAME \
  --region=$REGION

# Output example:
# TASK                          STATUS     AGE
# basic-job-demo1-abc12-task0   Succeeded  2m
# basic-job-demo1-abc12-task1   Succeeded  2m
# basic-job-demo1-abc12-task2   Succeeded  2m
# ...

# Describe specific task
gcloud run jobs executions tasks describe \
  basic-job-demo1-abc12-task0 \
  --region=$REGION

# Get task exit code
gcloud run jobs executions tasks describe \
  basic-job-demo1-abc12-task0 \
  --region=$REGION \
  --format="value(status.conditions[0].reason)"
```

### Understanding Task Parallelism

```bash
# Default: All tasks run in parallel
gcloud run jobs create parallel-job \
  --image=docker.io/aniaodprogramowania/YOUR-BASIC-JOB:1.0.0 \
  --tasks=10 \
  --region=$REGION
# Result: All 10 tasks start simultaneously

# Limit parallelism to 3 tasks at a time
gcloud run jobs create sequential-job \
  --image=docker.io/aniaodprogramowania/YOUR-BASIC-JOB:1.0.0 \
  --tasks=10 \
  --parallelism=3 \
  --region=$REGION
# Result: Only 3 tasks run at once, next task starts when one completes
```

### Demo 1 Code Example

Here's what a basic Cloud Run Job application might look like:

**Python Example:**
```python
#!/usr/bin/env python3
import os
import sys
import time

def main():
    # Get task index from environment variable
    task_index = os.environ.get('CLOUD_RUN_TASK_INDEX', '0')
    task_attempt = os.environ.get('CLOUD_RUN_TASK_ATTEMPT', '0')
    task_count = os.environ.get('CLOUD_RUN_TASK_COUNT', '1')
    
    print(f"Starting Task {task_index} (Attempt {task_attempt})")
    print(f"Total tasks in this execution: {task_count}")
    
    # Simulate some work
    print(f"Task {task_index}: Processing data...")
    time.sleep(5)
    
    print(f"Task {task_index}: Work completed successfully!")
    
    # Exit with success code
    sys.exit(0)

if __name__ == "__main__":
    try:
        main()
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)  # Non-zero exit code indicates failure
```

**Dockerfile:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY main.py .

CMD ["python", "main.py"]
```

---

## Demo 2: Advanced Cloud Run Job with IAM and Storage {#demo-2}

### Overview

This demo creates a Cloud Run Job that:
- Takes screenshots of websites (google.com and wikipedia.org)
- Uploads them to Cloud Storage
- Uses a service account with proper IAM permissions
- Runs multiple parallel tasks

### Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Cloud Run Job                          │
│                                                          │
│  ┌──────────────────┐       ┌──────────────────┐       │
│  │ Task 0           │       │ Task 1           │       │
│  │ Screenshot       │       │ Screenshot       │       │
│  │ google.com       │       │ wikipedia.org    │       │
│  └────────┬─────────┘       └────────┬─────────┘       │
│           │                          │                  │
└───────────┼──────────────────────────┼──────────────────┘
            │                          │
            │ (Using Service Account)  │
            ▼                          ▼
┌───────────────────────────────────────────────────────┐
│           Cloud Storage Bucket                        │
│  gs://screenshot-ania-levelup/                        │
│    ├── google-com-2025-11-05.png                     │
│    └── wikipedia-org-2025-11-05.png                  │
└───────────────────────────────────────────────────────┘
```

### Step 1: Create Cloud Storage Bucket

```bash
# Create bucket for screenshots
BUCKET_NAME="screenshot-$PROJECT_ID"
gsutil mb -p $PROJECT_ID -l $REGION gs://$BUCKET_NAME/

# Verify bucket creation
gsutil ls -p $PROJECT_ID

# Set bucket to private (default, but explicit is better)
gsutil iam ch -d allUsers:objectViewer gs://$BUCKET_NAME/
```

### Step 2: Create IAM Service Account

```bash
# Create service account for the screenshot job
gcloud iam service-accounts create screenshot-sa \
  --display-name="Screenshot Job Service Account" \
  --description="Service account for Cloud Run job to upload screenshots to Cloud Storage"

# Verify service account creation
gcloud iam service-accounts list --filter="email:screenshot-sa@"

# Output example:
# DISPLAY NAME                      EMAIL
# Screenshot Job Service Account    screenshot-sa@ania-levelup.iam.gserviceaccount.com
```

### Step 3: Grant Storage Permissions

```bash
# Option 1: Grant Storage Admin role (full access)
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --role=roles/storage.admin \
  --member=serviceAccount:screenshot-sa@$PROJECT_ID.iam.gserviceaccount.com

# Option 2: Grant minimal permissions (recommended for production)
# Storage Object Creator - can upload files
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --role=roles/storage.objectCreator \
  --member=serviceAccount:screenshot-sa@$PROJECT_ID.iam.gserviceaccount.com

# Alternative: Grant permissions at bucket level (more secure)
gsutil iam ch \
  serviceAccount:screenshot-sa@$PROJECT_ID.iam.gserviceaccount.com:objectCreator \
  gs://$BUCKET_NAME/

# Verify permissions
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --format="table(bindings.role)" \
  --filter="bindings.members:screenshot-sa@$PROJECT_ID.iam.gserviceaccount.com"
```

### Step 4: Create Advanced Cloud Run Job

```bash
# Create Cloud Run Job with all configurations
gcloud run jobs create screenshot-demo2 \
  --image=docker.io/aniaodprogramowania/YOUR-SCREENSHOT-JOB:1.0.0 \
  --args="https://google.com" \
  --args="https://wikipedia.org" \
  --tasks=2 \
  --task-timeout=10m \
  --max-retries=3 \
  --parallelism=2 \
  --cpu=1 \
  --memory=512Mi \
  --set-env-vars=BUCKET_NAME=$BUCKET_NAME \
  --service-account=screenshot-sa@$PROJECT_ID.iam.gserviceaccount.com \
  --region=$REGION

# Expected output:
# Creating job...done.
# Job [screenshot-demo2] has been created.
```

**Explanation of parameters:**
- `--args`: Container arguments (URLs to screenshot)
- `--tasks=2`: Run 2 parallel tasks
- `--task-timeout=10m`: Each task can run up to 10 minutes
- `--max-retries=3`: Retry failed tasks up to 3 times
- `--parallelism=2`: Run both tasks simultaneously
- `--cpu=1`: Allocate 1 vCPU per task
- `--memory=512Mi`: Allocate 512MB RAM per task
- `--set-env-vars`: Pass bucket name as environment variable
- `--service-account`: Use dedicated service account

### Step 5: Verify Job Configuration

```bash
# Describe the job
gcloud run jobs describe screenshot-demo2 --region=$REGION

# Get specific configuration values
gcloud run jobs describe screenshot-demo2 \
  --region=$REGION \
  --format="value(spec.template.spec.template.spec.containers[0].args)"

# Output: https://google.com,https://wikipedia.org

# Get environment variables
gcloud run jobs describe screenshot-demo2 \
  --region=$REGION \
  --format="value(spec.template.spec.template.spec.containers[0].env)"

# Get service account
gcloud run jobs describe screenshot-demo2 \
  --region=$REGION \
  --format="value(spec.template.spec.template.spec.serviceAccountName)"
```

### Step 6: Execute the Job

```bash
# Execute the job
gcloud run jobs execute screenshot-demo2 --region=$REGION

# Save execution name for monitoring
EXECUTION_NAME=$(gcloud run jobs executions list \
  --region=$REGION \
  --filter="metadata.labels.job=screenshot-demo2" \
  --limit=1 \
  --format="value(metadata.name)")

echo "Execution: $EXECUTION_NAME"

# Wait for completion (check every 10 seconds)
while true; do
  STATUS=$(gcloud run jobs executions describe $EXECUTION_NAME \
    --region=$REGION \
    --format="value(status.conditions[0].type)")
  
  if [ "$STATUS" = "Completed" ]; then
    echo "Job completed successfully!"
    break
  elif [ "$STATUS" = "Failed" ]; then
    echo "Job failed!"
    break
  fi
  
  echo "Status: $STATUS - Waiting..."
  sleep 10
done
```

### Step 7: Monitor Execution

```bash
# Check execution status
gcloud run jobs executions describe $EXECUTION_NAME \
  --region=$REGION \
  --format="table(metadata.name,status.conditions[0].type,status.succeededCount,status.failedCount)"

# List all tasks
gcloud run jobs executions tasks list \
  --execution=$EXECUTION_NAME \
  --region=$REGION

# Check individual task status
gcloud run jobs executions tasks describe \
  ${EXECUTION_NAME}-task0 \
  --region=$REGION

gcloud run jobs executions tasks describe \
  ${EXECUTION_NAME}-task1 \
  --region=$REGION
```

### Step 8: View Logs

```bash
# View logs for all tasks in this execution
gcloud logging read "resource.type=cloud_run_job \
  AND resource.labels.job_name=screenshot-demo2 \
  AND labels.execution_name=$EXECUTION_NAME" \
  --limit=100 \
  --format=json

# View logs for task 0 (google.com)
gcloud logging read "resource.type=cloud_run_job \
  AND resource.labels.job_name=screenshot-demo2 \
  AND labels.execution_name=$EXECUTION_NAME \
  AND labels.task_index=0" \
  --limit=50

# View logs for task 1 (wikipedia.org)
gcloud logging read "resource.type=cloud_run_job \
  AND resource.labels.job_name=screenshot-demo2 \
  AND labels.execution_name=$EXECUTION_NAME \
  AND labels.task_index=1" \
  --limit=50

# Stream logs in real-time
gcloud logging tail "resource.type=cloud_run_job \
  AND resource.labels.job_name=screenshot-demo2"
```

### Step 9: Verify Screenshots in Cloud Storage

```bash
# List files in bucket
gsutil ls gs://$BUCKET_NAME/

# Expected output:
# gs://screenshot-ania-levelup/google-com-2025-11-05-123456.png
# gs://screenshot-ania-levelup/wikipedia-org-2025-11-05-123456.png

# Download screenshots locally
gsutil -m cp gs://$BUCKET_NAME/*.png ./screenshots/

# View file details
gsutil ls -l gs://$BUCKET_NAME/

# Get public URL (if bucket is public)
echo "https://storage.googleapis.com/$BUCKET_NAME/google-com-2025-11-05-123456.png"
```

### Step 10: Update the Job

```bash
# Update job to screenshot different websites
gcloud run jobs update screenshot-demo2 \
  --args="https://github.com" \
  --args="https://stackoverflow.com" \
  --tasks=2 \
  --region=$REGION

# Or update to add more tasks
gcloud run jobs update screenshot-demo2 \
  --args="https://google.com" \
  --args="https://wikipedia.org" \
  --args="https://github.com" \
  --args="https://stackoverflow.com" \
  --tasks=4 \
  --parallelism=4 \
  --region=$REGION

# Update timeout
gcloud run jobs update screenshot-demo2 \
  --task-timeout=15m \
  --region=$REGION

# Update environment variables
gcloud run jobs update screenshot-demo2 \
  --set-env-vars=BUCKET_NAME=$BUCKET_NAME,SCREENSHOT_WIDTH=1920,SCREENSHOT_HEIGHT=1080 \
  --region=$REGION
```

### Demo 2 Code Example

**Python Screenshot Application:**
```python
#!/usr/bin/env python3
import os
import sys
from datetime import datetime
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from google.cloud import storage

def take_screenshot(url, output_path):
    """Take screenshot of a website"""
    print(f"Taking screenshot of {url}")
    
    # Configure Chrome options
    chrome_options = Options()
    chrome_options.add_argument('--headless')
    chrome_options.add_argument('--no-sandbox')
    chrome_options.add_argument('--disable-dev-shm-usage')
    chrome_options.add_argument('--window-size=1920,1080')
    
    # Create driver
    driver = webdriver.Chrome(options=chrome_options)
    
    try:
        # Load page
        driver.get(url)
        driver.implicitly_wait(5)
        
        # Take screenshot
        driver.save_screenshot(output_path)
        print(f"Screenshot saved to {output_path}")
        
    finally:
        driver.quit()

def upload_to_gcs(local_path, bucket_name, blob_name):
    """Upload file to Cloud Storage"""
    print(f"Uploading {local_path} to gs://{bucket_name}/{blob_name}")
    
    storage_client = storage.Client()
    bucket = storage_client.bucket(bucket_name)
    blob = bucket.blob(blob_name)
    
    blob.upload_from_filename(local_path)
    print(f"Upload complete: gs://{bucket_name}/{blob_name}")

def main():
    # Get configuration from environment
    task_index = int(os.environ.get('CLOUD_RUN_TASK_INDEX', '0'))
    task_attempt = os.environ.get('CLOUD_RUN_TASK_ATTEMPT', '0')
    bucket_name = os.environ.get('BUCKET_NAME')
    
    # Get URL from command line arguments
    if len(sys.argv) <= task_index + 1:
        print(f"Error: No URL provided for task {task_index}")
        sys.exit(1)
    
    url = sys.argv[task_index + 1]
    
    print(f"Task {task_index} (Attempt {task_attempt}): Processing {url}")
    
    # Generate filenames
    timestamp = datetime.now().strftime('%Y-%m-%d-%H%M%S')
    domain = url.replace('https://', '').replace('http://', '').replace('/', '-')
    local_filename = f"/tmp/{domain}-{timestamp}.png"
    gcs_filename = f"{domain}-{timestamp}.png"
    
    try:
        # Take screenshot
        take_screenshot(url, local_filename)
        
        # Upload to Cloud Storage
        if bucket_name:
            upload_to_gcs(local_filename, bucket_name, gcs_filename)
        else:
            print("Warning: BUCKET_NAME not set, skipping upload")
        
        # Cleanup
        os.remove(local_filename)
        
        print(f"Task {task_index} completed successfully!")
        sys.exit(0)
        
    except Exception as e:
        print(f"Error in task {task_index}: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()
```

**Dockerfile:**
```dockerfile
FROM python:3.11-slim

# Install Chrome and dependencies
RUN apt-get update && apt-get install -y \
    wget \
    gnupg \
    && wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add - \
    && echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY main.py .

# Run the application
CMD ["python", "main.py"]
```

**requirements.txt:**
```
google-cloud-storage==2.10.0
selenium==4.15.0
```

---

## Scheduling Jobs {#scheduling}

### Overview

Cloud Scheduler allows you to run Cloud Run Jobs on a schedule using cron syntax.

### Enable Cloud Scheduler API

```bash
# Enable the API
gcloud services enable cloudscheduler.googleapis.com

# Verify
gcloud services list --enabled | grep scheduler
```

### Create Schedule (Console)

1. Go to **Cloud Run** → **Jobs** → **screenshot-demo2**
2. Click **TRIGGERS** tab
3. Click **ADD SCHEDULER TRIGGER**
4. Configure:
   - **Name:** `screenshot-demo2-scheduler`
   - **Region:** `us-central1`
   - **Frequency:** `*/5 * * * *` (every 5 minutes)
   - **Timezone:** Your timezone (e.g., `America/New_York`)
5. Click **CONTINUE**
6. **Service Account:** Select `Compute Engine default service account` or create dedicated SA
7. Click **CREATE**

### Create Schedule using gcloud

```bash
# Create a service account for Cloud Scheduler
gcloud iam service-accounts create cloud-scheduler-sa \
  --display-name="Cloud Scheduler Service Account"

# Grant permission to invoke Cloud Run Jobs
gcloud run jobs add-iam-policy-binding screenshot-demo2 \
  --region=$REGION \
  --member=serviceAccount:cloud-scheduler-sa@$PROJECT_ID.iam.gserviceaccount.com \
  --role=roles/run.invoker

# Create scheduler job
gcloud scheduler jobs create http screenshot-scheduler \
  --location=$REGION \
  --schedule="*/5 * * * *" \
  --uri="https://$REGION-run.googleapis.com/apis/run.googleapis.com/v1/namespaces/$PROJECT_ID/jobs/screenshot-demo2:run" \
  --http-method=POST \
  --oauth-service-account-email=cloud-scheduler-sa@$PROJECT_ID.iam.gserviceaccount.com \
  --headers="Content-Type=application/json" \
  --message-body='{}' \
  --time-zone="America/New_York"
```

### Cron Schedule Examples

```bash
# Every 5 minutes
--schedule="*/5 * * * *"

# Every hour at minute 0
--schedule="0 * * * *"

# Every day at 2:30 AM
--schedule="30 2 * * *"

# Every Monday at 9:00 AM
--schedule="0 9 * * 1"

# Every weekday at 6:00 PM
--schedule="0 18 * * 1-5"

# First day of every month at midnight
--schedule="0 0 1 * *"

# Every 15 minutes between 9 AM and 5 PM on weekdays
--schedule="*/15 9-17 * * 1-5"
```

### Manage Scheduled Jobs

```bash
# List all scheduler jobs
gcloud scheduler jobs list --location=$REGION

# Describe scheduler job
gcloud scheduler jobs describe screenshot-scheduler \
  --location=$REGION

# Update schedule
gcloud scheduler jobs update http screenshot-scheduler \
  --location=$REGION \
  --schedule="0 */2 * * *"  # Every 2 hours

# Pause scheduler
gcloud scheduler jobs pause screenshot-scheduler \
  --location=$REGION

# Resume scheduler
gcloud scheduler jobs resume screenshot-scheduler \
  --location=$REGION

# Manually trigger (run immediately)
gcloud scheduler jobs run screenshot-scheduler \
  --location=$REGION

# Delete scheduler job
gcloud scheduler jobs delete screenshot-scheduler \
  --location=$REGION \
  --quiet
```

### Monitor Scheduled Executions

```bash
# View scheduler job logs
gcloud logging read "resource.type=cloud_scheduler_job \
  AND resource.labels.job_id=screenshot-scheduler" \
  --limit=50 \
  --format=json

# View recent Cloud Run job executions
gcloud run jobs executions list \
  --region=$REGION \
  --filter="metadata.labels.job=screenshot-demo2" \
  --limit=10

# Check if scheduler is working
gcloud scheduler jobs describe screenshot-scheduler \
  --location=$REGION \
  --format="value(state,status.lastAttemptTime,status.lastAttemptStatus)"
```

---

## gcloud Commands Reference {#gcloud-commands}

### Job Management

```bash
# Create job
gcloud run jobs create JOB_NAME \
  --image=IMAGE_URL \
  --region=REGION \
  [--tasks=NUM] \
  [--task-timeout=DURATION] \
  [--max-retries=NUM] \
  [--parallelism=NUM] \
  [--cpu=NUM] \
  [--memory=SIZE] \
  [--args=ARG1,ARG2] \
  [--set-env-vars=KEY=VALUE] \
  [--service-account=SA_EMAIL]

# List jobs
gcloud run jobs list --region=REGION

# Describe job
gcloud run jobs describe JOB_NAME --region=REGION

# Update job
gcloud run jobs update JOB_NAME \
  --region=REGION \
  [--image=NEW_IMAGE] \
  [--tasks=NUM] \
  [--args=ARG1,ARG2]

# Delete job
gcloud run jobs delete JOB_NAME --region=REGION [--quiet]

# Replace job (delete and recreate)
gcloud run jobs replace job.yaml --region=REGION
```

### Execution Management

```bash
# Execute job
gcloud run jobs execute JOB_NAME --region=REGION

# Execute with custom name
gcloud run jobs execute JOB_NAME \
  --region=REGION \
  --async \
  --wait

# List executions
gcloud run jobs executions list --region=REGION

# List executions for specific job
gcloud run jobs executions list \
  --region=REGION \
  --filter="metadata.labels.job=JOB_NAME"

# Describe execution
gcloud run jobs executions describe EXECUTION_NAME --region=REGION

# Delete execution
gcloud run jobs executions delete EXECUTION_NAME \
  --region=REGION \
  --quiet

# Cancel running execution
gcloud run jobs executions cancel EXECUTION_NAME --region=REGION
```

### Task Management

```bash
# List tasks in execution
gcloud run jobs executions tasks list \
  --execution=EXECUTION_NAME \
  --region=REGION

# Describe specific task
gcloud run jobs executions tasks describe TASK_NAME \
  --region=REGION

# Get task exit code
gcloud run jobs executions tasks describe TASK_NAME \
  --region=REGION \
  --format="value(status.exitCode)"

# Get task logs
gcloud logging read "resource.type=cloud_run_job \
  AND labels.task_index=TASK_INDEX \
  AND labels.execution_name=EXECUTION_NAME" \
  --limit=100
```

### Configuration

```bash
# Set environment variables
gcloud run jobs update JOB_NAME \
  --set-env-vars="KEY1=value1,KEY2=value2" \
  --region=REGION

# Update environment variables
gcloud run jobs update JOB_NAME \
  --update-env-vars="KEY1=new_value" \
  --region=REGION

# Remove environment variables
gcloud run jobs update JOB_NAME \
  --remove-env-vars="KEY1,KEY2" \
  --region=REGION

# Clear all environment variables
gcloud run jobs update JOB_NAME \
  --clear-env-vars \
  --region=REGION

# Set secrets
gcloud run jobs update JOB_NAME \
  --set-secrets="ENV_VAR=SECRET_NAME:VERSION" \
  --region=REGION

# Set CPU and memory
gcloud run jobs update JOB_NAME \
  --cpu=2 \
  --memory=2Gi \
  --region=REGION

# Set service account
gcloud run jobs update JOB_NAME \
  --service-account=SA_EMAIL \
  --region=REGION

# Set VPC connector
gcloud run jobs update JOB_NAME \
  --vpc-connector=CONNECTOR_NAME \
  --region=REGION

# Add labels
gcloud run jobs update JOB_NAME \
  --labels="env=prod,team=data" \
  --region=REGION
```

### IAM and Permissions

```bash
# Grant permission to execute job
gcloud run jobs add-iam-policy-binding JOB_NAME \
  --region=REGION \
  --member=USER_OR_SA \
  --role=roles/run.invoker

# Example: Grant to service account
gcloud run jobs add-iam-policy-binding screenshot-demo2 \
  --region=us-central1 \
  --member=serviceAccount:scheduler-sa@ania-levelup.iam.gserviceaccount.com \
  --role=roles/run.invoker

# Example: Grant to user
gcloud run jobs add-iam-policy-binding screenshot-demo2 \
  --region=us-central1 \
  --member=user:user@example.com \
  --role=roles/run.invoker

# List IAM bindings
gcloud run jobs get-iam-policy JOB_NAME \
  --region=REGION

# Remove IAM binding
gcloud run jobs remove-iam-policy-binding JOB_NAME \
  --region=REGION \
  --member=USER_OR_SA \
  --role=roles/run.invoker
```

### Export and Import

```bash
# Export job to YAML
gcloud run jobs describe JOB_NAME \
  --region=REGION \
  --format=yaml > job.yaml

# Create job from YAML
gcloud run jobs replace job.yaml --region=REGION

# Export job to JSON
gcloud run jobs describe JOB_NAME \
  --region=REGION \
  --format=json > job.json
```

---

## GACE Exam Preparation {#exam-preparation}

### Key Topics for Cloud Run Jobs

#### 1. When to Use Jobs vs Services

**Question types:**
- Given a scenario, choose between Cloud Run Jobs and Services
- Identify use cases for batch processing
- Understand execution models

**Study points:**
- Jobs run to completion, Services handle requests
- Jobs are for batch workloads, Services for APIs
- Jobs can run for up to 24 hours, Services timeout at 60 minutes
- Jobs use exit codes to indicate success/failure

#### 2. Task Configuration

**Question types:**
- How to configure parallel tasks?
- What happens when max-retries is set?
- How to distribute work across tasks?

**Study points:**
- Tasks run in parallel by default
- Use `--parallelism` to limit concurrent tasks
- `CLOUD_RUN_TASK_INDEX` identifies each task (0 to N-1)
- `--max-retries` controls retry behavior for failed tasks
- Exit code 0 = success, non-zero = failure

#### 3. IAM and Security

**Question types:**
- How to grant Cloud Storage access to a job?
- What service account should a job use?
- How to securely store secrets?

**Study points:**
- Jobs run with a service account
- Grant minimal required permissions
- Use Secret Manager for sensitive data
- Service account needs `roles/run.invoker` to be triggered by Scheduler

#### 4. Scheduling

**Question types:**
- How to run a job on a schedule?
- What service is used for scheduling?
- How to configure cron syntax?

**Study points:**
- Use Cloud Scheduler to trigger jobs
- Cron syntax: `* * * * *` (minute hour day month weekday)
- Scheduler needs permission to invoke the job
- Can pause/resume schedulers without deleting


### Hands-on Practice

```bash
PROJECT_ID="ania-levelup"
REGION="us-central1"

# Practice 1: Create and run a basic job
gcloud run jobs create practice-job-1 \
  --image=gcr.io/cloudrun/hello \
  --tasks=5 \
  --region=$REGION

gcloud run jobs execute practice-job-1 --region=$REGION

# Practice 2: Create job with service account
gcloud iam service-accounts create practice-sa
gcloud run jobs create practice-job-2 \
  --image=gcr.io/cloudrun/hello \
  --service-account=practice-sa@$PROJECT_ID.iam.gserviceaccount.com \
  --region=$REGION

# Practice 3: Update job configuration
gcloud run jobs update practice-job-1 \
  --tasks=10 \
  --parallelism=3 \
  --task-timeout=10m \
  --region=$REGION

# Practice 4: View execution details
gcloud run jobs executions list --region=$REGION
gcloud run jobs executions tasks list --execution=EXECUTION_NAME --region=$REGION

# Practice 5: Schedule a job
gcloud scheduler jobs create http practice-scheduler \
  --location=$REGION \
  --schedule="0 2 * * *" \
  --uri="https://$REGION-run.googleapis.com/apis/run.googleapis.com/v1/namespaces/$PROJECT_ID/jobs/practice-job-1:run" \
  --http-method=POST

# Clean up
gcloud run jobs delete practice-job-1 --region=$REGION --quiet
gcloud run jobs delete practice-job-2 --region=$REGION --quiet
gcloud scheduler jobs delete practice-scheduler --location=$REGION --quiet
gcloud iam service-accounts delete practice-sa@$PROJECT_ID.iam.gserviceaccount.com --quiet
```

---

## Summary

### Cloud Run Jobs Quick Reference

**Create and Execute:**
```bash
# Create job
gcloud run jobs create JOB_NAME --image=IMAGE --tasks=10 --region=REGION

# Execute job
gcloud run jobs execute JOB_NAME --region=REGION

# Update job
gcloud run jobs update JOB_NAME --tasks=20 --region=REGION
```

**Monitoring:**
```bash
# List executions
gcloud run jobs executions list --region=REGION

# View tasks
gcloud run jobs executions tasks list --execution=EXEC_NAME --region=REGION

# View logs
gcloud logging read "resource.type=cloud_run_job" --limit=50
```

**Scheduling:**
```bash
# Enable Cloud Scheduler
gcloud services enable cloudscheduler.googleapis.com

# Create schedule (every day at 2 AM)
gcloud scheduler jobs create http JOB-SCHEDULER \
  --schedule="0 2 * * *" \
  --uri="JOB_URI" \
  --http-method=POST
```

### Key Differences: Jobs vs Services

| Aspect | Jobs | Services |
|--------|------|----------|
| **Purpose** | Batch processing | HTTP APIs |
| **Trigger** | Manual/Scheduled | HTTP requests |
| **Duration** | Up to 24 hours | Up to 60 minutes |
| **Exit** | Must exit | Runs continuously |
| **Scaling** | Parallel tasks | Concurrent instances |

---

## Docker Images for This Guide

**Demo 1 (Basic Job):**
```bash
docker.io/aniaodprogramowania/YOUR-BASIC-JOB:1.0.0
```

**Demo 2 (Screenshot Job):**
```bash
docker.io/aniaodprogramowania/YOUR-SCREENSHOT-JOB:1.0.0
# Should take screenshots of google.com and wikipedia.org
# Should upload to Cloud Storage
```

**To use your actual images, replace:**
- `YOUR-BASIC-JOB` with your actual basic job image name
- `YOUR-SCREENSHOT-JOB` with your actual screenshot job image name

---

## Additional Resources

- **Cloud Run Jobs Documentation:** https://cloud.google.com/run/docs/create-jobs
- **Cloud Scheduler Documentation:** https://cloud.google.com/scheduler/docs
- **GACE Certification:** https://cloud.google.com/learn/certification/cloud-engineer
- **Cron Syntax:** https://crontab.guru/

**Project:** ania-levelup  
**Region:** us-central1  
**Docker Hub:** https://hub.docker.com/u/aniaodprogramowania

---
