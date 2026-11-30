# AI Governance and Implementation Roadmap

**Source:** the team's executive presentation, slides 8 and 11 (draft of November 29, 2026). Recorded here as a standalone artifact.

## Part 1: AI governance

### Use case

AI summarizes a store's rental and revenue history and drafts the investment memo for each purchase request. It can suggest starting assumptions, labeled "AI-suggested."
**Value:** requests prepared in minutes instead of hours.

### Where AI failed in our own work

In our Milestone 2 analysis (Lab 6, Gemini), the AI's margin estimate left out tariffs, fulfillment and advertising costs, and safety certification. Taken as given, it would have overstated contribution margin by about 25 points. The output looked plausible and was wrong.
**Lesson:** AI may draft but never recommend, and every assumption must be labeled and confirmed by a person.

### Oversight rules

| Rule | Detail |
| --- | --- |
| Numbers come from code | NPV, IRR and payback are calculated by tested code, never by generative AI |
| AI never approves | Every purchase decision is made by a person against the hurdle rate |
| Escalation | An AI forecast more than 30% off the 24-month average goes to the CFO |

## Part 2: Implementation roadmap

Pilot small, prove it, then scale.

| Phase | What happens | Done when |
| --- | --- | --- |
| **First 30 days: Foundation** | CFO sets a 10-12% hurdle rate and approval tiers. Two years of capital spending moves into the data model. IT turns on MFA. | At least 95% of capex rows load cleanly and the policy is published |
| **Days 60-90: Pilot** | Rental gear at Downtown SLC only. Back-test 3 to 5 past purchases. Train every store manager. | 100% of pilot requests carry an ROI analysis; decisions within 5 business days |
| **6-12 months: Scale** | Add Sandy, Park City, vehicles and fixtures. Decide build vs. buy (Milestone 4). Run the first post-purchase audit. | At least 90% of capex dollars go through the tool, and ROI beats the baseline |

### Adoption risk

Store managers may fear losing their say over purchases. Our response: they own the request and its assumptions, the back-test shows the tool's value, and items under $5,000 skip full review.
