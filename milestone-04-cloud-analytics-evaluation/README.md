# Milestone 4: Cloud Analytics Evaluation

**Course lab:** Lab 5, Google Cloud Compute Engine · **Completed:** October 4, 2026 (lab), November 2026 (platform evaluation)

| File | Contents |
| --- | --- |
| `Google_Cloud_Lab_Luc_Senn_Hove.docx` | Lab write-up: two VMs (console and `gcloud`), cost and scalability reflection (Word document) |
| `Google_Cloud_VM_Dashboard.png` | Screenshot of the two running VMs |
| [`platform-evaluation.md`](platform-evaluation.md) | Weighted evaluation of analytics platforms for WOC |

## What it is

**The lab:** two Google Cloud virtual machines, one built in the Cloud Console and one with the command line, plus a business reflection. Two e2-medium VMs cost about $49 a month. A single-zone manual setup is fragile, and scaling calls for managed instance groups, load balancing or serverless.

**The platform evaluation:** a weighted comparison of an in-house build on Power BI against two SaaS planning tools, Cube and Jirav, on cost, fit, usability, scalability and risk. **In-house + Power BI scores 3.85, Cube 3.30 and Jirav 3.15.**

## How it feeds the WOC recommendation

The lab showed that cloud turns a large up-front purchase into a monthly operating cost, and that scripted, repeatable setups matter for a small IT team. Those points drive the platform choice: start the pilot in-house at about one tenth the cost of SaaS, and revisit Cube at month 6 to 12 if WOC outgrows it.
