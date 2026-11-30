# Milestone 10: Cybersecurity, Privacy and Governance Risk Register

**Owner:** Carson Malo · **Source:** the team's executive presentation, slide 9 (draft of November 29, 2026). Recorded here as a standalone artifact.

## Scope

The top three risks introduced by putting WOC's real capital, revenue and margin data into the evaluation tool, with controls sized for a mid-sized company with limited IT staff.

## Register

| # | Risk (business terms) | Likelihood | Impact | Control sized for WOC |
| --- | --- | --- | --- | --- |
| 1 | **Unauthorized access:** a former seasonal employee can still see revenue and margin data | High | High | MFA plus role-based access; remove access on the employee's last day; CFO reviews the access list quarterly |
| 2 | **Vendor risk:** a SaaS provider is breached or goes down at month-end | Low | High | Check the vendor's SOC 2 report; keep a monthly data export that WOC owns |
| 3 | **Manipulated inputs:** a requester inflates assumptions so a weak project clears the hurdle rate | Medium | Medium | Log every input with the requester's name; flag out-of-range assumptions; audit purchases after the fact |

**Status:** likelihood and impact ratings are the team's working ratings in the presentation draft and are being confirmed for the final version.

## Why these three

- Risk 1 comes straight from the WOC case: informal offboarding has left dozens of former seasonal employees with active system access.
- Risk 2 matters only if WOC moves to a SaaS platform (see Milestone 9), so the monthly export keeps WOC's data portable.
- Risk 3 is specific to this tool: once purchases are approved on a hurdle rate, people have a reason to game the inputs.
