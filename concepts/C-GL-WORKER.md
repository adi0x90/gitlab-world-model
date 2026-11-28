---
id: C-GL-WORKER
name: Request Processing Worker
status: ACTIVE
version: 1.0.0
archetype: Resource/Execution
promise: A Worker executes GitLab work (request handling, parsing, background tasks)
  with bounded CPU/memory/time so that untrusted input cannot monopolize resources
  or degrade service availability.
attributes:
- name: workerId
  type: string
  description: Unique identifier for the worker instance
  sensitive: false
- name: workerType
  type: enum
  description: Worker category and responsibilities
  sensitive: false
- name: cpuLimit
  type: integer
  description: Maximum CPU budget (implementation-dependent units)
  sensitive: false
- name: memoryLimit
  type: integer
  description: Maximum memory budget (bytes/MB)
  sensitive: false
- name: requestTimeout
  type: integer
  description: Maximum time for a single request/job (milliseconds)
  sensitive: false
- name: maxConcurrency
  type: integer
  description: Maximum concurrent tasks for this worker
  sensitive: false
- name: currentLoad
  type: integer
  description: Current concurrent tasks/load indicator
  sensitive: false
entry_points:
- EP-GL-WORKER-ASSIGN
- EP-GL-WORKER-EXECUTE
- EP-GL-WORKER-TIMEOUT
---

## Atomicity
Atomic (single execution slot / worker instance)

## States
- name: available
  description: Ready to accept work
- name: busy
  description: Processing work within resource bounds
- name: throttled
  description: Temporarily limiting throughput due to high load
- name: exhausted
  description: Over resource budget (CPU/memory) and unable to progress
- name: crashed
  description: Worker terminated unexpectedly
- name: restarting
  description: Worker being restarted after crash/exhaustion

## Security Investigation Candidates
- No per-request CPU/time budget (ReDoS / algorithmic complexity DoS)
- Memory exhaustion via large intermediate representations (parser output)
- Concurrency amplification: many slow requests exhaust worker pool
- Crash loops cause repeated availability loss (restart storms)
- Missing load shedding or queue limits leading to cascading failure

## Notes
Worker is the resource boundary that turns "slow code paths" into "system-wide DoS" when budgets are not enforced. In CVE-2023-6159, a single request could pin a worker at 100% CPU due to catastrophic regex backtracking, and N concurrent requests could exhaust N workers, degrading availability for all users.
