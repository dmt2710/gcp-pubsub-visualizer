# GCP Pub/Sub — Interactive Visualizer & Applied Guide

**▶ Live site: https://dmt2710.github.io/gcp-pubsub-visualizer/**

A single self-contained HTML page (no build step, no dependencies, no network calls) that
teaches Google Cloud Pub/Sub from "what is a topic" all the way to "I can run this in production".

## What's in it

| Section | What it does |
| --- | --- |
| **The Lab** | Live simulator — publish messages, watch fan-out, trigger failures, follow retries into the dead-letter topic. Pause mid-flight to inspect any message. |
| **Message lifecycle** | The six stages of a message, with a timed step-by-step demo. |
| **Core concepts** | The 16 terms you meet in every deployment, including the ones that cause unexplainable bugs (service agent, filters, endpoints). |
| **Choose the right tool** | Pub/Sub vs Cloud Tasks / Eventarc / Workflows / Managed Kafka, plus honest limitations. |
| **Delivery modes** | Pull, push, BigQuery, Cloud Storage and import topics — side by side. |
| **Filter playground** | A real parser for the Pub/Sub filter grammar. Type an expression, watch which sample messages survive. |
| **Build it** | Working, production-shaped code: gcloud, Terraform, Python, Go, Node.js, Java, plus the local emulator. |
| **Subscription designer** | Six questions about your consumer → the exact `gcloud` command and the warnings for your combination. |
| **Cost & sizing** | Interactive estimator built around the 1000-byte billing floor and the N-subscription delivery multiplier. |
| **Operate** | Metrics, alert policies, backlog-driven autoscaling and an SLO you can defend. |
| **Runbook** | 12 searchable symptom → cause → fix cards. |
| **Anti-patterns** | 12 bad/good code pairs that regularly pass code review. |
| **From Kafka** | Concept translation table and a migration path you can roll back. |
| **Reference** | Limits, client-library defaults, click-to-copy gcloud cheat sheet, push envelope, replay cookbook, IAM. |

## Running locally

```bash
git clone https://github.com/dmt2710/gcp-pubsub-visualizer.git
cd gcp-pubsub-visualizer
open index.html          # that's it — no server needed
```

## Notes

Educational material, not affiliated with Google. Pricing and quota figures are list-price
illustrations labelled as such in the page; verify current numbers against the
[Pub/Sub pricing](https://cloud.google.com/pubsub/pricing) and
[quotas](https://cloud.google.com/pubsub/quotas) docs before designing around them.
