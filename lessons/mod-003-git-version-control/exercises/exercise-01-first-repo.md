# Exercise 01: Creating Your First ML Project Repository

## Overview

**Difficulty**: Beginner
**Estimated Time**: 60-90 minutes
**Prerequisites**: Lecture 01 - Git Fundamentals

In this exercise, you'll create your first Git repository for a machine learning project from scratch. You'll learn proper repository initialization, file organization, `.gitignore` configuration, and making your first commits. This exercise simulates starting a new ML inference API project.

## Learning Objectives

By completing this exercise, you will:

- Initialize a Git repository correctly
- Configure Git with appropriate settings for ML projects
- Create a proper `.gitignore` file for Python and ML projects
- Organize a repository structure for an ML project
- Make atomic, well-documented commits
- Understand the three-state Git workflow in practice
- Use `git status` and `git diff` effectively
- Rename and remove tracked files with `git mv` and `git rm`
- Inspect the `.git` directory and read Git objects directly
- Layer ignore rules across the project `.gitignore`, `.git/info/exclude`, and the user-wide excludes file
- Write professional commit messages

## Scenario

You've been tasked with creating a new machine learning inference API that will serve predictions from a pre-trained image classification model. The project is starting from scratch, and you need to set up the repository properly from day one.

The API will:
- Accept image uploads via REST API
- Run inference using a PyTorch model
- Return classification results with confidence scores
- Log predictions for monitoring
- Support multiple model versions

## Prerequisites

Before starting, ensure you have:

```bash
# Git installed
git --version
# Should show: git version 2.x.x or higher

# Python 3.11+ installed
python3 --version

# A text editor (VS Code, vim, nano, etc.)
```

---

## Part 1: Initial Setup and Configuration

### Task 1.1: Configure Git Identity

Before creating your first repository, configure your Git identity.

**Instructions:**

```bash
# Set your name (use your real name or GitHub username)
git config --global user.name "Your Name"

# Set your email (use your email)
git config --global user.email "your.email@example.com"

# Verify configuration
git config --list --show-origin
```

**Expected Output:**
```text
file:/home/user/.gitconfig    user.name=Your Name
file:/home/user/.gitconfig    user.email=your.email@example.com
```

**Checkpoint Question:**
- Why is it important to set user.name and user.email before making commits?

---

### Task 1.2: Create Project Directory and Initialize Repository

Create the project directory and initialize it as a Git repository.

**Instructions:**

```bash
# Create project directory
mkdir ml-inference-api
cd ml-inference-api

# Initialize Git repository
git init

# Verify repository was created
ls -la
```

**Expected Output:**
```text
Initialized empty Git repository in /path/to/ml-inference-api/.git/
```

You should see a `.git` directory (it's hidden, hence `ls -la`).

**Checkpoint Questions:**
- What does the `.git` directory contain?
- What command shows you the current status of the repository?

Run `git status` now. What does it say?

---

### Task 1.3: Configure Repository-Specific Settings

Set up ML project-specific Git configurations.

**Instructions:**

```bash
# Set default branch name to 'main' (modern convention)
git config init.defaultBranch main

# Configure line endings (important for cross-platform teams)
# Linux/Mac:
git config core.autocrlf input
# Windows:
# git config core.autocrlf true

# Increase buffer size for large files
git config http.postBuffer 524288000

# Create useful aliases
git config alias.st status
git config alias.co checkout
git config alias.br branch
git config alias.ci commit
git config alias.unstage 'reset HEAD --'
git config alias.last 'log -1 HEAD --stat'

# Verify repository configuration
git config --local --list
```

**Checkpoint:**
Test an alias:
```bash
git st
# Should show: On branch main, No commits yet, nothing to commit
```

---

## Part 2: Creating Project Structure

### Task 2.1: Create Directory Structure

Create a professional directory structure for the ML project.

**Instructions:**

```bash
# Create directory structure
mkdir -p src/{api,models,preprocessing,utils}
mkdir -p tests/{unit,integration}
mkdir -p configs
mkdir -p scripts
mkdir -p docs

# Create initial files
touch README.md
touch requirements.txt
touch requirements-dev.txt
touch setup.py
touch .env.example
touch .gitignore
touch .gitattributes

# Create source code files
touch src/__init__.py
touch src/api/__init__.py
touch src/api/app.py
touch src/models/__init__.py
touch src/models/classifier.py
touch src/preprocessing/__init__.py
touch src/preprocessing/image.py
touch src/utils/__init__.py
touch src/utils/logging.py

# Create test files
touch tests/__init__.py
touch tests/unit/__init__.py
touch tests/unit/test_classifier.py
touch tests/integration/__init__.py

# Create configuration files
touch configs/default.yaml
touch configs/production.yaml

# Create scripts
touch scripts/download_model.sh
touch scripts/run_server.sh

# Verify structure
tree -L 2
```

**Expected Structure:**
```text
ml-inference-api/
├── .env.example
├── .gitattributes
├── .gitignore
├── README.md
├── requirements-dev.txt
├── requirements.txt
├── setup.py
├── configs/
│   ├── default.yaml
│   └── production.yaml
├── docs/
├── scripts/
│   ├── download_model.sh
│   └── run_server.sh
├── src/
│   ├── __init__.py
│   ├── api/
│   ├── models/
│   ├── preprocessing/
│   └── utils/
└── tests/
    ├── __init__.py
    ├── integration/
    └── unit/
```

**Checkpoint:**
Run `git status`. What files does it show?

---

### Task 2.2: Create .gitignore File

Create a comprehensive `.gitignore` file for ML projects.

**Instructions:**

Create `.gitignore` with this content:

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
env.bak/
venv.bak/
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
pip-wheel-metadata/
share/python-wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# Virtual Environments
.env
.venv
ENV/
env/
venv/

# IDEs
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Jupyter Notebooks
.ipynb_checkpoints
*.ipynb_checkpoints/

# Machine Learning
*.h5
*.hdf5
*.pkl
*.pickle
*.pt
*.pth
*.onnx
*.pb
saved_models/
checkpoints/
models/
*.model
*.weights

# Data
data/
datasets/
*.csv
*.tsv
*.dat
*.json
!configs/*.json
!configs/*.yaml
*.parquet
*.feather

# Logs and Experiment Tracking
logs/
*.log
mlruns/
.mlflow/
wandb/
runs/
tensorboard/

# Credentials and Secrets
.env
.env.local
.env.*.local
secrets/
*.key
*.pem
credentials.json
service-account.json
.aws/
.gcloud/

# Testing
.coverage
.pytest_cache/
.tox/
htmlcov/
.hypothesis/

# Documentation
docs/_build/
site/

# Compiled files
*.com
*.class
*.dll
*.exe
*.o

# Archives
*.zip
*.tar
*.tar.gz
*.rar
*.7z

# Temporary files
*.tmp
*.bak
*.swp
.cache/
```

**Save the file.**

**Checkpoint:**
```bash
git status
```

Notice that `data/`, `models/`, and other ignored directories don't appear in the status.

---

### Task 2.3: Create .gitattributes File

Configure file handling for ML projects.

**Instructions:**

Create `.gitattributes` with this content:

```gitattributes
# Auto detect text files and perform LF normalization
* text=auto

# Python files
*.py text eol=lf
*.pyi text eol=lf
*.pyx text eol=lf

# YAML files
*.yml text eol=lf
*.yaml text eol=lf

# Markdown
*.md text eol=lf

# Shell scripts
*.sh text eol=lf

# Binary files (don't attempt to diff)
*.pkl binary
*.pickle binary
*.h5 binary
*.hdf5 binary
*.pt binary
*.pth binary
*.onnx binary
*.pb binary
*.parquet binary
*.feather binary

# Images
*.jpg binary
*.jpeg binary
*.png binary
*.gif binary
*.ico binary
*.svg text

# Archives
*.zip binary
*.tar binary
*.gz binary
*.7z binary
*.rar binary
```

**Save the file.**

---

## Part 3: Creating Initial Content

### Task 3.1: Create README.md

Create a professional README for the project.

**Instructions:**

Edit `README.md`:

```markdown
# ML Inference API

A production-ready REST API for serving image classification predictions using PyTorch.

## Overview

This API provides endpoints for:
- Image classification with confidence scores
- Model version management
- Prediction logging and monitoring
- Health checks and metrics

## Tech Stack

- **Framework**: FastAPI
- **ML Framework**: PyTorch
- **Model**: ResNet-50 (pre-trained on ImageNet)
- **Containerization**: Docker
- **Deployment**: Kubernetes

## Project Status

🚧 **In Development**

Current version: 0.1.0

## Getting Started

### Prerequisites

- Python 3.11+
- pip
- Virtual environment tool (venv, conda, etc.)

### Installation

```bash
# Clone repository
git clone <repository-url>
cd ml-inference-api

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download model weights
bash scripts/download_model.sh
```

### Running Locally

```bash
# Start development server
bash scripts/run_server.sh
```

API will be available at `http://localhost:8000`

### Testing

```bash
# Run tests
pytest tests/

# Run with coverage
pytest tests/ --cov=src
```

## API Endpoints

- `POST /predict` - Upload image for classification
- `GET /health` - Health check
- `GET /metrics` - Prometheus metrics
- `GET /models` - List available model versions

## Configuration

Configuration files in `configs/`:
- `default.yaml` - Default settings
- `production.yaml` - Production overrides

## Project Structure

```
ml-inference-api/
├── src/           # Source code
├── tests/         # Test suite
├── configs/       # Configuration files
├── scripts/       # Utility scripts
└── docs/          # Documentation
```

## Contributing

1. Create feature branch: `git checkout -b feature/new-feature`
2. Make changes and commit: `git commit -m "Add new feature"`
3. Push to branch: `git push origin feature/new-feature`
4. Create Pull Request

## License

MIT License - see LICENSE file for details

## Authors

- Your Name <your.email@example.com>

## Acknowledgments

- PyTorch team for the pre-trained models
- FastAPI for the excellent web framework
```

**Save the file.**

---

### Task 3.2: Create requirements.txt

Create dependency file for the project.

**Instructions:**

Edit `requirements.txt`:

```text
# Web Framework
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0

# Machine Learning
torch==2.1.0
torchvision==0.16.0
numpy==1.26.0
pillow==10.1.0

# Utilities
pyyaml==6.0.1
python-dotenv==1.0.0
python-multipart==0.0.6

# Logging and Monitoring
structlog==23.2.0
prometheus-client==0.19.0

# HTTP Client
httpx==0.25.1
```

Edit `requirements-dev.txt`:

```text
-r requirements.txt

# Testing
pytest==7.4.3
pytest-cov==4.1.0
pytest-asyncio==0.21.1

# Linting and Formatting
black==23.11.0
flake8==6.1.0
mypy==1.7.0
isort==5.12.0

# Pre-commit hooks
pre-commit==3.5.0
```

**Save both files.**

---

### Task 3.3: Create Configuration Files

Create initial configuration files.

**Instructions:**

Edit `configs/default.yaml`:

```yaml
# Default Configuration for ML Inference API

server:
  host: "0.0.0.0"
  port: 8000
  workers: 4
  reload: false

model:
  name: "resnet50"
  version: "1.0.0"
  weights_path: "models/resnet50_weights.pth"
  device: "cpu"  # Options: cpu, cuda
  batch_size: 32

preprocessing:
  image_size: [224, 224]
  normalize_mean: [0.485, 0.456, 0.406]
  normalize_std: [0.229, 0.224, 0.225]

api:
  max_upload_size: 10485760  # 10 MB
  allowed_extensions:
    - jpg
    - jpeg
    - png
  rate_limit: 100  # requests per minute

logging:
  level: "INFO"
  format: "json"
  output: "stdout"

monitoring:
  enable_metrics: true
  metrics_port: 9090
```

Edit `configs/production.yaml`:

```yaml
# Production Configuration Overrides

server:
  reload: false
  workers: 8

model:
  device: "cuda"
  batch_size: 64

logging:
  level: "WARNING"
  output: "file"
  file_path: "/var/log/ml-api/app.log"

monitoring:
  enable_metrics: true
```

**Save both files.**

---

### Task 3.4: Create .env.example

Create template for environment variables.

**Instructions:**

Edit `.env.example`:

```bash
# Environment Variables Template
# Copy this file to .env and fill in actual values
# NEVER commit .env to Git!

# Application
ENVIRONMENT=development
DEBUG=true
SECRET_KEY=your-secret-key-here

# Model Storage
MODEL_STORAGE_PATH=./models
MODEL_CACHE_SIZE=1000

# AWS Credentials (if using S3 for model storage)
# AWS_ACCESS_KEY_ID=your-access-key
# AWS_SECRET_ACCESS_KEY=your-secret-key
# AWS_REGION=us-west-2
# S3_BUCKET=ml-models

# Database (if needed)
# DATABASE_URL=postgresql://user:password@localhost:5432/mlapi

# Redis (if using for caching)
# REDIS_URL=redis://localhost:6379/0

# Monitoring
# SENTRY_DSN=your-sentry-dsn
```

**Save the file.**

**Important:** Never create an actual `.env` file in this exercise. The `.gitignore` will prevent it from being tracked.

---

## Part 4: Making Your First Commits

### Task 4.1: Stage and Review Changes

Now that we have content, let's prepare our first commit.

**Instructions:**

```bash
# Check status
git status

# You should see many "Untracked files"

# Add all files to staging area
git add .

# Check status again
git status

# Review what's been staged
git diff --staged
```

**Expected Output:**
```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .env.example
        new file:   .gitattributes
        new file:   .gitignore
        new file:   README.md
        ... (many more files)
```

**Checkpoint Questions:**
- What's the difference between `git diff` and `git diff --staged`?
- Why don't we see `data/` or `models/` directories in the staging area?

---

### Task 4.2: Make First Commit

Create your first commit with a proper message.

**Instructions:**

```bash
# Commit with a descriptive message
git commit -m "Initial project structure

Set up ML inference API project with:
- Directory structure for source code, tests, and configs
- Python package structure with __init__.py files
- Comprehensive .gitignore for ML projects
- .gitattributes for proper file handling
- README with project overview
- Requirements files for dependencies
- Configuration templates (default and production)
- Environment variable template

This establishes the foundation for the image classification API."

# View commit
git log

# View commit with details
git show

# View commit statistics
git show --stat
```

**Expected Output:**
```text
[main (root-commit) abc123] Initial project structure
 25 files changed, 350 insertions(+)
 create mode 100644 .env.example
 create mode 100644 .gitattributes
 ... (list of files)
```

**Checkpoint:**
Your repository now has one commit! Run `git log --oneline` to see it.

---

### Task 4.3: Add Source Code Files

Now let's add some actual code to the project.

**Instructions:**

Edit `src/api/app.py`:

```python
"""
ML Inference API - Main Application

FastAPI application for serving ML model predictions.
"""

from fastapi import FastAPI, File, UploadFile, HTTPException
from fastapi.responses import JSONResponse
import structlog
from typing import Dict, List

from src.models.classifier import ImageClassifier
from src.preprocessing.image import preprocess_image

# Configure logging
logger = structlog.get_logger()

# Initialize FastAPI app
app = FastAPI(
    title="ML Inference API",
    description="REST API for image classification",
    version="0.1.0"
)

# Initialize classifier (will be loaded on startup)
classifier = None


@app.on_event("startup")
async def startup_event():
    """Load model on application startup."""
    global classifier
    logger.info("Loading model...")
    classifier = ImageClassifier()
    await classifier.load_model()
    logger.info("Model loaded successfully")


@app.get("/")
async def root():
    """Root endpoint - API information."""
    return {
        "name": "ML Inference API",
        "version": "0.1.0",
        "status": "running"
    }


@app.get("/health")
async def health_check():
    """Health check endpoint."""
    if classifier is None or not classifier.is_loaded():
        raise HTTPException(status_code=503, detail="Model not loaded")

    return {
        "status": "healthy",
        "model_loaded": True
    }


@app.post("/predict")
async def predict(file: UploadFile = File(...)) -> JSONResponse:
    """
    Predict image classification.

    Args:
        file: Uploaded image file

    Returns:
        JSON response with predictions
    """
    # Validate file type
    if not file.content_type.startswith("image/"):
        raise HTTPException(
            status_code=400,
            detail="File must be an image"
        )

    try:
        # Read and preprocess image
        image_bytes = await file.read()
        processed_image = await preprocess_image(image_bytes)

        # Get predictions
        predictions = await classifier.predict(processed_image)

        logger.info(
            "Prediction made",
            filename=file.filename,
            top_class=predictions[0]["class"]
        )

        return JSONResponse(content={
            "success": True,
            "predictions": predictions
        })

    except Exception as e:
        logger.error("Prediction failed", error=str(e))
        raise HTTPException(
            status_code=500,
            detail=f"Prediction failed: {str(e)}"
        )


@app.get("/models")
async def list_models() -> Dict[str, str]:
    """List available models."""
    if classifier is None:
        return {"models": []}

    return {
        "current_model": classifier.model_name,
        "version": classifier.version
    }
```

**Save the file.**

Edit `src/models/classifier.py`:

```python
"""
Image Classifier Module

Handles loading and inference for image classification models.
"""

import torch
import torchvision.models as models
from typing import List, Dict
import structlog

logger = structlog.get_logger()


class ImageClassifier:
    """Image classification model wrapper."""

    def __init__(self, model_name: str = "resnet50", device: str = "cpu"):
        """
        Initialize classifier.

        Args:
            model_name: Name of the model architecture
            device: Device to run inference on (cpu or cuda)
        """
        self.model_name = model_name
        self.device = device
        self.model = None
        self.version = "1.0.0"

    async def load_model(self):
        """Load pre-trained model."""
        logger.info(f"Loading {self.model_name} model...")

        # Load pre-trained ResNet50
        self.model = models.resnet50(pretrained=True)
        self.model.eval()
        self.model.to(self.device)

        logger.info(f"Model loaded on {self.device}")

    def is_loaded(self) -> bool:
        """Check if model is loaded."""
        return self.model is not None

    async def predict(self, image_tensor: torch.Tensor) -> List[Dict]:
        """
        Make prediction on preprocessed image.

        Args:
            image_tensor: Preprocessed image tensor

        Returns:
            List of predictions with class and confidence
        """
        if self.model is None:
            raise RuntimeError("Model not loaded")

        # Move to device
        image_tensor = image_tensor.to(self.device)

        # Inference
        with torch.no_grad():
            outputs = self.model(image_tensor)
            probabilities = torch.nn.functional.softmax(outputs[0], dim=0)

        # Get top 5 predictions
        top5_prob, top5_catid = torch.topk(probabilities, 5)

        predictions = []
        for i in range(5):
            predictions.append({
                "class_id": int(top5_catid[i]),
                "class": f"class_{top5_catid[i]}",  # Placeholder
                "confidence": float(top5_prob[i])
            })

        return predictions
```

**Save the file.**

---

### Task 4.4: Commit Code Changes

Make a separate commit for the code.

**Instructions:**

```bash
# Check what changed
git status

# Stage the files
git add src/api/app.py src/models/classifier.py

# Review changes before committing
git diff --staged

# Commit
git commit -m "Add FastAPI app and image classifier

Implemented:
- FastAPI application with predict endpoint
- ImageClassifier class for model inference
- Health check and model info endpoints
- Structured logging throughout
- Error handling for invalid inputs

The API can now accept image uploads and return
classification predictions using ResNet-50."

# View log
git log --oneline
```

**Expected Output:**
```text
abc123 Add FastAPI app and image classifier
def456 Initial project structure
```

---

### Task 4.5: Add More Files and Practice Selective Staging

Add preprocessing code, but stage files selectively.

**Instructions:**

Edit `src/preprocessing/image.py`:

```python
"""
Image Preprocessing Module

Handles image loading and preprocessing for model inference.
"""

import torch
from torchvision import transforms
from PIL import Image
import io
from typing import Union


# Standard ImageNet normalization
IMAGENET_MEAN = [0.485, 0.456, 0.406]
IMAGENET_STD = [0.229, 0.224, 0.225]


def get_preprocessing_transform():
    """
    Get image preprocessing transform.

    Returns:
        Composed transform for preprocessing
    """
    return transforms.Compose([
        transforms.Resize(256),
        transforms.CenterCrop(224),
        transforms.ToTensor(),
        transforms.Normalize(mean=IMAGENET_MEAN, std=IMAGENET_STD)
    ])


async def preprocess_image(image_bytes: bytes) -> torch.Tensor:
    """
    Preprocess image bytes for model input.

    Args:
        image_bytes: Raw image bytes

    Returns:
        Preprocessed image tensor
    """
    # Load image
    image = Image.open(io.BytesIO(image_bytes))

    # Convert to RGB if needed
    if image.mode != "RGB":
        image = image.convert("RGB")

    # Apply preprocessing
    transform = get_preprocessing_transform()
    image_tensor = transform(image)

    # Add batch dimension
    image_tensor = image_tensor.unsqueeze(0)

    return image_tensor


def validate_image(image_bytes: bytes) -> bool:
    """
    Validate that bytes represent a valid image.

    Args:
        image_bytes: Raw bytes

    Returns:
        True if valid image, False otherwise
    """
    try:
        Image.open(io.BytesIO(image_bytes))
        return True
    except Exception:
        return False
```

Edit `src/utils/logging.py`:

```python
"""
Logging Configuration

Structured logging setup for the application.
"""

import structlog
import logging
import sys


def configure_logging(level: str = "INFO", format_type: str = "json"):
    """
    Configure structured logging.

    Args:
        level: Logging level (DEBUG, INFO, WARNING, ERROR)
        format_type: Output format (json or console)
    """
    logging.basicConfig(
        format="%(message)s",
        stream=sys.stdout,
        level=getattr(logging, level.upper())
    )

    # Configure structlog
    if format_type == "json":
        processors = [
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.JSONRenderer()
        ]
    else:
        processors = [
            structlog.dev.ConsoleRenderer()
        ]

    structlog.configure(
        processors=processors,
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=True,
    )
```

**Now practice selective staging:**

```bash
# Check status
git status

# Stage only the preprocessing file
git add src/preprocessing/image.py

# Check status - logging.py should still be unstaged
git status

# Commit preprocessing
git commit -m "Add image preprocessing module

Implemented preprocessing pipeline:
- Image loading from bytes
- Resize and center crop to 224x224
- ImageNet normalization
- Tensor conversion
- Image validation

Preprocessing follows standard ImageNet transform pipeline
for compatibility with pre-trained models."

# Now stage and commit logging
git add src/utils/logging.py

git commit -m "Add structured logging configuration

Implemented logging setup with:
- Structured logging using structlog
- JSON and console output formats
- Configurable log levels
- Timestamp inclusion

This provides consistent, parseable logs for production
monitoring and debugging."

# View log
git log --oneline
```

**Expected Output:**
```text
ghi789 Add structured logging configuration
abc123 Add image preprocessing module
def456 Add FastAPI app and image classifier
jkl012 Initial project structure
```

---

### Task 4.6: Stage Changes by Hunk, Not by File

Task 4.5 split a commit by picking whole files. On a real project you'll
often make two unrelated changes **inside the same file** — a bug fix and a
new feature, say — and still want each in its own commit. `git add -p` (short
for `--patch`) walks you through each changed region one hunk at a time and
asks whether to stage it. This is the tool Lecture 01 flags as the way to
keep commits atomic when a single file has grown past one logical change.

**Step 1: Make two unrelated changes in one file**

Open `src/utils/logging.py` and add **both** of the following in the same
save, to simulate the "I made two changes before I remembered to commit"
situation this workflow is designed for.

Near the top of the file, add a helper:

```python
def redact_secrets(record: dict, keys=("password", "token", "api_key")) -> dict:
    """Return a shallow copy of record with sensitive keys masked."""
    return {k: ("***" if k in keys else v) for k, v in record.items()}
```

And at the end of `configure_logging`, add:

```python
    structlog.contextvars.bind_contextvars(service="ml-inference-api")
```

These are two separate concerns and belong in two commits.

**Step 2: Confirm Git sees two hunks**

```bash
git diff -- src/utils/logging.py
```

Git groups contiguous changed lines into a **hunk**. If your two additions
are far enough apart, the diff shows two independent hunks — exactly what
`git add -p` operates on.

**Step 3: Stage only the first hunk**

```bash
git add -p src/utils/logging.py
```

Git prints the first hunk and prompts:

```text
Stage this hunk [y,n,q,a,d,s,e,?]?
```

The keys you need to know now:

- `y` — stage this hunk
- `n` — skip this hunk (leave it unstaged)
- `s` — split the hunk into smaller pieces if Git bundled too much together
- `e` — manually edit the hunk if `s` still can't carve it apart
- `q` — quit immediately (earlier `y`/`n` answers are kept)
- `?` — show the full list

Press `y` on the `redact_secrets` hunk and `n` on the `bind_contextvars`
hunk.

**Step 4: Commit each change separately**

```bash
# Only the redact_secrets hunk is staged
git diff --staged -- src/utils/logging.py
# The bind_contextvars hunk is still in the working tree
git diff -- src/utils/logging.py

git commit -m "Add redact_secrets helper for structured logging

Mask password/token/api_key values before they reach stdout, so
credentials accidentally passed into log context don't end up in
production log aggregators."

# Now stage and commit the second hunk the normal way
git add src/utils/logging.py
git commit -m "Tag every log record with the service name

Bind service=\"ml-inference-api\" in configure_logging so
multi-service log pipelines can filter by source without parsing
the message body."

git log --oneline
```

**Checkpoint Questions:**

- If you accidentally say `y` to a hunk you meant to skip, how do you
  unstage just that hunk without touching the others? (Hint:
  `git restore --staged --patch`.)
- Why is a two-commit history worth the extra effort over one bundled
  `git add src/utils/logging.py`? Think about `git log -p`, `git revert`,
  and code review.
- When would you reach for `s` (split) versus `e` (edit the hunk)?

---

## Part 5: Working with Git History

### Task 5.1: Explore Your Commits

Learn to navigate your commit history.

**Instructions:**

```bash
# View commit history (full)
git log

# View commit history (one line per commit)
git log --oneline

# View last commit with details
git show

# View specific commit
git show def456  # Use actual hash from your log

# View only commit message
git log --oneline -1

# View commits with statistics
git log --stat

# View commits with actual changes
git log -p

# View last 2 commits
git log -2
```

**Checkpoint Question:**
What information does each commit contain?

---

### Task 5.2: Check Repository Status

Practice using `git status` at different stages.

**Instructions:**

```bash
# Current status (should be clean)
git status

# Create a new file
echo "# TODO: Add deployment documentation" > docs/deployment.md

# Check status - untracked file
git status

# Add the file
git add docs/deployment.md

# Check status - staged file
git status

# Modify the file
echo "## Prerequisites" >> docs/deployment.md

# Check status - modified staged file
git status

# See the difference
git diff
git diff --staged
```

**Checkpoint Questions:**
- What's the difference between what `git diff` and `git diff --staged` show?
- How do you unstage a file?

---

### Task 5.3: Practice Unstaging

Learn to unstage files if you change your mind.

**Instructions:**

```bash
# File is currently staged
git status

# Unstage it
git restore --staged docs/deployment.md

# Check status
git status

# File should be in working directory, not staged
```

---

### Task 5.4: Discard Changes

Practice discarding unwanted changes.

**Instructions:**

```bash
# File has unstaged changes
git status

# Discard changes (BE CAREFUL - this is permanent!)
git restore docs/deployment.md

# Check status
git status

# File should be gone (was untracked after unstaging)
```

**Warning:** `git restore` discards changes permanently. There's no undo!

---

### Task 5.5: Trace Who Changed a Line with `git blame`

`git log` tells you how the project evolved over time. `git blame` answers
the inverse question: for a specific line in a specific file, which commit
introduced it and who authored it? When you inherit a codebase — the normal
junior-engineer onboarding scenario — this is the command that replaces
guessing with evidence.

**Instructions:**

```bash
# Annotate every line in classifier.py with its commit, author, and date
git blame src/models/classifier.py

# Limit the output to a specific line range (lines 20 through 35)
git blame -L 20,35 src/models/classifier.py

# Use the short date format for scannable output
git blame --date=short src/models/classifier.py

# Ignore whitespace-only changes so a reformatter doesn't rewrite every author
git blame -w src/models/classifier.py
```

**How to read the output:**

```text
abc1234 (Your Name 2026-01-15 10:30:00 +0000  42) def predict(self, image):
```

The fields in order:

- Commit hash — the commit that last touched the line
- Author name
- Author date (when the author wrote the commit, not when it was pushed)
- Line number in the current file
- Line content

**From blame to the full story:**

Once `git blame` points you at a hash, follow that hash out to the commit it
names — and sometimes to its parent, if the real context lives one commit
earlier.

```bash
# Show the whole commit (message, diff, metadata)
git show abc1234

# Show the commit immediately before it — useful when the blamed commit
# only touched this line incidentally
git show abc1234^

# Walk the full history of just this file, including before renames
git log --follow -- src/models/classifier.py
```

The `--follow` flag tells `git log` to keep tracing a file across renames.
Without it, `git log -- src/models/classifier.py` stops as soon as that
path didn't exist, even if the same content lived at a different path in an
earlier commit.

**Checkpoint Questions:**

- Run `git blame src/api/app.py`. Which of your earlier commits introduced
  the `/predict` endpoint? Copy the hash and run `git show <hash>` — does
  the commit message explain *why* the endpoint was added?
- Why does `git blame -w` matter after a teammate runs Black (or any other
  formatter) across the whole codebase? Think about what would otherwise
  get re-attributed to the formatting commit.
- When would `git log --follow -- <path>` show you commits that
  `git log -- <path>` would miss? (Hint: it's about renames.)
- `git blame` only tells you the *last* commit that touched each line. If a
  line was added, deleted, then added again, which commit is shown? How
  might you dig back further? (See `git log -S "<exact text>"` in Exercise
  02 for the companion technique.)

---

### Task 5.6: Rename and Remove Tracked Files with `git mv` and `git rm`

Once a file is tracked, you shouldn't manage it with plain shell `mv` and
`rm`. Those commands change the working tree without touching the index, so
Git ends up with a deleted path plus an untracked path and you still have to
run `git add` and `git rm` to make the staging area match. The porcelain
commands `git mv` and `git rm` do both halves in one step: they change the
working tree AND stage the result, which is what you want almost every time.

**Set up a file to practice on:**

```bash
# Create a short-lived module you'll rename and then remove
cat > src/utils/metrics.py << 'EOF'
"""Placeholder metrics module — to be renamed to telemetry in a moment."""
EOF

git add src/utils/metrics.py
git commit -m "Add placeholder metrics module"
```

**Rename with `git mv`:**

```bash
git mv src/utils/metrics.py src/utils/telemetry.py

git status
# Expected output includes:
#   renamed: src/utils/metrics.py -> src/utils/telemetry.py
```

`git mv A B` is defined in the docs as being equivalent to running
`mv A B && git rm A && git add B`, but with two safety nets: it fails if `A`
isn't tracked or if `B` already exists, and it stages both halves atomically
so you can't forget one. Git itself doesn't store a "rename" operation in a
commit — every commit is just a snapshot of the tree. The "renamed:" label
in `git status` comes from Git's rename *detection*, which compares content
similarity between the deleted and added paths. Because `git mv` leaves the
content identical, detection almost always succeeds.

Commit the rename:

```bash
git commit -m "Rename metrics module to telemetry"

# Walk the file's history across the rename (requires --follow)
git log --follow -- src/utils/telemetry.py
```

**Remove with `git rm`:**

```bash
# Delete the file from the working tree and stage the deletion in one step
git rm src/utils/telemetry.py

git status
# Expected: "deleted: src/utils/telemetry.py" under "Changes to be committed"

git commit -m "Remove placeholder telemetry module"
```

If you had instead run shell `rm src/utils/telemetry.py`, `git status` would
show the deletion as **unstaged** and you'd still need `git add -u` (or
`git rm`) to stage it before committing.

**Untrack a file without deleting it — `git rm --cached`:**

Sometimes a file was committed earlier and now belongs in `.gitignore`
(because `.gitignore` only applies to UNTRACKED files — once Git tracks a
path, ignore rules for it are silently skipped). You want Git to stop
tracking the file but keep the working copy on disk.

```bash
# Create a file, track it, then commit so it's in history
echo "NOTES_FOR_ME=local" > scratch.env
git add scratch.env
git commit -m "Temporarily track scratch.env"

# Decide it shouldn't have been tracked. Untrack without deleting:
git rm --cached scratch.env

ls scratch.env          # File is still on disk
git status              # Shows "deleted: scratch.env" staged

git commit -m "Stop tracking scratch.env"

# Add a rule so it doesn't get re-added by `git add .` later
echo "scratch.env" >> .gitignore
git add .gitignore
git commit -m "Ignore scratch.env"

# Confirm the ignore rule now applies
git check-ignore -v scratch.env
```

This is the same recipe the Troubleshooting section uses for "a file in
.gitignore still shows up in git status." The fix is to untrack the file
once; from then on the `.gitignore` rule takes over.

**Checkpoint Questions:**

- Why does `git mv old new` produce a tidy "renamed:" line in `git status`
  while `mv old new` followed by `git add new` tends to show "deleted old"
  and "new file: new" as two unrelated entries? Which one survives
  `git log --follow`?
- If you delete a tracked file with the shell's `rm` instead of `git rm`,
  what does `git status` show, and what single command stages every pending
  deletion in the working tree at once? (Hint: `git add -u`.)
- When would you reach for `git rm --cached` instead of `git rm`? Give one
  realistic example from an ML project.
- What happens if you try `git mv src/utils/metrics.py src/utils/missing.py`
  when `src/utils/metrics.py` isn't tracked? Try it and read the error
  message — it tells you exactly what Git is checking for.

---

### Task 5.7: Peek Inside the `.git` Directory

Task 1.2 asked a checkpoint question that this exercise never actually
answered: *"What does the `.git` directory contain?"* Now that you have
several commits, a reflog, a rename, and an untracked-then-removed file in
history, the directory is populated enough to be worth touring. The payoff
is a concrete mental model — once you can point at a file on disk that
represents the staging area, "the three states" stops being a slide and
starts being something you can `ls`.

**Important:** everything under `.git/` is Git's private storage. Read it
freely, but do not edit it by hand. The commands below only inspect.

**Step 1: Tour the top level**

```bash
# From the project root
ls -la .git/
```

The entries you'll see most often, and what each one is for:

```text
HEAD          # Tiny text file naming the current branch
config        # Repository-local configuration (what `git config --local` writes)
description   # Only used by gitweb; harmless if you ignore it
index         # The staging area (binary — do not open in an editor)
hooks/        # Sample commit/push hooks (disabled unless renamed)
info/         # Per-repo excludes live in info/exclude
logs/         # Reflog — one line per ref movement
objects/      # Content-addressed object store (blobs, trees, commits)
refs/         # Named pointers (branches, tags)
```

The Pro Git book's chapter 10, "Git Internals," walks through each of
these in depth; the files above are the ones you'll touch day-to-day.

**Step 2: Read the simple pointer files**

```bash
# HEAD is just a tiny text file that names the current branch
cat .git/HEAD
# Expected: ref: refs/heads/main

# That branch ref is itself a tiny text file containing the current commit SHA
cat .git/refs/heads/main

# ...which matches the hash git log --oneline shows for the latest commit
git log -1 --oneline
```

You rarely need to read these files directly — `git rev-parse` resolves
any ref to its full SHA without reaching into the filesystem:

```bash
git rev-parse HEAD
git rev-parse refs/heads/main
git rev-parse main   # short form — Git searches refs/heads/, refs/tags/, etc.
```

**Step 3: Read an object with `git cat-file`**

Every commit, tree, and file version is stored as an **object** inside
`.git/objects/`, named by the SHA-1 hash of its content. `git cat-file`
is the official plumbing command for inspecting them.

```bash
# What type of object does HEAD resolve to? (commit, tree, blob, or tag)
git cat-file -t HEAD

# Pretty-print HEAD as a commit
git cat-file -p HEAD
```

The commit prints something like:

```text
tree abc123def456...
parent 789ghi012jkl...
author Your Name <you@example.com> 1734720000 +0000
committer Your Name <you@example.com> 1734720000 +0000

Initial project structure
```

Notice the commit object itself is tiny — it names a `tree` (the snapshot
of the working directory at commit time) and a `parent` commit. Follow
the `tree` SHA to see the directory listing:

```bash
# Pretty-print the tree the current commit points at
git cat-file -p HEAD^{tree}
```

Each entry under that tree is either another tree (a subdirectory) or a
blob (a file). Pick any blob SHA from the output and pretty-print it —
you'll see the file content exactly as it was in that commit:

```bash
git cat-file -p <blob-sha>
```

That's the whole storage model: commits point to trees, trees point to
blobs and other trees, and every object is addressed by the SHA of its
content.

**Step 4: Look at the reflog on disk**

```bash
# Human-readable view of every ref movement
git reflog

# Same data, raw, from the file Git writes to
cat .git/logs/HEAD
```

Each line is one ref movement: old SHA, new SHA, who, when, and which
command caused it. This is the file `git reflog` reads from, and it's
what Exercise 07's recovery techniques depend on — "lost" commits are
rarely gone; they're waiting here until Git's garbage collector prunes
unreachable objects.

**Step 5: Prove the staging area is a file**

The index is **not** a text file, but you can prove it exists and that
`git add` writes to it:

```bash
# Metadata only — do not try to cat the binary contents
ls -l .git/index

# git ls-files --stage prints a readable view of the same data
git ls-files --stage | head
```

Columns are: mode, blob SHA, stage number, path. When you run
`git add foo.py`, Git stores a new blob under `.git/objects/` for the
file's content and updates `.git/index` to point at that blob. A commit
then captures the current index as a new tree.

**Checkpoint Questions:**

- Open `.git/config` with `cat .git/config`. Which of the settings you
  made in Task 1.3 ended up here, and which ones are in `~/.gitconfig`
  instead? Why does Git split them that way?
- Run `git cat-file -p HEAD^{tree}` and follow one of the subtree SHAs
  with another `git cat-file -p`. Does the tree structure Git stores
  match the directory layout you see with `tree -L 2`?
- Which of the three Git states (working directory, staging area,
  repository) would survive if you ran `rm -rf .git/`? Which ones would
  be lost, and could you recover them from anywhere else?
- `git rev-parse HEAD` and `cat .git/refs/heads/main` print the same
  SHA today. Can you think of a situation where they would print
  *different* values? (Hint: what does `cat .git/HEAD` show after you
  `git checkout <some-commit-sha>` directly?)

---

## Part 6: Viewing Differences

### Task 6.1: Make Changes and Compare

Practice using `git diff` effectively.

**Instructions:**

Create a test script:

```bash
# Create new file
cat > scripts/test_api.sh << 'EOF'
#!/bin/bash
# Test script for ML Inference API

echo "Starting API tests..."

# Test health endpoint
curl http://localhost:8000/health

# Test root endpoint
curl http://localhost:8000/

echo "Tests complete"
EOF

# Make it executable
chmod +x scripts/test_api.sh

# Add and commit
git add scripts/test_api.sh
git commit -m "Add API testing script"
```

Now modify it:

```bash
# Modify the file
cat >> scripts/test_api.sh << 'EOF'

# Test models endpoint
curl http://localhost:8000/models
EOF

# View changes
git diff

# View with color highlighting
git diff --color-words

# Stage the changes
git add scripts/test_api.sh

# View staged changes
git diff --staged

# Commit
git commit -m "Add models endpoint test to testing script"
```

**Checkpoint Questions:**
- What does `git diff` show when nothing is staged?
- What does `git diff --staged` (also written as `git diff --cached`) show?

---

### Task 6.2: Compare Commits

`git diff` isn't just for pending changes. You can point it at any two commits
to see what changed between them — useful when preparing to open a pull request
or reviewing what a teammate pushed.

**Instructions:**

```bash
# Diff between the two most recent commits
git diff HEAD~1 HEAD

# Diff between HEAD and three commits back
git diff HEAD~3 HEAD

# Diff between two commits by hash (get hashes from `git log --oneline`)
git log --oneline
git diff <older-hash> <newer-hash>

# Two-dot range form (same meaning as above)
git diff <older-hash>..<newer-hash>
```

**How to read the direction of the diff:**

```text
git diff A B
```

reads as "what would you have to change in A to get B". Lines marked `-` are in
A but not B; lines marked `+` are in B but not A. Swapping the arguments flips
every `+` and `-`.

**Checkpoint:**

```bash
# What changed since you created the test script?
git log --oneline
# Find the commit hash for "Add API testing script" and compare to HEAD:
git diff <that-hash> HEAD
```

---

### Task 6.3: Scope a Diff to a File or Directory

On a real project, a diff across all files is too noisy to read. The `--` path
separator tells Git to limit the diff to specific files or directories.

**Instructions:**

```bash
# Diff a single file in the working tree
git diff -- scripts/test_api.sh

# Diff a single file between two commits
git diff HEAD~1 HEAD -- scripts/test_api.sh

# Diff an entire directory
git diff HEAD~2 HEAD -- src/

# Diff multiple paths
git diff HEAD~1 HEAD -- src/api/ src/models/
```

**Why the `--` matters:**

Without `--`, Git has to guess whether `scripts/test_api.sh` is a path or a
revision. The `--` is unambiguous: everything after it is a path. Get in the
habit of writing it even when it's not strictly required — it avoids
hard-to-debug errors when a filename happens to look like a branch or tag.

**Checkpoint:**

```bash
# Show only the changes to your testing script, ignoring everything else
git log --oneline -- scripts/test_api.sh
git diff HEAD~1 HEAD -- scripts/test_api.sh
```

---

### Task 6.4: Summarize Instead of Showing Every Line

For large diffs, you usually want a summary first — which files moved, how
much, and whether anything unexpected got pulled in — before you zoom in on
line-by-line changes.

**Instructions:**

```bash
# List only the file names that changed
git diff HEAD~3 HEAD --name-only

# List file names with change status (A=added, M=modified, D=deleted)
git diff HEAD~3 HEAD --name-status

# Compact per-file insertion/deletion counts
git diff HEAD~3 HEAD --stat

# Full numeric stats (machine-parseable: additions, deletions, path)
git diff HEAD~3 HEAD --numstat

# Overview of the whole history
git log --stat --oneline
```

**When to reach for each form:**

- `--name-only` — "which files does this touch?" Fast sanity check.
- `--name-status` — same, but catches accidental file deletions or renames.
- `--stat` — a visual bar chart; the right view for a pull request summary.
- `--numstat` — scripts and tooling; parses cleanly.

**Checkpoint:**

```bash
# How many lines did each commit add or remove so far?
git log --stat --oneline

# Which files changed since your first commit?
git log --oneline
git diff <first-commit-hash> HEAD --name-status
```

---

## Part 7: Validation and Testing

### Task 7.1: Verify Repository State

Run these commands to verify your repository is correct:

**Instructions:**

```bash
# Should show clean working tree
git status

# Should show ~6 commits
git log --oneline

# Verify .gitignore is working
mkdir data
echo "test" > data/test.csv
git status
# data/test.csv should NOT appear

# Verify directory structure
tree -L 2

# Verify files exist
ls -la src/api/
ls -la src/models/
ls -la configs/
```

**Expected Results:**
- Clean working directory
- Multiple commits in history
- Proper directory structure
- `.gitignore` preventing unwanted files from being tracked

---

### Task 7.2: Audit What Git Is Actually Tracking

`git status` only reports what changed since the last commit. It is not an
inventory of the repository. To answer "what's in this repo right now, and is
anything slipping past my `.gitignore`?" you need two other commands:
`git ls-files` to enumerate what Git is tracking, and `git check-ignore` to
debug why a specific file is (or isn't) ignored. For an ML project where an
accidentally-committed 5 GB model file or a leaked `.env` is a career-level
incident, this is the audit step that catches mistakes before `git push`.

**Instructions:**

```bash
# From the previous task, you still have data/test.csv on disk.
# Confirm Git is ignoring it:
git status --ignored --short

# List every file Git is currently tracking
git ls-files

# Count tracked files
git ls-files | wc -l

# Spot-check: are any model, data, or weight files tracked?
# (They shouldn't be — your .gitignore covers these extensions.)
git ls-files | grep -E '\.(pth|h5|pkl|onnx|csv|parquet)$' || echo "clean"

# List files that are NOT tracked and NOT ignored
# (i.e. new files you forgot to `git add`)
git ls-files --others --exclude-standard
```

**Ask Git why a specific path is ignored:**

```bash
# Create a file that SHOULD be ignored
mkdir -p models
touch models/resnet50.pth

# Ask Git which rule matched
git check-ignore -v models/resnet50.pth
# Expected: a line showing the source file, line number, and pattern
# that matched (something like: .gitignore:<n>:*.pth models/resnet50.pth)

# Try a path that is NOT ignored
git check-ignore -v README.md
# No output; exit code 1 — no rule matched.
```

The `-v` (verbose) flag prints the source (`.gitignore` or a parent
`.gitignore`), the line number of the matching rule, and the pattern itself.
When a `.gitignore` rule isn't behaving the way you expect, this is how you
debug it without guessing.

**Clean up the stray file before moving on:**

```bash
rm -rf models/resnet50.pth data/test.csv
```

**Checkpoint Questions:**

- Does the `git ls-files | grep` command find any model or data files? If it
  does, which `.gitignore` rule is missing?
- Which file and line in `.gitignore` matches `data/test.csv`? Use
  `git check-ignore -v` to find out.
- What's the difference between `git status`, `git status --ignored`, and
  `git ls-files --others --exclude-standard`? When would you reach for each?
- If `git ls-files` listed a file you don't want tracked — say, a `.env` that
  slipped in before `.gitignore` was written — how would you un-track it
  without deleting the working copy? (Hint: see the Troubleshooting section
  below.)

---

### Task 7.3: Layer `.gitignore` Rules Across Repo, Local, and User Scopes

Task 2.2 wrote a single `.gitignore` committed to the repo. Task 7.2 debugged
one matching rule with `git check-ignore -v`. In practice Git reads ignore
patterns from **three separate sources**, and when they disagree a precedence
order decides which rule wins. Getting this wrong is why "my `.gitignore`
rule isn't working" is one of the most common Git support questions — the
pattern you expect to fire is quietly being overridden by another source, or
the file was already tracked before the rule existed.

**The three sources (from `gitignore(5)`):**

- `.gitignore` files **inside the working tree** — committed, shared with
  the whole team. Patterns in deeper directories override patterns in
  shallower directories for paths under them.
- `$GIT_DIR/info/exclude` (i.e. `.git/info/exclude`) — per-repo, **not
  committed**. Use for files that are noise on *your* clone only (scratch
  notes, personal scripts, editor state specific to this checkout).
- The user-wide file named by `core.excludesFile` — one path configured in
  `~/.gitconfig`, applied to every repo on your machine. Use for OS and
  editor droppings (`.DS_Store`, `*.swp`, `.idea/`).

From `gitignore(5)`, the full precedence order, highest to lowest, is:
command-line pathspecs → `.gitignore` in the file's own directory or a
parent (deeper wins) → `.git/info/exclude` → the file named by
`core.excludesFile`. Within a single file, the **last matching pattern
decides the outcome** — this is how negation re-includes work.

**Step 1: Add a personal rule via `.git/info/exclude`**

```bash
# Create a scratch file that only matters on your machine
echo "// local debug notes" > NOTES.md
git status     # NOTES.md shows up as untracked

# Tell this clone of Git to ignore it, without touching the committed .gitignore
echo "NOTES.md" >> .git/info/exclude

git status     # NOTES.md is no longer listed
git check-ignore -v NOTES.md
# Expected: .git/info/exclude:<n>:NOTES.md    NOTES.md
```

Because `.git/info/exclude` lives under `.git/`, it is never pushed — the
pattern is visible only in your local clone. The committed `.gitignore` is
unchanged, so your teammate's `git status` would still show `NOTES.md` if
they created the same file.

**Step 2: Add a user-wide rule via `core.excludesFile`**

```bash
# Create a user-wide ignore file (the lecture uses ~/.gitignore_global;
# Git's XDG default when core.excludesFile is unset is ~/.config/git/ignore)
echo ".DS_Store" >> ~/.gitignore_global
echo "*.swp"     >> ~/.gitignore_global

# Point Git at it (once, globally)
git config --global core.excludesFile ~/.gitignore_global

# Prove the rule is active in this repo
touch .DS_Store
git check-ignore -v .DS_Store
# Expected: /home/you/.gitignore_global:1:.DS_Store    .DS_Store
```

`git check-ignore -v` always names the **source file and line** of the
rule that decided the outcome, so when a pattern is firing (or failing to
fire) you can tell at a glance which of the three sources is responsible.

**Step 3: Practice negation — and discover the parent-directory gotcha**

The committed `.gitignore` from Task 2.2 already contains a negation
pattern:

```gitignore
*.json
!configs/*.json
```

The leading `!` re-includes a path that an earlier rule excluded. Confirm
the effect:

```bash
touch configs/overrides.json                 # Inside configs/
touch src/scratch.json                       # Outside configs/

git status --short
# Expected: ?? configs/overrides.json   (visible to Git — not ignored)
# src/scratch.json does NOT appear       (ignored by *.json)

git check-ignore -v src/scratch.json
# Expected: .gitignore:<n>:*.json    src/scratch.json
```

Now try to re-include a file inside a directory that is itself ignored:

```bash
mkdir -p build
echo "build/"              >> .gitignore
echo "keep me"             >  build/IMPORTANT.txt
echo "!build/IMPORTANT.txt" >> .gitignore

git check-ignore -v build/IMPORTANT.txt
# Still ignored — the parent directory 'build/' matched first.
```

From `gitignore(5)`: *"It is not possible to re-include a file if a parent
directory of that file is excluded."* Git stops recursing into an ignored
directory, so a negation for something inside it never gets evaluated. If
you need to keep one file inside an otherwise-ignored directory, ignore
the **contents** of the directory instead of the directory itself:

```gitignore
# Instead of:
# build/
# !build/IMPORTANT.txt

# Write:
build/*
!build/IMPORTANT.txt
```

With `build/*`, Git still walks into `build/` (the directory is not
itself ignored), sees `IMPORTANT.txt`, matches it against `build/*`, and
then the later `!build/IMPORTANT.txt` rule re-includes it.

**Clean up before moving on:**

```bash
rm -f NOTES.md .DS_Store configs/overrides.json src/scratch.json
rm -rf build

# Revert the committed .gitignore if you don't want the extra 'build/' rules
git restore .gitignore

# Remove the NOTES.md line from .git/info/exclude by hand (open the file
# in your editor and delete that one line — the rest of the file may
# contain Git's default sample patterns)
```

**Checkpoint Questions:**

- Run `git check-ignore -v configs/default.yaml`. Is the file ignored or
  not, and which `.gitignore` line would be responsible for the decision
  if someone later added a blanket `*.yaml` rule?
- If your teammate's `git status` shows `NOTES.md` as untracked but yours
  does not, where is the rule hiding, and why can't you fix it for them
  with a commit?
- When does `.git/info/exclude` make sense versus just writing a
  `.gitignore` entry and committing it? Give one ML-specific example
  where the former is the right choice (hint: think about personal
  scratch notebooks vs. shared project conventions).
- Why does `build/*` with `!build/IMPORTANT.txt` work when `build/` with
  `!build/IMPORTANT.txt` does not? What does Git check first when it walks
  into `build/`?

---

## Challenge Tasks (Optional)

Ready for more? Try these additional challenges:

### Challenge 1: Add Tests

Create test files and commit them:

```bash
# Create test file
cat > tests/unit/test_classifier.py << 'EOF'
import pytest
from src.models.classifier import ImageClassifier

def test_classifier_initialization():
    """Test classifier can be initialized."""
    classifier = ImageClassifier()
    assert classifier.model_name == "resnet50"
    assert classifier.device == "cpu"
    assert not classifier.is_loaded()

def test_classifier_device():
    """Test classifier device setting."""
    classifier = ImageClassifier(device="cuda")
    assert classifier.device == "cuda"
EOF

git add tests/unit/test_classifier.py
git commit -m "Add unit tests for classifier initialization"
```

### Challenge 2: Fix a "Bug"

Simulate finding and fixing a bug:

```bash
# Create a "bug" by modifying a file
echo "# FIXME: Handle CUDA out of memory errors" >> src/models/classifier.py

# Stage and commit
git add src/models/classifier.py
git commit -m "Add FIXME note for CUDA OOM handling"

# Now "fix" it
# Edit the file to add proper error handling
# Then commit the fix
git add src/models/classifier.py
git commit -m "Fix: Add CUDA OOM error handling

Handle torch.cuda.OutOfMemoryError by automatically
falling back to CPU inference when GPU memory is exhausted.

Fixes #1"
```

### Challenge 3: Write Better Commit Messages

Short `-m "..."` messages are fine for trivial edits, but anything a reviewer
or future-you might need to understand later deserves a proper subject line
and body. This challenge walks through writing one end-to-end.

**Step 1: Make a meaningful change**

Add a `setup.cfg` that configures the linters the project already depends on
(`flake8` and `mypy` from `requirements-dev.txt`). This is a realistic change,
not a one-liner, so there's something substantive to describe.

```bash
cat > setup.cfg << 'EOF'
[flake8]
max-line-length = 100
extend-ignore = E203, W503
exclude = .git,__pycache__,venv,build,dist

[mypy]
python_version = 3.11
strict = true
ignore_missing_imports = true

[mypy-torch.*]
ignore_missing_imports = true
EOF

git add setup.cfg
```

**Step 2: Open the editor instead of using `-m`**

```bash
git commit
```

Git opens whichever editor you configured earlier (vim by default, or whatever
you set via `core.editor`). Write the message inside the editor — no `-m`.

**Step 3: Follow the seven rules from Lecture 01**

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject ("Add", not "Added" or "Adds")
6. Wrap the body at 72 characters per line
7. Use the body to explain **what** and **why**, not **how**

**Example of a good message for this commit:**

```text
Add linter and type-checker configuration

Project already depends on flake8 and mypy via requirements-dev.txt
but ships no configuration for either, so every contributor gets a
different set of warnings depending on their tool defaults.

Why:
- Lock in a 100-char line length so flake8 and Black agree
- Enable mypy strict mode so new code must carry type hints
- Silence the "missing imports" noise from PyTorch internals

How to verify:
- flake8 src/ runs without unexpected errors
- mypy src/ reports only genuine type issues
```

**Step 4: Inspect what you wrote**

```bash
# Show the commit you just made
git log -1

# Check the subject-line length (aim for 50 or fewer characters)
git log -1 --pretty=%s | wc -c

# Flag any body lines over 72 characters
git log -1 --pretty=%b | awk 'length($0) > 72 { print NR": "length($0)" chars: "$0 }'
```

The first command prints your commit. The second prints the subject length
(the count includes a trailing newline, so you'll see one more than the
character count). The third prints any body lines longer than 72 characters —
ideally it prints nothing.

**If you don't like what you wrote**, run `git commit --amend` to reopen the
editor on the last commit and rewrite the message in place. Exercise 02 goes
deeper on amending and rewriting history.

**Checkpoint:**

- Does your subject line survive the 50-character check?
- Does your body answer "why was this change necessary?" rather than
  "what did I type?"
- Could a teammate reading this commit six months from now understand the
  motivation without reading the diff?

---

## Troubleshooting

**Issue**: `*** Please tell me who you are.` when running `git commit`
```bash
# Cause: user.name and user.email were never configured.
# Solution: set them before committing (see Task 1.1).
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# To attach the correct identity to a commit you just made with the wrong one,
# re-run commit --amend after fixing the config:
git commit --amend --reset-author --no-edit
```

**Issue**: `fatal: not a git repository (or any of the parent directories): .git`
```bash
# Cause: you're outside the project directory, or git init was never run.
pwd                         # Confirm you're inside ml-inference-api
ls -la | grep .git          # Should list a .git directory
# If missing, re-run:
git init
```

**Issue**: `hint: Using 'master' as the name for the initial branch.`
```bash
# Cause: init.defaultBranch was not set before git init.
# Rename the existing branch in place:
git branch -m master main

# And set the default for future repos:
git config --global init.defaultBranch main
```

**Issue**: A file in `.gitignore` still shows up in `git status`
```bash
# Cause: the file was committed before it was added to .gitignore.
# .gitignore only applies to UNTRACKED files.
# Solution: untrack it (keeping the working copy), then commit.
git rm --cached path/to/file
git commit -m "Stop tracking file now covered by .gitignore"
```

**Issue**: `warning: LF will be replaced by CRLF` (or vice versa) on `git add`
```bash
# Cause: core.autocrlf is interacting with the .gitattributes rules.
# On Linux/macOS, use 'input' so Git stores LF but doesn't rewrite checkouts:
git config core.autocrlf input

# On Windows, 'true' converts to CRLF on checkout and back to LF on commit:
# git config core.autocrlf true

# .gitattributes rules like "* text=auto" take precedence and are the
# recommended way to normalize line endings across the team.
```

**Issue**: `git commit` opens an editor you don't know how to exit
```bash
# Default editor is vi/vim. To write and quit:
#   press Esc, then type :wq and press Enter
# To abandon the commit:
#   press Esc, then type :q! and press Enter

# To switch to a friendlier default:
git config --global core.editor "nano"      # or "code --wait" for VS Code
```

**Issue**: Accidentally ran `git init` in your home directory
```bash
# Cause: forgot to `cd ml-inference-api` first. Now your whole home
# directory is a repo.
# Solution: remove the stray .git directory. Make sure you are in $HOME
# and that there is no work you want to keep in it.
pwd                         # Must show /home/<you>, NOT the project dir
rm -rf .git                 # Deletes only the repo metadata, not your files
```

**Issue**: `git status` shows thousands of untracked files from `venv/` or `__pycache__/`
```bash
# Cause: the virtual environment or build artifacts were created before
# .gitignore existed, or the patterns don't match your directory names.
# Solution: confirm the patterns are in .gitignore, then verify with:
git check-ignore -v venv/
git check-ignore -v src/__pycache__/some.pyc
# Output names the .gitignore line that matched. No output = not ignored.
```

---

## Reflection Questions

Answer these questions to solidify your understanding:

1. **Why is `.gitignore` important for ML projects?**
   - What happens if you accidentally commit a 5GB model file?

2. **What's the difference between tracked and untracked files?**
   - How does Git treat them differently?

3. **Why make multiple small commits instead of one large commit?**
   - What are the benefits?

4. **What does "atomic commit" mean?**
   - Give an example from this exercise.

5. **What information should a good commit message contain?**
   - Review the commit message guidelines from Lecture 01.

6. **Why stage files before committing?**
   - Why not commit directly from the working directory?

7. **How would you undo the last commit if you made a mistake?**
   - (Hint: This is covered in Lecture 04, but think about what might work)

---

## Summary

Congratulations! You've completed Exercise 01. You learned:

- ✅ How to initialize a Git repository properly
- ✅ Configure Git for ML projects
- ✅ Create proper directory structures
- ✅ Write comprehensive `.gitignore` files
- ✅ Make atomic, well-documented commits
- ✅ Use the three-state Git workflow
- ✅ Navigate commit history
- ✅ Stage and unstage files selectively
- ✅ Use `git status` and `git diff` effectively
- ✅ Layer `.gitignore` rules across the repo, local, and user-wide scopes

### Key Commands Learned

```bash
git init                    # Initialize repository
git config                  # Configure Git
git status                  # Check repository status
git add                     # Stage changes
git add -p <file>           # Stage changes one hunk at a time
git commit                  # Create commit
git log                     # View history
git show                    # Show commit details
git diff                    # View unstaged changes
git diff --staged           # View staged changes
git diff HEAD~1 HEAD        # Compare two commits
git diff <a> <b> -- <path>  # Scope a diff to a file or directory
git diff --stat             # Summarize a diff by file
git restore                 # Discard or unstage changes
git ls-files                # List every file Git is tracking
git check-ignore -v <path>  # Show which .gitignore rule matched a path
git status --ignored        # Include ignored files in status output
git blame <file>            # Annotate each line with the commit that last changed it
git blame -L <a>,<b> <file> # Blame only a specific line range
git log --follow -- <path>  # Trace a file's history across renames
git mv <old> <new>          # Rename or move a tracked file (stages both halves)
git rm <file>               # Delete a tracked file and stage the removal
git rm --cached <file>      # Untrack a file without deleting the working copy
git rev-parse <ref>         # Resolve a ref (HEAD, main, tag) to its full SHA
git cat-file -t <ref>       # Print the type of an object (commit, tree, blob, tag)
git cat-file -p <ref>       # Pretty-print the contents of any Git object
git ls-files --stage        # Show the staging area (index) in a readable form
```

### Next Steps

- Complete Exercise 02 to learn more about commits and history
- Review Lecture 01 if any concepts are unclear
- Practice creating repositories for other projects

**Great job!** You've taken your first steps into version control for ML projects.
