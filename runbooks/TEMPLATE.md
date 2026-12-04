# Runbook: <short title>

| | |
|---|---|
| **Date** | |
| **Environment** | Lab (AWS us-east-2) |
| **Impact** | |
| **Time to resolve** | |

## Symptom
What was observed, and how it was detected (user report, alarm, test).

## Investigation
Steps in the order taken, with the command or console check and what each one showed.

1. Public IP present?
2. Internet gateway attached?
3. Route table has a route to the internet gateway?
4. Network ACL allows the traffic?
5. Security group allows the port?
6. Service running on the instance?

## Root cause
One or two sentences.

## Fix
Exact steps or commands, and how the change was made.

## Verification
How I confirmed the problem was fixed.

## Prevention
What would detect this sooner or stop it from happening (monitoring, guardrails, change process).

## Notes / what I'd do differently
