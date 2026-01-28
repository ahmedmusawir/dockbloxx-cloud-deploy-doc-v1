# DockBloxx – Successful Next.js Deployment to Cloud Run

**(Sharpness Lab Reference / No-Vibe Edition)**

## Context

This document captures the **first successful deployment** of a production-grade **Next.js 15 + WooCommerce** application to **Google Cloud Run**, using:

* Docker (multi-stage build)
* Cloud Build (`cloudbuild.yaml`)
* Secret Manager
* A lightweight `deploy.sh` entrypoint

This deployment was achieved **after multiple failed attempts**, primarily due to:

* Build-time vs runtime environment confusion
* Next.js SSG/ISR behavior
* Misunderstanding Cloud Run vs Cloud Build identities
* Incorrect assumptions about how secrets propagate

This doc records **what actually worked**, not what *should have* worked.

---

## The Core Problem We Faced

### 1. Next.js Build ≠ Runtime

DockBloxx uses:

* **SSG / ISR**
* `sitemap.xml` generation
* Server-side WooCommerce API calls **during build**

That means:

> **WooCommerce credentials MUST exist at build time**, not just runtime.

This is the single most important realization in the entire process.

---

### 2. Why Vercel “Just Works”

Vercel:

* Injects env vars **before** `next build`
* Runs build inside a trusted environment
* Automatically handles build-time secrets

Cloud Run **does not do this by default**.

So we had to replicate that behavior explicitly.

---

## Final Architecture (What Actually Worked)

```
Local machine
   ↓
deploy.sh
   ↓
Cloud Build
   ├─ docker build (with secrets injected at build-time)
   ├─ docker push
   └─ gcloud run deploy
          ↓
       Cloud Run
```

Key insight:

> **Cloud Build builds the image**
> **Cloud Run only runs it**

---

## Files That Matter

### 1. `Dockerfile` (Final Working Version)

Key rules:

* Build happens in **Stage 2**
* Secrets must exist **before `npm run build`**
* Runtime image stays clean

```dockerfile
# --- STAGE 1: DEPENDENCIES ---
FROM node:18-alpine AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json yarn.lock* package-lock.json* pnpm-lock.yaml* ./

RUN \
  if [ -f yarn.lock ]; then yarn --frozen-lockfile; \
  elif [ -f package-lock.json ]; then npm ci; \
  elif [ -f pnpm-lock.yaml ]; then yarn global add pnpm && pnpm i --frozen-lockfile; \
  else echo "Lockfile not found." && exit 1; \
  fi

# --- STAGE 2: BUILDER ---
FROM node:18-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1

# BUILD-TIME SECRETS (must exist before build)
ARG WOOCOM_CONSUMER_KEY
ARG WOOCOM_CONSUMER_SECRET
ARG STRIPE_SECRET_KEY
ARG NEXT_PUBLIC_APP_URL
ARG NEXT_PUBLIC_BACKEND_URL
ARG NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY

ENV WOOCOM_CONSUMER_KEY=$WOOCOM_CONSUMER_KEY
ENV WOOCOM_CONSUMER_SECRET=$WOOCOM_CONSUMER_SECRET
ENV STRIPE_SECRET_KEY=$STRIPE_SECRET_KEY
ENV NEXT_PUBLIC_APP_URL=$NEXT_PUBLIC_APP_URL
ENV NEXT_PUBLIC_BACKEND_URL=$NEXT_PUBLIC_BACKEND_URL
ENV NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=$NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY

RUN npm run build

# --- STAGE 3: RUNNER ---
FROM node:18-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT=3000

CMD ["node", "server.js"]
```

---

### 2. `cloudbuild.yaml` (The Vercel Replica)

This is the **real magic**.

It does **three things**:

1. Injects secrets securely
2. Builds the Docker image
3. Deploys to Cloud Run

```yaml
substitutions:
  _SERVICE_NAME: "dockbloxx-dev-staging"
  _REGION: "us-east1"
  _NEXT_PUBLIC_APP_URL: "https://REPLACE_ME"
  _NEXT_PUBLIC_BACKEND_URL: "https://dockbloxx.mystagingwebsite.com"
  _NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY: "pk_test_REPLACE_ME"

steps:
  - name: "gcr.io/cloud-builders/docker"
    entrypoint: "bash"
    secretEnv:
      - "WOOCOM_CONSUMER_KEY"
      - "WOOCOM_CONSUMER_SECRET"
      - "STRIPE_SECRET_KEY"
    args:
      - "-c"
      - |
        docker build \
          --build-arg WOOCOM_CONSUMER_KEY="$$WOOCOM_CONSUMER_KEY" \
          --build-arg WOOCOM_CONSUMER_SECRET="$$WOOCOM_CONSUMER_SECRET" \
          --build-arg STRIPE_SECRET_KEY="$$STRIPE_SECRET_KEY" \
          --build-arg NEXT_PUBLIC_APP_URL="${_NEXT_PUBLIC_APP_URL}" \
          --build-arg NEXT_PUBLIC_BACKEND_URL="${_NEXT_PUBLIC_BACKEND_URL}" \
          --build-arg NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="${_NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY}" \
          -t "gcr.io/$PROJECT_ID/${_SERVICE_NAME}:$SHORT_SHA" \
          .

  - name: "gcr.io/cloud-builders/docker"
    args: ["push", "gcr.io/$PROJECT_ID/${_SERVICE_NAME}:latest"]

  - name: "gcr.io/google.com/cloudsdktool/cloud-sdk"
    entrypoint: "gcloud"
    args:
      [
        "run", "deploy", "${_SERVICE_NAME}",
        "--image", "gcr.io/$PROJECT_ID/${_SERVICE_NAME}:latest",
        "--region", "${_REGION}",
        "--platform", "managed",
        "--allow-unauthenticated",
        "--service-account", "stark-vertex-ai@$PROJECT_ID.iam.gserviceaccount.com",
        "--set-secrets",
        "WOOCOM_CONSUMER_KEY=woocom-consumer-key:latest,WOOCOM_CONSUMER_SECRET=woocom-consumer-secret:latest,STRIPE_SECRET_KEY=stripe-secret-key:latest",
        "--memory", "1Gi",
        "--max-instances", "1",
      ]

availableSecrets:
  secretManager:
    - versionName: projects/$PROJECT_ID/secrets/woocom-consumer-key/versions/latest
      env: "WOOCOM_CONSUMER_KEY"
    - versionName: projects/$PROJECT_ID/secrets/woocom-consumer-secret/versions/latest
      env: "WOOCOM_CONSUMER_SECRET"
    - versionName: projects/$PROJECT_ID/secrets/stripe-secret-key/versions/latest
      env: "STRIPE_SECRET_KEY"
```

---

### 3. `deploy.sh` (Human-Friendly Trigger)

This script:

* Supplies **only public values**
* Keeps YAML reusable
* Is safe to push to GitHub

```bash
#!/bin/bash
set -euo pipefail

PROJECT_ID="ninth-potion-455712-g9"
REGION="us-east1"
SERVICE_NAME="dockbloxx-dev-staging"

NEXT_PUBLIC_APP_URL="https://dockbloxx-dev-staging-952978338090.us-east1.run.app"
NEXT_PUBLIC_BACKEND_URL="https://dockbloxx.mystagingwebsite.com"
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_XXXX"

gcloud builds submit \
  --project "$PROJECT_ID" \
  --region "$REGION" \
  --config cloudbuild.yaml \
  --substitutions \
    _REGION="$REGION",\
    _SERVICE_NAME="$SERVICE_NAME",\
    _NEXT_PUBLIC_APP_URL="$NEXT_PUBLIC_APP_URL",\
    _NEXT_PUBLIC_BACKEND_URL="$NEXT_PUBLIC_BACKEND_URL",\
    _NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="$NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY"
```

---

## IAM Lessons (Critical)

### Why Builds Were Failing

* **Cloud Build runs as a robot**
* Not as *you*
* Not as Cloud Run

The build used:

```
952978338090@cloudbuild.gserviceaccount.com
```

So we had to grant **Secret Manager access** to:

* Cloud Build service account
* Cloud Build service agent
* Cloud Run runtime service account

This was **the hidden blocker**.

---

## GitHub Push Protection (What Bit Us)

GitHub **blocks secrets in commit history**, even if deleted later.

Fix:

* Rewrote history
* Recovered files from backup branch
* Never committed secrets again

Rule going forward:

> **Secrets never enter Git history — not even once**

---

## What We Achieved

✅ Fully working Cloud Run deployment
✅ Secure build-time secrets
✅ Runtime secrets isolated
✅ GitHub-safe repo
✅ Vercel-like behavior replicated
✅ App Factory deploy pipeline proven

---

## What We Deliberately Deferred

* Custom domain + SSL
* Multi-environment secret naming
* GitHub Actions CI/CD trigger
* Prod vs staging Cloud Run split
* Cost optimization



You earned this win.
