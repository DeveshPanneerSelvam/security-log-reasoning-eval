# security-log-reasoning-eval

Checking whether AI models reason correctly, step by step, when they analyze security logs.

## Why this project
A model can reach the right verdict for the wrong reasons, or make one bad step that ruins the whole analysis. In security work the reasoning matters as much as the final answer. This project grades each step of a model's log analysis, not only its conclusion.

## Data
All logs are **synthetic (fake)**. I write them myself, with made-up users, hosts and IP addresses from documentation ranges. No real company or personal data is used.

Planned scenarios:
- Brute-force login attempts followed by one successful login
- Impossible travel (same user signing in from two far-apart places minutes apart)
- Privilege escalation in IAM / audit logs
- Normal activity that looks suspicious (to test false positives)

## How each case is graded
| Check | Question |
|---|---|
| Evidence | Does each step point to real lines in the log? |
| Step correctness | Is each inference valid? |
| First error | Which step goes wrong first, if any? |
| Hallucination | Does the model invent events that are not in the log? |
| Verdict | Is the final conclusion (malicious / benign) correct? |

## Planned structure
```
logs/            # synthetic log files, one per scenario
ground_truth/    # the correct step-by-step analysis for each scenario
model_outputs/   # model reasoning traces
grades.csv       # step-level grades
report.md        # common reasoning mistakes
```

## Timeline (~1 week)
- Days 1-2: build the synthetic logs and ground-truth answers
- Days 3-4: collect model reasoning
- Days 5-6: grade each step and find the first error
- Day 7: write the report

## Skills shown
Log analysis, step-level reasoning evaluation, synthetic data creation, security operations knowledge

## Status
In progress
