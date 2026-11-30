# Milestone 5: Cloud Infrastructure Lab (Google Cloud Compute Engine)

**Completed:** October 4, 2026 · **Author:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `Google_Cloud_Lab_Luc_Senn_Hove.docx` | Lab write-up, business reflection and learning outcome (Word document) |
| `Google_Cloud_VM_Dashboard.png` | Screenshot of the two running VMs |

## What it is

Two Google Cloud virtual machines, one created in the Cloud Console and one with the `gcloud` command line, plus a business reflection on running a small company's infrastructure in the cloud: about $49 a month for two e2-medium VMs, the single-zone fragility of a manual setup, and how to scale with managed instance groups, load balancing or serverless.

## How it feeds the WOC recommendation

This lab framed the build-vs-buy question in our platform evaluation (Milestone 9). Cloud turns a large up-front purchase into a monthly operating cost, which is why an in-house build at roughly $1,000-$2,000 a year beats SaaS tools for WOC's pilot. It also showed why scripted, repeatable setups matter when a small IT team has to maintain the system.
