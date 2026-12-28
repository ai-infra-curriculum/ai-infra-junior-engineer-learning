# Exercise 03: Branching for Feature Development

## Overview

**Difficulty**: Beginner to Intermediate
**Estimated Time**: 75-90 minutes
**Prerequisites**: Exercise 02 - Working with Commits and History, Lecture 02 - Branching and Merging

In this exercise, you'll learn how to effectively use Git branches for parallel feature development in ML projects. You'll practice creating branches, switching contexts, managing multiple features simultaneously, and cleaning up old branches.

## Learning Objectives

By completing this exercise, you will:

- Create and switch between feature branches
- Understand branch naming conventions
- Work on multiple features in parallel
- Use branches to isolate experimental work
- View and compare branches
- Delete merged and unmerged branches
- Apply branching strategies for ML projects
- Navigate between branches without losing work
- Use `git switch` and `git checkout` effectively

## Scenario

Your ML inference API is evolving. The team is working on multiple features simultaneously:
- Adding batch inference support
- Implementing model caching for faster predictions
- Adding Prometheus metrics export
- Experimenting with ONNX model support

Each feature needs to be developed in isolation to allow independent testing and deployment. You'll use Git branches to manage this parallel development.

## Prerequisites

Before starting, ensure you have:

```bash
# Repository from previous exercises
cd ml-inference-api

# Clean working directory
git status
# Should show: "nothing to commit, working tree clean"

# If you need a clean repo, commit or stash changes
git add .
git commit -m "wip: save current work"
```

---

## Part 1: Creating and Switching Branches

### Task 1.1: Understanding Branches

View your current branch structure.

**Instructions:**

```bash
# View current branch
git branch

# View all branches (including remote)
git branch -a

# View branches with last commit
git branch -v

# See where HEAD is pointing
cat .git/HEAD

# View commit that current branch points to
git log --oneline -1
```

**Expected Output:**
```text
* main
```

The `*` indicates your current branch.

---

### Task 1.2: Create Your First Feature Branch

Create a branch for batch inference support.

**Instructions:**

```bash
# Create branch for batch inference feature
git branch feature/batch-inference

# List branches
git branch

# Notice: you created the branch but didn't switch to it
# HEAD is still on main

# Switch to the new branch
git switch feature/batch-inference

# Alternative (older syntax, still works):
# git checkout feature/batch-inference

# Verify you're on the new branch
git branch
git status

# Create and switch in one command (shortcut)
git switch -c feature/model-caching

# Alternative:
# git checkout -b feature/model-caching

# View branches with commit info
git branch -v
```

**Expected Output:**
```text
* feature/model-caching
  feature/batch-inference
  main
```

---

### Task 1.3: Branch Naming Conventions

Learn and apply common branch naming patterns.

**Instructions:**

```bash
# Switch back to main
git switch main

# Create branches following conventions:

# Feature branches
git branch feature/prometheus-metrics
git branch feature/onnx-support

# Bug fix branches
git branch fix/memory-leak-preprocessing
git branch fix/timeout-handling

# Hotfix branches (urgent production fixes)
git branch hotfix/api-crash-on-large-images

# Experimental branches
git branch experiment/quantization
git branch experiment/tensorrt

# View all branches
git branch

# View in tree format
git log --oneline --graph --all --decorate
```

**Branch Naming Conventions:**

| Prefix | Use Case | Example |
|--------|----------|---------|
| `feature/` | New features | `feature/batch-inference` |
| `fix/` | Bug fixes | `fix/memory-leak` |
| `hotfix/` | Urgent production fixes | `hotfix/security-patch` |
| `experiment/` | Experimental work | `experiment/new-model` |
| `refactor/` | Code refactoring | `refactor/api-structure` |
| `docs/` | Documentation | `docs/api-guide` |
| `test/` | Testing improvements | `test/integration-tests` |

---

## Part 2: Working on Feature Branches

### Task 2.1: Implement Batch Inference Feature

Develop the batch inference feature on its branch.

**Instructions:**

```bash
# Switch to batch inference branch
git switch feature/batch-inference

# Verify you're on the right branch
git branch

# Create batch inference module
cat > src/api/batch.py << 'EOF'
"""
Batch Inference Module

Handles batch prediction requests for efficiency.
"""

from typing import List, Dict
from fastapi import UploadFile
import asyncio
import structlog

from src.models.classifier import ImageClassifier
from src.preprocessing.image import preprocess_image

logger = structlog.get_logger()


class BatchInferenceService:
    """Service for processing multiple images in batch."""

    def __init__(self, classifier: ImageClassifier, max_batch_size: int = 32):
        """
        Initialize batch inference service.

        Args:
            classifier: Image classifier instance
            max_batch_size: Maximum images per batch
        """
        self.classifier = classifier
        self.max_batch_size = max_batch_size
        logger.info("Batch inference service initialized", max_batch=max_batch_size)

    async def process_batch(self, files: List[UploadFile]) -> List[Dict]:
        """
        Process multiple images in batch.

        Args:
            files: List of uploaded image files

        Returns:
            List of prediction results
        """
        if len(files) > self.max_batch_size:
            raise ValueError(f"Batch size {len(files)} exceeds max {self.max_batch_size}")

        logger.info("Processing batch", num_images=len(files))

        # Preprocess all images concurrently
        preprocess_tasks = [
            preprocess_image(await f.read()) for f in files
        ]
        preprocessed_images = await asyncio.gather(*preprocess_tasks)

        # Run batch inference
        results = []
        for idx, image_tensor in enumerate(preprocessed_images):
            predictions = await self.classifier.predict(image_tensor)
            results.append({
                "file_index": idx,
                "filename": files[idx].filename,
                "predictions": predictions
            })

        logger.info("Batch processing complete", num_images=len(results))
        return results
EOF

# Commit the module
git add src/api/batch.py
git commit -m "feat(batch): add batch inference service

Implement BatchInferenceService for processing multiple images:
- Concurrent image preprocessing
- Configurable max batch size (default 32)
- Returns predictions for all images in batch

This improves throughput for bulk classification tasks."

# Add batch endpoint to API
cat > src/api/routes/batch.py << 'EOF'
"""
Batch Inference Routes

API endpoints for batch prediction.
"""

from typing import List
from fastapi import APIRouter, File, UploadFile, HTTPException
from fastapi.responses import JSONResponse

from src.api.batch import BatchInferenceService
from src.models.classifier import ImageClassifier

router = APIRouter()

# Initialize batch service (will be properly injected later)
classifier = ImageClassifier()
batch_service = BatchInferenceService(classifier, max_batch_size=32)


@router.post("/batch/predict")
async def batch_predict(files: List[UploadFile] = File(...)) -> JSONResponse:
    """
    Predict classifications for multiple images.

    Args:
        files: List of image files (max 32)

    Returns:
        JSON response with predictions for all images
    """
    if not files:
        raise HTTPException(status_code=400, detail="No files provided")

    if len(files) > 32:
        raise HTTPException(
            status_code=400,
            detail=f"Too many files. Maximum batch size is 32, got {len(files)}"
        )

    try:
        results = await batch_service.process_batch(files)
        return JSONResponse(content={
            "success": True,
            "batch_size": len(files),
            "results": results
        })
    except Exception as e:
        raise HTTPException(
            status_code=500,
            detail=f"Batch prediction failed: {str(e)}"
        )
EOF

# Create directory and commit
mkdir -p src/api/routes
git add src/api/routes/batch.py
git commit -m "feat(batch): add batch prediction endpoint

Add POST /batch/predict endpoint:
- Accepts up to 32 images per request
- Returns predictions for all images
- Validates batch size
- Error handling for batch failures

Example usage:
  POST /batch/predict
  files: [image1.jpg, image2.jpg, ...]"

# Add tests
cat > tests/unit/test_batch.py << 'EOF'
"""Tests for batch inference."""

import pytest
from src.api.batch import BatchInferenceService
from src.models.classifier import ImageClassifier


@pytest.fixture
def batch_service():
    """Create batch service for testing."""
    classifier = ImageClassifier()
    return BatchInferenceService(classifier, max_batch_size=5)


def test_batch_service_initialization(batch_service):
    """Test batch service initializes correctly."""
    assert batch_service.max_batch_size == 5
    assert batch_service.classifier is not None


def test_batch_size_validation(batch_service):
    """Test batch size validation."""
    # This would need actual UploadFile objects
    # Placeholder for proper test implementation
    assert batch_service.max_batch_size == 5
EOF

git add tests/unit/test_batch.py
git commit -m "test(batch): add batch inference tests

Add unit tests for batch service initialization and validation."

# View your work on this branch
git log --oneline
```

**Checkpoint:**
- How many commits are on this branch?
- Are these commits on the `main` branch?

---

### Task 2.2: Implement Model Caching Feature

Switch to another feature branch and develop in parallel.

**Instructions:**

```bash
# Switch to model caching branch
git switch feature/model-caching

# Notice: the batch inference files are gone!
ls src/api/batch.py  # File not found

# This is expected - you're on a different branch
# View branch status
git log --oneline -3

# Now implement caching
cat > src/utils/cache.py << 'EOF'
"""
Model Caching Module

Implements LRU cache for model predictions.
"""

from functools import lru_cache
from typing import Optional, Tuple
import hashlib
import pickle
import structlog
from datetime import datetime, timedelta

logger = structlog.get_logger()


class PredictionCache:
    """Cache for model predictions with TTL."""

    def __init__(self, max_size: int = 1000, ttl_seconds: int = 3600):
        """
        Initialize prediction cache.

        Args:
            max_size: Maximum number of cached predictions
            ttl_seconds: Time to live for cache entries
        """
        self.max_size = max_size
        self.ttl_seconds = ttl_seconds
        self.cache = {}
        self.timestamps = {}
        logger.info("Cache initialized", max_size=max_size, ttl=ttl_seconds)

    def _generate_key(self, image_bytes: bytes) -> str:
        """
        Generate cache key from image bytes.

        Args:
            image_bytes: Raw image bytes

        Returns:
            SHA256 hash as cache key
        """
        return hashlib.sha256(image_bytes).hexdigest()

    def get(self, image_bytes: bytes) -> Optional[dict]:
        """
        Get cached prediction.

        Args:
            image_bytes: Raw image bytes

        Returns:
            Cached prediction or None if not found/expired
        """
        key = self._generate_key(image_bytes)

        if key not in self.cache:
            logger.debug("Cache miss", key=key[:16])
            return None

        # Check TTL
        timestamp = self.timestamps.get(key)
        if timestamp:
            age = (datetime.now() - timestamp).total_seconds()
            if age > self.ttl_seconds:
                logger.debug("Cache entry expired", key=key[:16], age=age)
                self._remove(key)
                return None

        logger.debug("Cache hit", key=key[:16])
        return self.cache[key]

    def set(self, image_bytes: bytes, prediction: dict):
        """
        Cache prediction.

        Args:
            image_bytes: Raw image bytes
            prediction: Prediction result to cache
        """
        key = self._generate_key(image_bytes)

        # Evict oldest if at max size
        if len(self.cache) >= self.max_size:
            self._evict_oldest()

        self.cache[key] = prediction
        self.timestamps[key] = datetime.now()
        logger.debug("Cached prediction", key=key[:16])

    def _remove(self, key: str):
        """Remove key from cache."""
        self.cache.pop(key, None)
        self.timestamps.pop(key, None)

    def _evict_oldest(self):
        """Evict oldest cache entry."""
        if not self.timestamps:
            return

        oldest_key = min(self.timestamps, key=self.timestamps.get)
        logger.debug("Evicting oldest entry", key=oldest_key[:16])
        self._remove(oldest_key)

    def clear(self):
        """Clear all cache entries."""
        self.cache.clear()
        self.timestamps.clear()
        logger.info("Cache cleared")

    def stats(self) -> dict:
        """Get cache statistics."""
        return {
            "size": len(self.cache),
            "max_size": self.max_size,
            "ttl_seconds": self.ttl_seconds
        }


# Global cache instance
prediction_cache = PredictionCache()
EOF

git add src/utils/cache.py
git commit -m "feat(cache): implement prediction caching with TTL

Add PredictionCache for caching model predictions:
- LRU eviction policy
- Configurable TTL (default 1 hour)
- SHA256-based cache keys
- Cache statistics

Benefits:
- Reduces redundant inference
- Improves response time for duplicate requests
- Configurable cache size (default 1000 entries)"

# Update configuration
cat >> configs/default.yaml << 'EOF'

# Prediction Cache
cache:
  enabled: true
  max_size: 1000
  ttl_seconds: 3600
EOF

git add configs/default.yaml
git commit -m "config: add cache configuration settings"

# View this branch's history
git log --oneline
```

**Checkpoint:**
Run `git log --oneline --all --graph` to see both branches!

---

### Task 2.3: Quick Bug Fix on Main

Practice switching branches for urgent fixes.

**Instructions:**

```bash
# You're on feature/model-caching
# Urgent bug reported on main!

# Switch back to main
git switch main

# Verify your feature work is safely stored
ls src/utils/cache.py  # File not found (it's on the other branch)

# Create hotfix branch from main
git switch -c hotfix/fix-timeout

# Fix the issue
cat > src/api/middleware.py << 'EOF'
"""
API Middleware

Custom middleware for request processing.
"""

from fastapi import Request, HTTPException
from fastapi.responses import JSONResponse
import time
import structlog
import asyncio

from src.utils.rate_limiter import RateLimiter

logger = structlog.get_logger()
rate_limiter = RateLimiter()


async def logging_middleware(request: Request, call_next):
    """Log all requests with timing."""
    start_time = time.time()

    logger.info(
        "Request started",
        method=request.method,
        path=request.url.path,
        client=request.client.host
    )

    response = await call_next(request)
    duration = time.time() - start_time

    logger.info(
        "Request completed",
        method=request.method,
        path=request.url.path,
        status=response.status_code,
        duration_ms=duration * 1000
    )

    return response


async def rate_limit_middleware(request: Request, call_next):
    """Apply rate limiting to requests."""
    if not rate_limiter.allow_request():
        wait_time = rate_limiter.get_wait_time()
        logger.warning(
            "Rate limit exceeded",
            client=request.client.host,
            wait_time=wait_time
        )
        return JSONResponse(
            status_code=429,
            content={
                "error": "Rate limit exceeded",
                "retry_after": wait_time
            }
        )

    return await call_next(request)


async def timeout_middleware(request: Request, call_next):
    """Enforce request timeout."""
    try:
        # 30 second timeout for all requests
        response = await asyncio.wait_for(
            call_next(request),
            timeout=30.0
        )
        return response
    except asyncio.TimeoutError:
        logger.error(
            "Request timeout",
            method=request.method,
            path=request.url.path
        )
        return JSONResponse(
            status_code=504,
            content={"error": "Request timeout"}
        )
EOF

git add src/api/middleware.py
git commit -m "fix: add timeout middleware to prevent hanging requests

Add timeout_middleware to enforce 30-second timeout on all requests.
Prevents server resources from being tied up by slow clients.

Returns 504 Gateway Timeout on timeout."

# View all branches
git branch -v
```

---

## Part 3: Viewing and Comparing Branches

### Task 3.1: Compare Branches

Learn to view differences between branches.

**Instructions:**

```bash
# List all branches
git branch -a

# View commits on feature/batch-inference not in main
git log main..feature/batch-inference --oneline

# View commits on feature/model-caching not in main
git log main..feature/model-caching --oneline

# View all commits on both feature branches
git log main..feature/batch-inference main..feature/model-caching --oneline

# Compare files between branches
git diff main feature/batch-inference

# Compare specific file
git diff main feature/batch-inference -- src/api/

# Show which files differ
git diff --name-only main feature/batch-inference

# Graphical view of all branches
git log --oneline --graph --all --decorate

# More detailed graph
git log --graph --all --decorate --pretty=format:"%h %an: %s"
```

**Checkpoint Exercise:**

Answer using Git commands:

1. How many commits are on `feature/batch-inference`?
2. How many commits are on `feature/model-caching`?
3. What files are different between `main` and `feature/batch-inference`?

```bash
# Answers:
git rev-list --count main..feature/batch-inference
git rev-list --count main..feature/model-caching
git diff --name-only main feature/batch-inference
```

---

### Task 3.2: View Branch History

Visualize branch relationships.

**Instructions:**

```bash
# Graphical history
git log --oneline --graph --all

# With dates
git log --graph --all --pretty=format:"%h %ad | %s%d [%an]" --date=short

# Only show branches
git log --oneline --graph --all --simplify-by-decoration

# See where branches diverged
git merge-base main feature/batch-inference
git log --oneline $(git merge-base main feature/batch-inference)

# Show commits on feature branch since branching
git log --oneline main..feature/batch-inference
```

---

### Task 3.3: `..` vs `...` — Asymmetric and Symmetric Ranges

Every command you ran in Task 3.1 used the two-dot form (`main..feature/...`).
Git also accepts a three-dot form, and the two mean genuinely different things.
Worse, the difference is **not the same** for `git log` and `git diff` — the
same syntax, different semantics. This is one of the top sources of "wait, why
does GitHub show fewer changes than my local diff?" confusion.

**The two forms, plainly:**

For `git log` (and anything that walks commits like `git rev-list`):

- `A..B` — commits reachable from `B` but not from `A`. One-sided.
- `A...B` — commits reachable from `A` or `B` but not both. The **symmetric
  difference** — useful when two branches have both moved since they diverged.

For `git diff`:

- `git diff A B` (or `git diff A..B`) — the diff from the tip of `A` to the
  tip of `B`. Includes everything that happened on `A` after the branches
  diverged, inverted.
- `git diff A...B` — the diff from the **merge-base** of `A` and `B` to the
  tip of `B`. Shows only what `B` has added since it branched off, ignoring
  anything that landed on `A` in the meantime. This is what GitHub's PR
  "Files changed" tab shows.

**Instructions:**

```bash
# Start on main for predictable output
git switch main

# Make sure both sides of the comparison have moved since the branches
# diverged — put a commit on main first so three-dot has something to hide.
cat >> README.md << 'EOF'

<!-- note added on main after branches diverged -->
EOF
git add README.md
git commit -m "docs: tiny note on main (for range-syntax demo)"

# --- git log: one-sided vs symmetric ---

# One-sided: commits on feature/batch-inference not yet on main
git log --oneline main..feature/batch-inference

# One-sided the other way: commits on main not on feature/batch-inference
# (this is the commit you just made)
git log --oneline feature/batch-inference..main

# Symmetric: commits on either side but not both, marked with < and >
# < = left side (main) only, > = right side (feature/batch-inference) only
git log --oneline --left-right main...feature/batch-inference

# --- git diff: tip-to-tip vs merge-base-to-tip ---

# Tip-to-tip: everything that differs between the two branches, including
# commits on main that aren't on the feature branch (inverted in the diff)
git diff --stat main feature/batch-inference

# Merge-base-to-tip: only what the feature branch has added since it
# branched off. GitHub's PR view uses this form.
git diff --stat main...feature/batch-inference

# Confirm the merge-base that three-dot diff is anchored at:
git merge-base main feature/batch-inference
```

**When to reach for which:**

- Reviewing a PR locally the way GitHub shows it: `git diff main...feature/x`.
- Asking "what have I added on this branch, independent of what main has done
  since": `git diff main...feature/x` or `git log main..feature/x`.
- Asking "what's different between these two branches as snapshots, both
  directions included": `git diff main feature/x`.
- Asking "which commits are unique to each side": `git log --left-right
  --oneline main...feature/x`.

**Checkpoint:**

- After the demo commit on `main` above, how many commits does
  `git log main..feature/batch-inference` show? How many does
  `git log feature/batch-inference..main` show? Why aren't they equal?
- Compare the file counts in `git diff --stat main feature/batch-inference`
  against `git diff --stat main...feature/batch-inference`. Which number
  matches what a reviewer would see on GitHub?

> Full syntax reference: `git help gitrevisions` (search for "Dotted Range
> Notations") and the "COMPARING BRANCHES" section of `git help diff`.

---

## Part 4: Managing Multiple Features

### Task 4.1: Switch Between Branches

Practice context switching.

**Instructions:**

```bash
# Work on batch inference
git switch feature/batch-inference

# Make a change
cat >> src/api/batch.py << 'EOF'


def validate_batch_size(num_files: int, max_size: int = 32) -> bool:
    """Validate batch size is within limits."""
    return 0 < num_files <= max_size
EOF

# Check status
git status

# Save work (commit it)
git add src/api/batch.py
git commit -m "feat(batch): add batch size validation helper"

# Switch to caching feature
git switch feature/model-caching

# Make a change there
cat >> src/utils/cache.py << 'EOF'


def get_cache_stats_summary():
    """Get human-readable cache statistics."""
    stats = prediction_cache.stats()
    return f"Cache: {stats['size']}/{stats['max_size']} (TTL: {stats['ttl_seconds']}s)"
EOF

git add src/utils/cache.py
git commit -m "feat(cache): add cache stats summary helper"

# View where you are
git branch

# View all branch tips
git branch -v
```

---

### Task 4.2: Create Experiment Branch

Use branches for experimental work.

**Instructions:**

```bash
# Switch to main
git switch main

# Create experiment branch
git switch -c experiment/onnx-runtime

# Add experimental ONNX support
mkdir -p src/models/onnx
cat > src/models/onnx/runtime.py << 'EOF'
"""
ONNX Runtime Integration (Experimental)

⚠️  EXPERIMENTAL - Not for production use!

Explores using ONNX Runtime for faster inference.
"""

import onnxruntime as ort
import numpy as np
from typing import List, Dict
import structlog

logger = structlog.get_logger()


class ONNXClassifier:
    """Experimental ONNX-based classifier."""

    def __init__(self, model_path: str):
        """
        Initialize ONNX classifier.

        Args:
            model_path: Path to ONNX model file
        """
        logger.warning("Loading experimental ONNX model")
        self.session = ort.InferenceSession(model_path)
        self.input_name = self.session.get_inputs()[0].name

    def predict(self, image_array: np.ndarray) -> List[Dict]:
        """
        Run inference with ONNX Runtime.

        Args:
            image_array: Preprocessed image array

        Returns:
            List of predictions
        """
        # Run inference
        outputs = self.session.run(None, {self.input_name: image_array})

        # Process outputs
        probabilities = outputs[0][0]
        top5_idx = np.argsort(probabilities)[-5:][::-1]

        predictions = []
        for idx in top5_idx:
            predictions.append({
                "class_id": int(idx),
                "confidence": float(probabilities[idx])
            })

        return predictions
EOF

git add src/models/onnx/
git commit -m "experiment: add ONNX Runtime integration

⚠️  EXPERIMENTAL BRANCH

Exploring ONNX Runtime for potential performance gains.

TODO:
- Benchmark against PyTorch
- Test accuracy parity
- Measure memory usage

DO NOT MERGE until thoroughly tested!"

# Mark as experimental in branch description
git config branch.experiment/onnx-runtime.description "Experimental ONNX Runtime support - do not merge"
```

---

## Part 5: Branch Cleanup

### Task 5.1: Delete Merged Branches

Learn to clean up completed branches.

**Instructions:**

```bash
# First, let's simulate a merged branch
git switch main

# Create a small feature
git switch -c feature/update-readme

# Make a change
cat >> README.md << 'EOF'

## Recent Updates

- Added batch inference support
- Implemented prediction caching
- Enhanced middleware with timeouts
EOF

git add README.md
git commit -m "docs: update README with recent features"

# Merge it to main (we'll learn merging in detail in Exercise 04)
git switch main
git merge feature/update-readme --no-edit

# Now the feature branch is merged
git log --oneline -3

# Try to delete the branch
git branch -d feature/update-readme

# Success! The -d flag only deletes merged branches

# List remaining branches
git branch
```

**Expected Output:**
```text
Deleted branch feature/update-readme (was abc123).
```

---

### Task 5.2: Delete Unmerged Branches

Handle deletion of branches with unmerged work.

**Instructions:**

```bash
# Try to delete an unmerged feature branch
git branch -d feature/batch-inference

# Error! Branch has unmerged changes
```

**Expected Output:**
```text
error: The branch 'feature/batch-inference' is not fully merged.
If you are sure you want to delete it, run 'git branch -D feature/batch-inference'.
```

```bash
# Git is protecting you from losing work!

# If you really want to delete it (CAREFUL!)
# git branch -D feature/batch-inference  # DON'T RUN THIS

# Instead, let's keep it
git branch

# View unmerged branches
git branch --no-merged

# View merged branches
git branch --merged
```

---

### Task 5.3: Rename Branches

Practice renaming branches.

**Instructions:**

```bash
# Create a poorly named branch
git switch -c feature/new-stuff

# Oops, that's a terrible name!
# Rename it while on the branch
git branch -m feature/prometheus-integration

# Verify
git branch

# You can also rename from another branch
git switch main
git branch -m feature/prometheus-integration feature/monitoring-prometheus

# Verify
git branch
```

---

## Part 6: Advanced Branch Operations

### Task 6.1: Track Remote Branches

Simulate working with remote branches.

**Instructions:**

```bash
# See all branches including remote tracking
git branch -a

# Currently you only have local branches

# Simulate what you'd see with remote:
# * main
#   feature/batch-inference
#   feature/model-caching
#   remotes/origin/main
#   remotes/origin/feature/batch-inference

# Set upstream for a branch
git switch feature/batch-inference

# When you push, you'd set upstream:
# git push -u origin feature/batch-inference

# Then you can see tracking info
git branch -vv
```

---

### Task 6.2: Stash Changes When Switching

Handle uncommitted changes when switching branches.

**Instructions:**

```bash
# Switch to a feature branch
git switch feature/model-caching

# Make changes but don't commit
echo "# TODO: Add cache warming" >> src/utils/cache.py

# Check status
git status

# Try to switch branches
git switch main

# Git might complain if changes conflict

# Solution 1: Stash changes
git stash push -m "WIP: cache warming idea"

# Now switch
git switch main

# Later, go back and restore
git switch feature/model-caching
git stash list
git stash pop

# Solution 2: Commit the work
git add src/utils/cache.py
git commit -m "wip: exploring cache warming"
```

---

## Part 7: Practical Workflow

### Task 7.1: Complete Feature Development Workflow

Practice a full feature development cycle.

**Instructions:**

```bash
# 1. Start from main
git switch main

# 2. Create feature branch
git switch -c feature/health-check-enhancements

# 3. Develop feature
cat > src/api/health.py << 'EOF'
"""
Enhanced Health Check

Provides detailed health status.
"""

from fastapi import APIRouter
from src.models.classifier import ImageClassifier
import psutil
import os

router = APIRouter()


@router.get("/health/live")
async def liveness():
    """Liveness probe - is service running?"""
    return {"status": "alive"}


@router.get("/health/ready")
async def readiness(classifier: ImageClassifier):
    """Readiness probe - is service ready for traffic?"""
    ready = classifier.is_loaded()
    status_code = 200 if ready else 503
    return {
        "status": "ready" if ready else "not ready",
        "model_loaded": ready
    }, status_code


@router.get("/health/metrics")
async def health_metrics():
    """Health metrics for monitoring."""
    process = psutil.Process(os.getpid())
    return {
        "cpu_percent": psutil.cpu_percent(),
        "memory_mb": process.memory_info().rss / 1024 / 1024,
        "disk_usage_percent": psutil.disk_usage('/').percent
    }
EOF

git add src/api/health.py
git commit -m "feat(health): add enhanced health check endpoints

Add three health endpoints:
- /health/live: Liveness probe
- /health/ready: Readiness probe with model check
- /health/metrics: System resource metrics

Compatible with Kubernetes health checks."

# 4. Add tests
cat > tests/unit/test_health.py << 'EOF'
"""Tests for health check endpoints."""

import pytest
from fastapi.testclient import TestClient
from src.api.app import app

client = TestClient(app)


def test_liveness():
    """Test liveness endpoint."""
    response = client.get("/health/live")
    assert response.status_code == 200
    assert response.json()["status"] == "alive"


def test_readiness():
    """Test readiness endpoint."""
    response = client.get("/health/ready")
    assert response.status_code in [200, 503]
    assert "model_loaded" in response.json()
EOF

git add tests/unit/test_health.py
git commit -m "test(health): add health endpoint tests"

# 5. Update docs
cat >> docs/api.md << 'EOF'

## Health Check Endpoints

### GET /health/live
Kubernetes liveness probe.

### GET /health/ready
Kubernetes readiness probe. Returns 503 if model not loaded.

### GET /health/metrics
System resource metrics (CPU, memory, disk).
EOF

git add docs/api.md
git commit -m "docs: document health check endpoints"

# 6. View your work
git log --oneline

# Ready for code review / merge!
```

---

### Task 7.2: Branch from a Specific Commit (Model Version Branches)

ML teams often need to keep an exact, rebuildable snapshot of a shipped model
so that production bug reports can be reproduced and hotfixes can be shipped
against the deployed version — not whatever happens to be on `main` today. The
usual pattern is a branch per released model version, created from the commit
that was actually trained and deployed.

**Instructions:**

```bash
# Start on a clean main
git switch main
git status

# `git branch <new-name> <start-point>` points the new branch at any ref:
# a commit SHA, a tag, HEAD, HEAD~N, another branch name. The current
# branch does NOT move — you're just placing a new label.

# Capture the current HEAD so you can refer back to it
git rev-parse HEAD

# Pretend the HEAD commit on main was trained and shipped as v1.0.0:
git branch model/v1.0.0 HEAD

# Pretend an earlier model shipped three commits back:
git branch model/v0.9.0 HEAD~3

# List the branches you just created, with their tip commits
git branch -v

# Confirm each branch points at the expected commit
git log --oneline -1 model/v1.0.0
git log --oneline -1 model/v0.9.0

# Notice: you're still on main. Creating a branch does not switch to it.
git branch --show-current
```

**Why this matters:**

When "Model v0.9 is misclassifying red lights" arrives from production, you
need the exact code, config, and preprocessing that shipped — not what's on
`main` today. A model version branch pins all three to a single commit, and
you can switch to it like any other branch to reproduce and patch:

```bash
git switch model/v0.9.0
# Reproduce the bug against the exact code that shipped.
# Create a hotfix branch from here (not from main) so the fix lands on
# the shipped version, not on current development:
git switch -c hotfix/v0.9.0-red-light-fix
```

Tags do a similar job for immutable release markers; branches are what you
want when you also need to commit onto the version (e.g. for hotfixes).

**Checkpoint:**

- Does `model/v1.0.0` point at the same commit as `main` right now? Why?
- Predict what `git log main..model/v0.9.0` prints before running it. Then run
  it and explain the result in terms of what commits are "on" each branch.

---

### Task 7.3: Toggle Between Branches with `git switch -`

As you context-switch between a feature branch and `main` — to review a PR,
grab a reference, run a hotfix — typing the full branch name every time gets
old. Git 2.23+ supports `git switch -`, which returns you to the previous
branch, exactly like `cd -` in the shell.

**Instructions:**

```bash
# Start somewhere known
git switch main

# Jump to a feature branch
git switch feature/batch-inference

# `-` means "the branch you were on before this one"
git switch -
# You're back on main

# Toggle again
git switch -
# Back on feature/batch-inference

# The shortcut keeps working across longer trips, too:
git switch main
git switch feature/model-caching
git switch -                 # → main
git switch -                 # → feature/model-caching
```

**How Git tracks "the previous branch":**

Every branch switch is recorded in `HEAD`'s reflog. The dash resolves to
`@{-1}` — the branch you were on one checkout ago. You can reach further back
with explicit syntax when you need to:

```bash
git switch @{-1}      # Same as git switch -
git switch @{-2}      # Two checkouts ago
```

**Checkpoint:**

```bash
# See the switches recorded as HEAD moves:
git reflog | head -5
```

Each line shows a `HEAD@{N}: checkout: moving from <A> to <B>` entry. That is
exactly the data `git switch @{-N}` indexes into.

---

### Task 7.4: Find Which Branches Contain a Commit

When a bug report lands with a specific commit SHA, or when you're deciding
whether a fix still needs to be backported, you need to answer: "Which
branches contain this commit? Which don't?" `git branch --contains` and its
inverse `--no-contains` answer both.

**Instructions:**

```bash
# Pick a commit to investigate
git log --oneline feature/batch-inference
# Copy a SHA from the output — e.g. the commit that added the batch service

# Which branches contain that commit?
git branch --contains <commit-sha>

# Which branches do NOT contain it?
git branch --no-contains <commit-sha>

# The flag also accepts any ref, not just raw SHAs
git branch --contains HEAD
git branch --contains main

# Related: which branches are fully merged into main, and which aren't?
git branch --merged main
git branch --no-merged main
```

**Why this matters:**

- **Bug triage.** "Does the fix in `abc123` need backporting to `model/v0.9.0`?"
  Run `git branch --contains abc123`. If the model branch isn't listed, the
  fix isn't there yet.
- **Release readiness.** Before cutting a release, `git branch --merged main`
  lists every branch whose work has made it in; `--no-merged main` lists the
  stragglers.
- **Safe cleanup.** `git branch --no-contains main` surfaces branches whose
  tip commit isn't reachable from `main` — the branches whose deletion would
  actually lose work. Delete freely from the `--merged` list, not from this
  one.

**Checkpoint:**

A short triage drill using a commit from your feature branch:

```bash
# 1. Pick a commit from feature/batch-inference
git log --oneline feature/batch-inference

# 2. Confirm main does NOT contain it (the feature hasn't merged)
git branch --contains <commit-sha>

# 3. Confirm the feature branch does
git branch --contains <commit-sha> | grep feature/batch-inference
```

---

### Task 7.5: Move Commits to the Right Branch (Forgot to Branch First)

The single most common branching mistake is the forgotten-branch mistake: you
sit down to add "a quick thing," commit directly to `main`, and only on the
second or third commit realise the work belongs on a feature branch. There is
a clean two-command fix that uses only pieces you already know — `git branch
<name>` from Task 7.2 to capture the current position, and `git reset --hard`
from Exercise 02 to rewind the branch pointer you committed to.

**Set up the mistake on purpose:**

Use a sacrificial branch so the real `main` in your exercise repo stays put.

```bash
git switch main
git switch -c demo/forgot-to-branch

# Pretend this branch is `main`. Make two commits that should have gone
# on a feature branch for a new metrics module.
mkdir -p src/metrics
cat > src/metrics/drift.py << 'EOF'
"""Drift detection for inference features (WIP)."""
EOF
git add src/metrics/drift.py
git commit -m "feat(metrics): sketch drift detection module"

cat > src/metrics/calibrate.py << 'EOF'
"""Calibration helper for classifier outputs (WIP)."""
EOF
git add src/metrics/calibrate.py
git commit -m "feat(metrics): add calibration helper"

# Here is the realisation moment: these two commits were supposed to
# land on feature/custom-metrics, not on the "main" you're pretending
# this branch is.
git log --oneline -3
```

**Fix in three steps:**

```bash
# 1. Point a new branch at the current commit. Your two commits are now
#    reachable from feature/custom-metrics — the work is safe.
git branch feature/custom-metrics

# 2. Rewind the branch you committed to back to where it started.
#    demo/forgot-to-branch had no commits of its own, so HEAD~2 is the
#    commit you started from.
git reset --hard HEAD~2

# 3. Switch to the branch that now holds the commits.
git switch feature/custom-metrics
git log --oneline -3
```

After step 3, the two commits live on `feature/custom-metrics` and
`demo/forgot-to-branch` is back to the commit it was created from.

**Why the order matters:**

`git branch feature/custom-metrics` creates a new branch at the *current*
HEAD and does not move HEAD — exactly the behaviour you confirmed in Task 7.2.
That pins the two commits to a name before you rewind the branch you are on.
If you reversed the order — ran `git reset --hard HEAD~2` first — the commits
would no longer be reachable from any branch, and recovering them would mean
reading SHAs out of the reflog (see the Troubleshooting section below).

Keeping work reachable from *some* named ref is Git's general safety rule.
Create the rescue branch first, rewind second.

**Cleanup:**

```bash
git switch main
# demo/forgot-to-branch is back to the same commit as main — safe to delete
# with -d because its tip is reachable from main.
git branch -d demo/forgot-to-branch
# Keep feature/custom-metrics if you want the practice work, or drop it:
# git branch -D feature/custom-metrics
```

**Checkpoint:**

- After step 1, run `git branch --show-current`. Did creating
  `feature/custom-metrics` move HEAD? Why not?
- Predict in writing what would happen if you reversed steps 1 and 2 —
  `git reset --hard HEAD~2` before `git branch feature/custom-metrics`.
  Where would the two commits live? How would you get them back?

---

### Task 7.6: Grab One File From Another Branch Without Switching

A full `git switch` swaps your whole working tree. Sometimes you only need
one file: the production `configs/default.yaml` from `main` while you're
mid-flight on a feature, a single `.py` module you already finished on
another branch, or a reference copy of a file you want to compare side by
side. Three Git commands do this without moving HEAD.

**Instructions:**

```bash
# Set up a situation where another branch has a file you want.
# You're going to be on feature/model-caching and pull just one file
# from feature/batch-inference's tip.
git switch feature/model-caching
git status

# --- Option A: view-only, no files touched ---
# `git show <ref>:<path>` prints the file at that ref to stdout.
# Great for a sanity check before you overwrite anything.
git show feature/batch-inference:src/api/batch.py | head -20

# --- Option B: copy the file into your working tree (Git 2.23+) ---
# `git restore --source=<ref> -- <path>` writes the file from <ref>
# into your working tree *without* switching branches. HEAD stays put.
git restore --source=feature/batch-inference --staged --worktree -- src/api/batch.py

# Confirm: you're still on feature/model-caching, but src/api/batch.py now
# exists here too.
git branch --show-current
git status
ls src/api/batch.py

# --- Option C: the older equivalent (works on any Git version) ---
# `git checkout <ref> -- <path>` does the same thing. Note the `--`
# which tells Git "treat what follows as paths, not a branch name."
# (Skip running this if you already ran Option B — it would be a no-op.)
# git checkout feature/batch-inference -- src/api/batch.py

# You now have an uncommitted file pulled from the other branch.
# Commit it here, drop it, or edit it like any other change.

# Clean up so this doesn't bleed into later tasks:
git restore --staged --worktree -- src/api/batch.py 2>/dev/null || true
rm -f src/api/batch.py
```

**Why this matters:**

- **Reference without disruption.** `git show branch:path` is read-only. No
  files on disk change, nothing to clean up. Perfect for "what did this look
  like on main?" while you keep working.
- **Targeted recovery.** If you only need one file that's on another branch —
  not a whole merge — `git restore --source=...` scopes the operation to that
  path and nothing else. No merge commit, no conflict resolution, no HEAD
  movement.
- **It stages, if you want.** `--staged --worktree` (as above) writes to both
  the index and the working tree so `git status` sees it as staged. Drop
  `--staged` to leave it unstaged; drop `--worktree` to only update the
  index.

The deprecation story: `git restore` and `git switch` were introduced in
Git 2.23 (Aug 2019) to split the overloaded responsibilities of
`git checkout`. `git checkout <ref> -- <path>` still works on every Git
version and is what you'll see in older tutorials and Stack Overflow answers.

**Checkpoint:**

- Why didn't `git restore --source=feature/batch-inference -- src/api/batch.py`
  change your current branch? (Hint: compare against `git switch
  feature/batch-inference`, which does.)
- What's the difference between `git show feature/batch-inference:src/api/batch.py`
  and `git restore --source=feature/batch-inference -- src/api/batch.py`?
  When would you reach for the first instead of the second?

---

### Task 7.7: Branches Are Pointers (A Peek Inside `.git/refs`)

Reflection Question 7 at the bottom of this exercise asks you to think about
what a branch *is* — a pointer, not a container. That's literal, not
metaphorical. A branch is a single line of text on disk: the SHA of the
commit it currently points at. Every branching operation you've practiced in
this exercise — create, switch, rename, reset, delete — is a cheap edit to a
file under `.git/refs/`.

Seeing those files directly explains:

- Why branching is fast — it's one file write, not a copy of history.
- Why `git branch <name>` from Task 7.2 doesn't move HEAD — it writes a new
  ref file without touching `HEAD` itself.
- Why `git switch` is instant — no `.git/refs/heads/*` file is rewritten;
  only `.git/HEAD` changes.
- Why deleted branches are recoverable for ~90 days — the commits stay in
  the object database; only the pointer is gone.

**Instructions:**

```bash
# List branches as files. Slashes in branch names become real subdirectories.
ls .git/refs/heads/

# Each file contains exactly one SHA — the branch tip.
cat .git/refs/heads/main
git rev-parse main
# These two outputs are identical. `git rev-parse` reads the same file,
# but it works even when refs have been packed (see "packed refs" below).

# Compare across branches:
cat .git/refs/heads/feature/batch-inference
git rev-parse feature/batch-inference

# HEAD is a special ref that answers "which branch am I on?"
cat .git/HEAD
# Prints something like:  ref: refs/heads/main
# When you're in detached HEAD (see Troubleshooting above), this holds a raw
# SHA instead of a `ref:` line.

# Switch branches and watch only HEAD change:
git switch feature/batch-inference
cat .git/HEAD
# Now:  ref: refs/heads/feature/batch-inference

git switch main
cat .git/HEAD
```

The ref files under `.git/refs/heads/` did not change when you switched
branches. Only `.git/HEAD` was rewritten. That one-line rewrite is what
"switching branches" is at the file-system level.

**Watch a branch move:**

```bash
# Create a branch and read its ref file.
git branch feature/pointer-demo
cat .git/refs/heads/feature/pointer-demo
git rev-parse feature/pointer-demo
# Same SHA. The branch is that file.

# Make a commit on it. The ref file is rewritten to point at the new commit.
git switch feature/pointer-demo
git commit --allow-empty -m "demo: empty commit to move the branch ref"
cat .git/refs/heads/feature/pointer-demo
# The SHA changed. The old SHA is still in the object database and still
# reachable from the reflog — the branch just points somewhere newer now.

# Rewind the branch one commit. Watch the SHA change again.
git reset --hard HEAD~1
cat .git/refs/heads/feature/pointer-demo
# The commit you reset past is still in the object database (recoverable via
# `git reflog`, covered in Exercise 07) — only the pointer moved.
```

**Why "pointer, not container" matters:**

- `git branch -d <name>` removes `.git/refs/heads/<name>`. The commits stay
  in the object database until garbage collection, which is why reflog
  recovery works.
- `git branch -m old new` is a file rename inside `.git/refs/heads/`. No
  commits move; no history is rewritten.
- `git reset --hard <sha>` rewrites one line of the ref file. The commits
  you reset past are still reachable via the reflog.
- `git branch <name> <start-point>` from Task 7.2 writes a new ref file
  containing the start-point's SHA. HEAD is untouched because HEAD was not
  the file being written.
- `git branch feature/custom-metrics` in Task 7.5 — before the
  `git reset --hard HEAD~2` — pinned two commits to a name by writing one
  ref file. That is what made the subsequent rewind safe: the commits were
  reachable from *some* ref before the ref you were on moved.

Every operation in this exercise is one of these cheap ref edits.

**Note on packed refs:**

On repositories that have run `git gc` or `git pack-refs` (or that were
cloned recently — modern `git clone` may pack refs by default), the
individual files under `.git/refs/heads/` may be absent, and their SHAs
consolidated into `.git/packed-refs` instead. The branches still exist;
they're just stored in one file rather than many. `git rev-parse <branch>`
is the portable way to read a ref's SHA regardless of where it's stored:

```bash
# If `cat .git/refs/heads/main` reports "No such file or directory",
# the refs are packed. Look here instead:
cat .git/packed-refs | head

# Either way, this works:
git rev-parse main
```

**Cleanup:**

```bash
git switch main
git branch -D feature/pointer-demo
```

**Checkpoint:**

- Predict the output of `cat .git/refs/heads/main`, then run it and compare
  against `git rev-parse main`. What do you notice? (If the first command
  fails with "No such file or directory," your refs are packed — see above.)
- After `git switch feature/batch-inference`, which single file inside
  `.git/` changed? What did it change from and to?
- Reconstruct Task 7.5 in terms of ref-file edits: describe, in order, what
  `git branch feature/custom-metrics` and `git reset --hard HEAD~2` each do
  to files under `.git/`. Why would reversing the order lose the commits?

> Full reference: `git help gitrepository-layout` documents every file under
> `.git/`, including `refs/heads/`, `HEAD`, and `packed-refs`. The
> "Branches" chapter of the Pro Git book (git-scm.com/book, chapter 3) also
> covers branches-as-pointers with the same conceptual framing.

---

### Task 7.8: Check Out Two Branches at Once with `git worktree`

Every example so far has assumed one working tree: one branch checked out
at a time, with `git switch` swapping your files on disk. That model breaks
down when long-running work on one branch collides with urgent work on
another — a model training run on `feature/new-architecture` that you don't
want to interrupt to review a PR on `main`, or a data-preprocessing job
that would see its input files silently rewritten the moment you switched
branches under it.

`git worktree` lets you check out a *second* branch in a separate directory
backed by the same repository. Each worktree has its own working tree and
its own `HEAD`; all worktrees share the same object database and refs.
Branching stays cheap, and switching becomes optional rather than
mandatory.

**Instructions:**

```bash
# Start on your busy feature branch — pretend an experiment is "running" here.
git switch feature/batch-inference

# Create a second worktree at ../ml-review, checked out to main.
# Git creates the directory; it must not already exist.
git worktree add ../ml-review main

# `../ml-review` is now a full working directory on main. The worktree you
# were in is unchanged — same branch, same files, same uncommitted work.
ls ../ml-review
git branch --show-current          # still feature/batch-inference

# Jump into the second worktree to review code on main.
cd ../ml-review
git branch --show-current          # main
git log --oneline -3

# Return to the feature worktree. Nothing moved while you were away.
cd -
git status

# See every worktree linked to this repository:
git worktree list
# Example output (paths and SHAs will differ):
#   /path/to/ml-inference-api   abc1234 [feature/batch-inference]
#   /path/to/ml-review          def5678 [main]

# Create a worktree on a brand new branch in one step with -b:
git worktree add -b feature/quick-fix ../ml-fix main
# Equivalent to the two-step form:
#   git branch feature/quick-fix main
#   git worktree add ../ml-fix feature/quick-fix

# When you're done with the review worktree, remove it. The branch stays
# in the repo — only the directory and Git's worktree metadata are removed.
git worktree remove ../ml-review

# If you moved or deleted a worktree directory with plain `rm -rf` or `mv`
# (instead of `git worktree remove`), Git still remembers it. Clean up the
# stale metadata with:
git worktree prune
```

**Why this matters for ML work:**

- **Don't interrupt training.** A training run reads from the files on disk
  in your worktree. `git switch` would rewrite those files mid-epoch. A
  second worktree lets you review a PR, grab a config from `main`, or ship
  a hotfix while epoch 42 is still running in the first worktree.
- **Parallel experiments without stashing.** Task 6.2 stashed uncommitted
  work to make switching safe; a second worktree lets you leave the
  uncommitted work exactly where it is and open a *separate* workspace for
  the other branch.
- **Clean side-by-side benchmarks.** To compare `main` against
  `experiment/onnx-runtime`, check both out at once in separate directories
  and run the same benchmark script against each — no checkout between
  runs, no doubt about which code produced which number.

**Rules Git enforces:**

- A branch can be checked out in **only one worktree at a time.** Trying to
  `git worktree add ../x main` while `main` is already checked out
  elsewhere fails with `fatal: 'main' is already used by worktree at <path>`.
  Use `-b <new-branch>` to create a fresh branch for the second worktree,
  or `--detach` to check out a commit without naming a branch.
- The target directory must not exist yet — Git creates it as part of the
  `add`. Point at a sibling path (e.g. `../ml-review`), not somewhere
  nested inside the current worktree.
- Worktrees share refs. A commit, branch rename, or branch deletion done in
  one worktree is immediately visible in every other worktree against the
  same repository, because `.git/refs/` is shared (see Task 7.7).

**Checkpoint:**

- Run `git worktree list` from either worktree. Do you see both entries?
  Which branch is each one on?
- From the second worktree, run `git branch`. Is the branch list the same
  as from the primary worktree? Why? (Hint: branches live in refs, and
  Task 7.7 showed those are shared across worktrees.)
- Try `git worktree add ../ml-review-2 main` while `main` is already
  checked out in another worktree. What error does Git print, and what
  problem is it protecting you from?

> Full reference: `git help worktree`. The `worktree` command was
> introduced in Git 2.5 and is part of every modern Git install.

---

### Task 7.9: Filter and Sort Branches When You Have a Lot of Them

Plain `git branch` lists every local ref, alphabetically, with no dates and
no way to narrow down. That is fine for the handful of branches in this
exercise, and painful once a real ML repository has dozens of them —
`experiment/quantization`, `experiment/tensorrt`, `experiment/distill-v1`,
`experiment/distill-v2`, and twenty more from the last quarter's ablations.
`git branch` has pattern matching, sort keys, and a sibling command
(`git for-each-ref`) that answer the questions that matter in triage: *which
branches are old, which were merged weeks ago and can be cleaned up, which
ones match a given prefix?*

**Instructions:**

```bash
# Start from a known branch.
git switch main

# --- Glob filter: show only branches whose name matches a pattern ---
# The pattern is a shell-style glob and supports *, ?, and character classes.
git branch --list 'feature/*'
git branch --list 'experiment/*'
git branch --list '*prometheus*'      # match anywhere in the name

# --- Sort by most-recently-updated branch first ---
# Keys come from `git for-each-ref` fields. `committerdate` is the commit
# date of the branch tip. Prefix with `-` for descending order.
git branch --sort=-committerdate
git branch --sort=committerdate       # oldest first — surface stale work

# Combine filters and sorts to answer real questions.

# "Which experiment branches have I touched most recently?"
git branch --list 'experiment/*' --sort=-committerdate

# "Which merged branches have been sitting in main the longest?"
# These are the safest cleanup candidates.
git branch --merged main --sort=committerdate

# "Which unmerged branches look stale and might be abandoned work?"
git branch --no-merged main --sort=committerdate

# --- Richer output with git for-each-ref ---
# `git branch` is a convenience wrapper over `git for-each-ref`. Go to the
# underlying command when you want fields that `git branch` won't print —
# committer date, author name, upstream, ahead/behind, anything else.
git for-each-ref \
    --sort=-committerdate \
    --format='%(committerdate:short) %(refname:short) [%(authorname)]' \
    refs/heads/

# Only experiment branches, with the same date-and-author annotation:
git for-each-ref \
    --sort=-committerdate \
    --format='%(committerdate:short) %(refname:short) [%(authorname)]' \
    'refs/heads/experiment/*'

# --- Multi-column display for crowded branch lists ---
# Avoids scrolling through a vertical list when `git branch` returns dozens.
git branch --column
```

**Why this matters for ML work:**

- **Experiment branches proliferate.** `experiment/quantization`,
  `experiment/tensorrt`, `experiment/distill-v1`, `experiment/distill-v2`…
  By quarter two, `git branch` is noise. `git branch --list 'experiment/*'
  --sort=-committerdate` turns it back into signal: current experiments on
  top, abandoned ones at the bottom.
- **Safe cleanup, prioritized.** Challenge 1 at the bottom of this exercise
  deletes all merged branches in one go. In a real repository you usually
  want to review before deleting, and the oldest merged branches are the
  obviously-safe starting point. `git branch --merged main
  --sort=committerdate` surfaces them in exactly that order.
- **Triage without opening a UI.** `git for-each-ref` with a custom format
  gives you dates, authors, and names in one line each — enough to decide
  what to keep, archive, or delete, without switching to GitHub.

**Available sort keys (common ones):**

| Key                 | Meaning                                              |
|---------------------|------------------------------------------------------|
| `committerdate`     | Commit date of the branch tip                        |
| `authordate`        | Author date of the branch tip                        |
| `refname`           | The branch name itself (default when `--sort` unset) |
| `objectname`        | The SHA of the branch tip                            |
| `upstream:trackshort` | `>` / `<` / `=` for ahead / behind / in sync      |

Prefix with `-` to reverse (e.g. `--sort=-committerdate` → newest first).
`git for-each-ref` accepts the same keys and many more; see
`git help for-each-ref` under the "FIELD NAMES" section.

**Checkpoint:**

- Run `git branch --sort=-committerdate`. Which of your branches moved most
  recently? Does the order match your mental model of which branches you've
  been working on?
- Run `git branch --merged main --sort=committerdate` and
  `git branch --no-merged main --sort=committerdate`. For each list, which
  branch would you consider deleting first, and why?
- Compare the output of `git branch --list 'experiment/*'` to
  `git for-each-ref --sort=-committerdate --format='%(committerdate:short)
  %(refname:short)' 'refs/heads/experiment/*'`. What does the second
  command tell you that the first doesn't?

> Full reference: `git help branch` (sort keys and `--list` patterns) and
> `git help for-each-ref` (full field list and format syntax).

---

### Task 7.10: Start a Separate History with an Orphan Branch

Every branch you've created so far shares a history with every other branch
in this exercise — they all trace back through some merge-base to the same
root commit. That's the default, and it's what you want for feature work
that will eventually merge back into `main`. For a small set of ML use
cases, though, you want the opposite: a branch that is *completely
disconnected*, a parallel line of history with no shared ancestor at all.

The canonical examples are the GitHub Pages `gh-pages` convention (a docs
site tracked in the same repository but not in `main`'s history) and the
"artifacts" pattern — tracking exported models, evaluation reports, or
benchmark CSVs on a side branch so those files never clutter `main`'s log.

The flag is `--orphan`, and — awkwardly — it behaves differently between
`git switch` and `git checkout`. This task covers both so you aren't
surprised later when the files on disk aren't what you expected.

**Instructions:**

```bash
# Start somewhere known.
git switch main
git status

# --- Create a truly empty orphan branch with git switch --orphan ---
# The branch is "unborn" (no commits yet). The index and working tree are
# cleared — every tracked file is removed from disk. Untracked files stay.
git switch --orphan docs/site

# Prove it: no commits, HEAD unborn on the new branch.
git status
git log --oneline 2>&1 || true
# fatal: your current branch 'docs/site' does not have any commits yet

# Make the root commit of this disconnected history.
echo "# Docs Site" > README.md
git add README.md
git commit -m "docs(site): initial empty docs branch"

# The commit has NO parent — it is a root commit.
git log --oneline
git cat-file -p HEAD | head -3
# tree ...
# author ...
# committer ...
# Notice: no `parent` line. A normal commit has one; a root commit has none.

# Confirm the two branches share no common history.
git merge-base main docs/site ; echo "exit=$?"
# Prints nothing and exits non-zero: the two branches have no merge-base.
```

**`git switch --orphan` vs. `git checkout --orphan` — not interchangeable:**

```bash
# Go back to main so the demo has files to carry over.
git switch main

# `git checkout --orphan` ALSO creates an unborn branch, but it does NOT
# clear the working tree. The files from the current branch stay in place
# and are staged as if you had `git add .`-ed them. The first commit on
# this orphan would include every one of them as a fresh root.
git checkout --orphan demo/orphan-with-files
git status                      # all current files staged

# Unstage without deleting on disk if you don't actually want them in the
# first commit of the new history:
git rm -rf --cached . > /dev/null
# (Use `git rm -rf .` instead if you want them removed from disk too.)

# Back to a clean state — switch away, then force-delete the unused branch.
git switch main
git branch -D demo/orphan-with-files
```

The split, in one sentence: `git switch --orphan` gives you a blank slate;
`git checkout --orphan` gives you a copy of the current branch's files
staged as a *new* root. Pick based on whether the new history should start
from nothing or inherit the current state.

**Why this matters for ML work:**

- **Docs site in the same repo.** A `gh-pages`-style documentation branch
  lives alongside `main` but has its own history — model code and
  generated HTML don't share commits. `git switch --orphan gh-pages` is
  how most tutorials bootstrap that convention.
- **Artifact and benchmark branches.** Some teams track generated outputs
  — evaluation reports, exported ONNX models, benchmark CSVs — on a side
  branch that is intentionally disconnected from `main`, so artifacts
  never show up in `git log main` and never make `main`'s diffs noisier
  than the source changes warrant.
- **Clean-slate rewrites.** When you're restarting a prototype that shares
  nothing meaningful with the current `main`, an orphan branch lets you
  commit the new direction without a cosmetic "big bang" commit that lies
  about its lineage.

**When NOT to reach for `--orphan`:**

Orphan branches have no shared ancestor with `main`, so merging one back
requires `git merge --allow-unrelated-histories` — Git refuses a normal
merge by default to protect you from accidentally stapling two unrelated
projects together. If the goal is normal integration into `main`, use a
regular feature branch. Orphans are for histories that will never merge.

**Checkpoint:**

- Right after `git switch --orphan docs/site` (before you commit anything),
  run `git log --oneline`. What does Git print, and why? What specifically
  has to happen before `git log` on this branch shows anything?
- Run `git merge-base main docs/site` once the orphan has at least one
  commit. What's the exit code, and what output does it produce? Explain
  in terms of what "merge-base" actually means.
- Describe in one sentence what would change if you had used
  `git checkout --orphan docs/site` instead. Which flag matches the empty-
  slate pattern you want for a `gh-pages`-style docs branch?

**Cleanup:**

```bash
git switch main
# The root commit of docs/site is not reachable from main, so `git branch
# -d` would refuse. Use -D to force-delete this disconnected branch.
git branch -D docs/site
```

> Full reference: `git help switch` and `git help checkout`, both under
> the `--orphan` entry — the two commands' different working-tree
> behavior is documented there.

---

### Task 7.11: Explore a Commit Without a Branch Using Detached HEAD

Task 7.2 created `model/v0.9.0` as a branch pinned to the commit that
shipped. That's the right move when you'll commit onto the version — a
hotfix, a documentation note, anything that needs a new commit. A lot of
the time, though, you just want to *look* at the state of a commit:
reproduce a bug report that says "this behaviour started around last
Tuesday", compare file layouts between two released models, or run a
benchmark script against the exact code that produced a cached number.
Creating a branch for every one of those read-only trips clutters
`git branch` output and leaves refs behind that nobody later knows
whether to delete.

`git switch --detach <ref>` moves `HEAD` directly onto a commit without
any branch pointing at it. The working tree becomes exactly the files at
that commit; you can read, inspect, and run anything; and when you
`git switch main` to leave, Git simply moves `HEAD` back — no branch to
clean up.

The name "detached" is accurate but misleading on first read. The
Troubleshooting section frames detached HEAD as an error state you
accidentally wander into (via `git checkout <sha>`). `git switch --detach`
makes it an *intentional* mode: you asked for the state, Git gave you the
state, and the message Git prints is informational, not a warning about a
mistake.

**Instructions:**

```bash
# Start somewhere known.
git switch main

# Pick any commit you want to inspect. Grab a SHA from an earlier task:
git log --oneline feature/batch-inference

# Detach HEAD onto that commit. Substitute your own SHA.
git switch --detach <commit-sha>

# Git prints a reminder that commits here are not on any branch.
# You are now at that commit — read, run, inspect whatever you need.
git status
# HEAD detached at <sha>
git log --oneline -3

# `git branch --show-current` prints an empty line in detached HEAD —
# there is no current branch, only a current commit.
git branch --show-current

# Compare against Task 7.7: HEAD now holds a raw SHA, not `ref: refs/...`.
cat .git/HEAD

# Files on disk match the commit exactly.
ls src/
# src/api/batch.py is present here because this commit is on
# feature/batch-inference, which added it.

# When you're done exploring, go back to a real branch.
git switch main
# Git prints: "Previous HEAD position was <sha> ...". That previous
# position is also in the reflog (see Task 7.3's `git reflog` output).
```

**Detaching onto branch tips, tags, and relative refs — not just SHAs:**

```bash
# Any ref works. Inspect the current tip of a branch without moving to it:
git switch --detach feature/batch-inference
git switch main

# Walk backwards from a branch tip with HEAD~N:
git switch --detach feature/batch-inference~2
# "feature/batch-inference, two commits before the tip"
git log --oneline -1
git switch main

# Tags work too, which is why model-version tags (v1.0.0, v0.9.0, ...)
# pair naturally with this command — a tag plus `--detach` gets you the
# exact shipped code with zero refs created:
#   git switch --detach v0.9.0
```

**If you accidentally commit in detached HEAD:**

Detached HEAD is read-only by convention, not by enforcement. Git will
let you commit — but those commits are not on any branch, and the next
`git switch <branch>` prints:

```text
Warning: you are leaving 1 commit behind, not connected to any branch:

  abc1234 experiment: scratch patch

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> abc1234
```

That message is Git's prompt: "capture these commits on a named branch
now, or they will eventually be garbage-collected." The safer habit is to
run `git switch -c <name>` *before* committing in a detached state — the
same rescue-first pattern as Task 7.5 — so commits land on a branch
immediately:

```bash
git switch --detach feature/batch-inference~2
# Realise you actually want to patch here.
git switch -c fix/old-batch-bug
# Now commits go onto fix/old-batch-bug, not into detached limbo.
```

**Why this matters for ML work:**

- **Reproduce a production state without creating a branch.** "Model
  v0.9.0 shipped from commit `abc123` — run the inference script against
  that code and confirm the bug reproduces." `git switch --detach abc123`,
  run the script, `git switch main`. Nothing to clean up.
- **Benchmark multiple historical commits.** Iterate over a list of SHAs,
  `git switch --detach` each one, run the benchmark, record the result.
  The working tree ends back on `main` and every number is tied to an
  exact SHA, not a branch that might move later.
- **Tags vs. branches for model versions (Task 7.2 revisited).** Use a
  branch (`model/v0.9.0`) when you need to commit onto that version — a
  hotfix, a note, anything that becomes a new commit. Use a tag plus
  `git switch --detach <tag>` when you only need to read, run, or
  reproduce. Reserve branches for versions you'll actually patch.

**Checkpoint:**

- Run `git switch --detach feature/batch-inference`, then
  `git branch --show-current`. What does Git print, and why? What *is*
  the current branch here?
- Inside detached HEAD, run `cat .git/HEAD`. Compare against Task 7.7's
  output when you were on a normal branch. What specifically is
  different, and why does that difference explain the "detached" name?
- You detach onto a commit, make one commit, then `git switch main`.
  What does Git print, and what happens to your new commit? What single
  command would have prevented the risk of losing it?

> Full reference: `git help switch` under the `--detach` entry. Older
> tutorials use `git checkout --detach <ref>` or bare `git checkout <sha>`
> for the same effect — both still work, but `git switch --detach` makes
> the intent explicit instead of looking like a typo.

---

## Validation

### Validate Your Branch Work

Check your branch structure.

**Instructions:**

```bash
# List all branches
git branch -a

# Should have at least:
# - main
# - feature/batch-inference
# - feature/model-caching
# - feature/health-check-enhancements
# - experiment/onnx-runtime
# - hotfix/fix-timeout

# View branch graph
git log --oneline --graph --all --decorate

# Count commits per branch
for branch in $(git branch | sed 's/^..//'); do
    echo "Branch: $branch"
    git log main..$branch --oneline | wc -l
done

# Check for uncommitted changes
git status
```

**Quality Checklist:**

- [ ] All features on separate branches
- [ ] Branch names follow conventions
- [ ] No uncommitted changes
- [ ] Main branch is clean
- [ ] Experimental work isolated

---

## Challenge Tasks

### Challenge 1: Branch Cleanup Script

Create a script to clean up old branches:

```bash
# Create cleanup script
cat > scripts/cleanup-branches.sh << 'EOF'
#!/bin/bash
# Clean up merged branches

echo "Merged branches (safe to delete):"
git branch --merged main | grep -v "main"

echo ""
echo "Delete these branches? (y/n)"
read answer

if [ "$answer" = "y" ]; then
    git branch --merged main | grep -v "main" | xargs git branch -d
    echo "Cleanup complete!"
fi
EOF

chmod +x scripts/cleanup-branches.sh
```

### Challenge 2: Branch Status Report

Create a branch status report:

```bash
git switch main

cat > scripts/branch-report.sh << 'EOF'
#!/bin/bash
# Generate branch status report

echo "=== Branch Status Report ==="
echo ""
echo "Current branch: $(git branch --show-current)"
echo "Total branches: $(git branch | wc -l)"
echo ""
echo "Branches ahead of main:"
for branch in $(git branch | sed 's/^..//'); do
    if [ "$branch" != "main" ]; then
        commits=$(git log main..$branch --oneline | wc -l)
        if [ $commits -gt 0 ]; then
            echo "  $branch: $commits commits"
        fi
    fi
done
EOF

chmod +x scripts/branch-report.sh
./scripts/branch-report.sh
```

---

## Troubleshooting

**Issue**: `error: Your local changes to the following files would be overwritten by checkout`
```bash
# Cause: you have uncommitted edits to a file that also differs on the target
# branch, so switching would silently lose your work. Git refuses by design.
# Solution 1: commit the work on the current branch
git add .
git commit -m "wip: save work before switching branches"

# Solution 2: stash the work and reapply it after switching
git stash push -m "WIP before switching branches"
git switch target-branch
# ...later, back on the original branch:
git stash pop

# Solution 3: discard the local changes (destructive — only if you don't want them)
# git restore .            # ⚠️  permanently drops unstaged edits
# git switch -f target     # ⚠️  --force / --discard-changes
```

**Issue**: `fatal: A branch named 'feature/x' already exists.`
```bash
# Cause: you ran `git branch feature/x` or `git switch -c feature/x` but a
# branch by that name is already in the repo (common after aborted work).
# Inspect it before overwriting:
git branch -v | grep feature/x
git log --oneline feature/x

# If it's safe to drop, delete first, then create:
git branch -d feature/x        # or -D if it has unmerged commits you want to lose
git switch -c feature/x

# If you want to keep both, pick a distinct name:
git switch -c feature/x-v2
```

**Issue**: `You are in 'detached HEAD' state.`
```bash
# Cause: you checked out a commit directly (e.g. `git checkout <sha>` or
# `git switch --detach`) instead of a branch. New commits here are NOT on any
# branch and will be garbage-collected once HEAD moves away.
# Solution: capture the current commit on a real branch BEFORE switching.
git switch -c rescue/detached-work
# Now the commits you made are safely on `rescue/detached-work` and you can
# merge, rebase, or discard them like any other branch.
```

**Issue**: `error: Cannot delete branch 'feature/x' checked out at '/path/to/repo'`
```bash
# Cause: you can't delete the branch you're currently on.
# Solution: switch away first, then delete.
git switch main
git branch -d feature/x
```

**Issue**: `error: The branch 'feature/x' is not fully merged.`
```bash
# Cause: `git branch -d` only deletes branches whose commits are reachable
# from another branch. The commits on feature/x would become unreachable.
# Safe path: confirm the work is preserved somewhere first.
git log --oneline main..feature/x      # Commits that would be lost

# If the work is already merged under a different name (e.g. a squash-merge
# from a PR), or you genuinely want to discard it, force-delete:
git branch -D feature/x                # ⚠️  commits become unreachable

# Recovery window: deleted commits linger in the reflog for ~90 days by default.
```

**Issue**: Deleted the wrong branch and want it back
```bash
# Cause: you ran `git branch -D` on a branch whose tip wasn't merged anywhere
# else. The branch name is gone, but the commit is still in the reflog.
# Find the last commit the branch pointed at:
git reflog | grep feature/x            # Look for the sha before deletion

# Recreate the branch at that commit:
git branch feature/x <commit-sha>

# Works as long as `gc.reflogExpireUnreachable` hasn't expired the entry
# (90 days by default per the git-reflog manual).
```

**Issue**: "Don't know which branch I'm on"
```bash
git branch                 # Current branch is marked with *
git status                 # First line: "On branch <name>"
git branch --show-current  # Prints just the name, scripting-friendly
```

**Issue**: `git: 'switch' is not a git command.`
```bash
# Cause: `git switch` and `git restore` were introduced in Git 2.23 (2019).
# Older systems may not have them.
git --version                           # Check your version
# Fallback to the older commands:
git checkout feature/x                  # same as: git switch feature/x
git checkout -b feature/x               # same as: git switch -c feature/x
# Upgrading Git (via your package manager) is the better long-term fix.
```

**Issue**: `git branch -a` still lists remote branches that were deleted on the server
```bash
# Cause: remote-tracking refs (origin/feature/x) are cached locally and
# don't update until you prune them.
git fetch --prune                       # Removes stale remotes/origin/* refs
# Or configure automatic pruning on every fetch:
git config --global fetch.prune true
```

**Issue**: Created a branch from the wrong base (e.g. from `feature/x` instead of `main`)
```bash
# Cause: `git switch -c new-branch` branches from HEAD, so if you were on the
# wrong branch, your new branch inherits its commits.
# Fix before adding new commits: move the branch to the correct base.
git switch wrong-base-branch
git branch -f new-branch main          # Reset new-branch to point at main
git switch new-branch

# If you've already committed, rebase the new work onto main:
git switch new-branch
git rebase --onto main wrong-base-branch
```

---

## Reflection Questions

Answer these to solidify your understanding:

1. **Why use feature branches instead of committing to main?**
   - What goes wrong if two engineers push half-finished features to `main` on the same day?

2. **When should you create a branch vs. committing to main?**
   - Is a one-line typo fix worth its own branch? What about a config tweak that ships to production?

3. **What's the purpose of experiment branches?**
   - What signal does the `experiment/` prefix send to a reviewer skimming `git branch -a`?

4. **How do branches help with code review?**
   - What would reviewing a pull request look like if everyone committed directly to `main`?

5. **What's the difference between `-d` and `-D` when deleting branches?**
   - Which one does Git use to protect you, and from what specific loss?

6. **How do you handle switching branches with uncommitted work?**
   - Compare committing a WIP, stashing, and force-switching. When is each the right choice?

7. **Why does `git log --oneline` on a feature branch not show the feature branch's commits on `main`?**
   - (Hint: think about what a branch *is* — a pointer, not a container.)

---

## Summary

Congratulations! You've completed Exercise 03. You learned:

- ✅ Creating and switching between branches
- ✅ Branch naming conventions
- ✅ Parallel feature development
- ✅ Comparing and visualizing branches
- ✅ Managing multiple features simultaneously
- ✅ Deleting merged and unmerged branches
- ✅ Handling uncommitted changes when switching
- ✅ Complete feature development workflow
- ✅ Branches as pointers (what a branch really is on disk)
- ✅ Checking out two branches at once with `git worktree`
- ✅ Filtering and sorting branches at scale with `--list`, `--sort`, and `git for-each-ref`
- ✅ Starting a separate history with `git switch --orphan` (and the difference from `git checkout --orphan`)
- ✅ Exploring a commit without creating a branch via `git switch --detach`

### Key Commands

```bash
git branch                       # List branches
git branch <name>                # Create branch at HEAD
git branch <name> <start-point>  # Create branch at a specific commit/ref
git switch <name>                # Switch branch
git switch -c <name>             # Create and switch
git switch -                     # Switch to previous branch
git branch -d <name>             # Delete merged branch
git branch -D <name>             # Force delete branch
git branch -m <new-name>         # Rename branch
git branch -v                    # List with commits
git branch --contains <commit>   # Branches that include a commit
git branch --no-contains <commit> # Branches that don't
git branch --merged <base>       # Branches fully merged into base
git log --graph --all            # Visualize branches
git diff branch1 branch2         # Compare branches (tip-to-tip)
git diff branch1...branch2       # Compare from merge-base (matches GitHub PR)
git log A..B                     # Commits on B not on A
git log --left-right A...B       # Commits unique to each side, labelled
git show <ref>:<path>            # View a file at another ref (no files touched)
git restore --source=<ref> -- <path>  # Copy one file from another ref into worktree
git rev-parse <ref>              # Print the SHA a branch/ref points at
git worktree add <path> <branch> # Check out <branch> in a second directory
git worktree list                # List every worktree for this repo
git worktree remove <path>       # Remove a worktree (branch stays)
git branch --list '<pattern>'    # Filter branches by glob (e.g. 'feature/*')
git branch --sort=-committerdate # Sort branches, most recently updated first
git for-each-ref --sort=-committerdate --format='%(committerdate:short) %(refname:short)' refs/heads/
                                 # Custom branch listing with dates and other fields
git switch --orphan <name>       # Start a disconnected history (empty worktree)
git checkout --orphan <name>     # Start a disconnected history (keep current files staged)
git merge-base <A> <B>           # Common ancestor of two refs (silent exit=1 if none)
git switch --detach <ref>        # Move HEAD onto a commit without creating a branch
git stash                        # Save uncommitted work
```

### Next Steps

- Complete Exercise 04 to learn merging and conflict resolution
- Practice branching in your projects
- Review Lecture 02 on branching strategies

**Excellent work!** You now know how to manage parallel development with Git branches.
