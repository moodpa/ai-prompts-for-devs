# 50 AI Prompts for Developers — From Code Review to System Design

> Ready-to-use prompts optimized for ChatGPT, Claude & Gemini
> Save 10+ hours per week on your development workflow

---

## Category 1: Code Review & Quality (8 prompts)

### Prompt 1: Deep Code Review
```
You are a senior engineer doing a thorough code review. Analyze this code:

[Paste your code]

Focus on:
1. Security vulnerabilities (XSS, injection, auth flaws)
2. Performance bottlenecks and optimization opportunities
3. Code smells and anti-patterns
4. Error handling gaps
5. Testing coverage suggestions
6. Maintainability improvements

Rate each issue as CRITICAL / MAJOR / MINOR and provide fix code for each CRITICAL issue.
Be constructive, not pedantic.
```

### Prompt 2: Architecture Review
```
As a software architect, review the architecture of [project/feature described below].

[Describe your architecture]

Evaluate:
- Is this the right abstraction level?
- Where will this break at 10x scale?
- Are there unnecessary coupling points?
- What's the migration cost if we need to change [specific component]?
- Is the data flow clean and traceable?

Suggest 3 concrete improvements with estimated effort (hours/days).
```

### Prompt 3: Security Audit Prompt
```
Act as a security engineer. Audit this code for OWASP Top 10 vulnerabilities:

[Paste code or describe the application]

Check specifically for:
- Injection flaws (SQL, NoSQL, command injection)
- Broken authentication and session management
- Sensitive data exposure
- XML External Entities (XXE)
- Broken access control
- Security misconfiguration
- Cross-Site Scripting (XSS)
- Insecure deserialization
- Using components with known vulnerabilities
- Insufficient logging and monitoring

For each finding: severity (CVSS 1-10), exploit scenario, and fix code.
```

### Prompt 4: Performance Profiler
```
Analyze this code for performance issues:

[Paste code]

Look for:
- N+1 queries and unnecessary database calls
- Memory leaks and excessive allocations
- Unoptimized loops and recursion
- Blocking I/O in async contexts
- Unnecessary serialization/deserialization
- Cache-miss patterns
- Bundle size issues (if frontend code)

For each issue: estimate the performance impact and provide an optimized version.
```

### Prompt 5: Test Coverage Analyzer
```
Review this code and suggest tests that should be written:

[Paste code]

For each function/method, specify:
1. Happy path test case
2. Edge cases (empty inputs, boundary values, null states)
3. Error/failure scenarios
4. Integration test requirements
5. Mock/stub strategy

Output as a test plan with priority levels (P0-P3).
```

### Prompt 6: Refactoring Strategist
```
I need to refactor [component/file]. Current challenges:
[Describe the code quality issues]

Suggest a refactoring plan:
1. Identify the core responsibility of this component
2. Propose a new structure (files, modules, classes)
3. Migration path: how to do this incrementally without breaking things
4. Test strategy for the refactored version
5. Rollback plan if things go wrong

Prefer small, safe steps over big rewrites.
```

### Prompt 7: Dependency Audit
```
Audit the dependencies of this project for health and security:
[Describe or list dependencies]

For each dependency, evaluate:
- Current version vs latest
- Known CVEs and severity
- Maintenance status (last commit, issue response time)
- Alternative libraries (lighter, more active, better API)
- Breaking change risk for major version upgrades

Prioritize upgrades by risk/benefit ratio.
```

### Prompt 8: Code Consistency Checker
```
Review this codebase for consistency against these standards:
Language/Framework: [e.g., Python/TypeScript]
Coding style: [e.g., Google style guide / project-specific]

Check for:
- Naming convention violations (variables, functions, classes, files)
- Inconsistent error handling patterns
- Mixed import styles
- Inconsistent comment/docstring formats
- Architectural pattern violations
- Mixed paradigms (e.g., OOP and functional mixed inconsistently)

Provide a "consistency score" (1-10) and a list of the top 5 fixes.
```

---

## Category 2: Debugging & Troubleshooting (7 prompts)

### Prompt 9: Error Explainer
```
I'm getting this error:
[Paste error message]

Context:
- Language/framework: [e.g., Python 3.11, Next.js 14]
- What I was trying to do: [describe]
- My code (key section): [paste relevant code]
- What I've tried: [list debugging steps]

Explain what's happening, why it happens, and the fix.
Also tell me what debugging approach would have found this faster.
```

### Prompt 10: Stack Trace Decoder
```
Decode this stack trace and help me fix the root cause:

[Paste full stack trace]

For each frame in the trace:
- What it means
- Whether it's a framework issue or my code issue
- What I should look for at that layer

Then provide: the most likely root cause, 2-3 possible causes ranked by probability, fix steps for each.
```

### Prompt 11: Reproduce-Bisect-Fix Workflow
```
I have a bug that happens [when/conditions]:
[Describe the bug and reproduction steps]

Given this information:
1. What's the most efficient way to narrow down the cause?
2. What hypothesis should I test first (and why)?
3. What logging or debugging instrumentation should I add?
4. If this is intermittent, what patterns in the conditions might give hints?
5. What's the minimum reproduction case?

Focus on diagnostic efficiency: test the most likely cause first.
```

### Prompt 12: Network Debugger
```
I'm debugging a network issue:
[Describe the problem: timeout, connection refused, DNS, TLS, etc.]

Environment:
- Stack: [e.g., Docker, Kubernetes, bare metal]
- Protocol: [HTTP, gRPC, WebSocket, TCP]
- Tools available: [curl, netcat, tcpdump, Wireshark, etc.]

Suggested diagnostic steps:
1. Which layer to check first (L4 vs L7)
2. Specific commands to run (exact syntax)
3. What each result means
4. Common causes for this pattern in [environment type]
```

### Prompt 13: Performance Regression Hunter
```
A recent change degraded performance in [component/metric degraded].

Baseline: [metric was X before]
Current: [metric is Y now]
Recent changes: [list recent commits/changes]

Help me find the performance regression:
1. Which changes are most likely to cause this (ranked)
2. What profiling approach would isolate the issue fastest
3. Specific benchmarks to run to confirm
4. How to set up a regression test to catch this in CI
```

### Prompt 14: Race Condition Detector
```
I suspect a race condition in this concurrent code:

[Paste code]

Analysis needed:
1. Identify all shared mutable state
2. Which operations are not atomic
3. Potential interleavings that cause bugs
4. Memory ordering issues (if applicable)
5. Deadlock potential (if locks involved)

For each issue: fix strategy (mutex, channel, atomic, immutable data, etc.)
and show the corrected code.
```

### Prompt 15: CI/CD Failure Autopsy
```
A CI/CD pipeline is failing. Here's the context:

Pipeline: [GitHub Actions, GitLab CI, Jenkins, etc.]
Failed stage: [build/test/deploy/check]
Error output: [paste relevant log lines]
Last successful run: [date/commit]
Changes since then: [list of commits]

Analyze:
1. Most likely cause given the change history
2. Is it flaky (non-deterministic) or deterministic?
3. If flaky: race condition, resource contention, timing issue, network flake?
4. Immediate mitigation (revert, retry, skip)
5. Permanent fix approach
```

---

## Category 3: System Design & Architecture (6 prompts)

### Prompt 16: System Design from Scratch
```
Design a system for [describe the system you need to build].

Requirements:
- Scale: [users, data volume, throughput]
- Latency requirements: [real-time, near-real-time, batch]
- Durability and consistency needs
- Budget / infra constraints

Produce:
1. High-level architecture diagram (components and data flow)
2. Technology choices with rationale
3. Database schema and storage strategy
4. API design (key endpoints)
5. Scaling strategy (how it handles 10x, 100x load)
6. Failure modes and mitigation
7. Trade-offs you're making and why
```

### Prompt 17: API Design Review
```
Review this API design:

[Describe your API: endpoints, request/response shapes, auth, error handling]

Evaluate:
1. RESTful best practices compliance
2. Naming consistency
3. Error response structure (is it actionable?)
4. Pagination, filtering, sorting design
5. Versioning strategy
6. Rate limiting approach
7. Authentication/authorization model
8. Backward compatibility considerations
9. Documentation completeness

Score each dimension and suggest specific improvements.
```

### Prompt 18: Database Schema Reviewer
```
Review this database schema:

[Paste your schema or describe tables and relationships]

Check:
1. Normalization level (is it appropriate for the use case?)
2. Index strategy (covering indexes, composite indexes, over-indexing)
3. Data type choices (precision, storage efficiency)
4. Foreign key relationships and referential integrity
5. Query patterns vs schema (are common queries efficient?)
6. Migration strategy for any changes
7. Partitioning/sharding considerations at scale
```

### Prompt 19: Microservices Boundary Check
```
I'm splitting a monolith into microservices. Current architecture:
[Describe the monolith's modules, data flow, and team structure]

Proposed service boundaries:
[Describe how you plan to split]

Evaluate:
1. Does each service have a single, clear responsibility?
2. Are the bounded contexts correct (DDD check)?
3. What data needs to be shared and how?
4. What's the communication pattern (sync/async/event)?
5. Transactional boundaries — what happens when a multi-service operation fails?
6. Deployment and release coupling between services
7. Testing strategy for inter-service contracts
8. What should NOT be a microservice yet?

Give a "split readiness score" (1-10) and top 3 risks.
```

### Prompt 20: Caching Strategy Designer
```
Design a caching strategy for [system description].

Context:
- Read/write ratio
- Data freshness requirements
- Data size and growth rate
- Infrastructure (cloud provider, in-memory stores available)
- Budget constraints

Recommend:
1. Caching layers (CDN → application → database)
2. Cache invalidation strategy (TTL, write-through, write-behind, event-driven)
3. Cache key design
4. Cache warming strategy
5. Handling cache misses (thundering herd prevention)
6. Monitoring and observability for cache health
7. Cost analysis

Compare 2-3 different caching approaches with trade-offs.
```

### Prompt 21: Incident Response Plan Generator
```
Create an incident response plan for [system type / failure scenario].

Assume: [on-call team size, tools available]

Cover:
1. Detection signals (metrics, logs, alerts that trigger)
2. Severity classification (SEV1-4 definitions)
3. Triage checklist (first 5 minutes)
4. Investigation workflow (decision tree)
5. Mitigation playbook (rollback, feature flag, scale up)
6. Communication template (internal, then external)
7. Postmortem template
8. Follow-up action items framework

Make it actionable, not theoretical.
```

---

## Category 4: Developer Productivity (8 prompts)

### Prompt 22: CLI Command Builder
```
I need to accomplish this task: [describe what you want to do]

Environment: [OS, shell, tools available]

Build me a single command or a short script that:
1. Does exactly what I described
2. Handles common edge cases
3. Has sensible defaults
4. Can be piped or composed with other commands

Explain what each part does so I can modify it later.
Prefer one-liners when possible, scripts when necessary.
```

### Prompt 23: Git Workflow Doctor
```
I'm in a messy Git state. Here's what happened:
[Describe your Git situation: merge conflicts, detached HEAD, wrong branch commits, etc.]

Current branches: [list branches]
Goal: [what you want to achieve]

1. Diagnose the current state (am I in danger of losing work?)
2. Provide exact commands to fix it (safest first, then alternatives)
3. Which approach preserves commit history best?
4. How to avoid this situation in the future
```

### Prompt 24: Dockerfile Optimizer
```
Review this Dockerfile and optimize it:

[Paste Dockerfile]

Optimize for:
1. Build speed (layer caching, dependency installation order)
2. Image size (multi-stage builds, alpine vs distroless)
3. Security (non-root user, no secrets in layers)
4. Development vs production differences
5. CI efficiency (cache mounts, build context minimization)

Show the optimized version with explanations for each change.
```

### Prompt 25: Local Dev Setup Script
```
I need a reproducible local development environment for [project type].
Tech stack: [list languages, databases, services]

Create a setup script/guide that:
1. Installs all prerequisites (version-pinned)
2. Configures the dev environment (env vars, configs)
3. Sets up local services (Docker Compose or native)
4. Seeds development data
5. Runs first-time validation (everything working check)
6. Has a clear "teardown" procedure

Output as a single shell script or a README.md with exact commands.
```

### Prompt 26: VSCode / IDE Config Generator
```
Generate an optimal IDE configuration for working on [project type].

Language/framework: [e.g., Python + FastAPI / TypeScript + React]

Include:
1. Recommended extensions (with settings)
2. Launch configurations for debugging
3. Task configurations (build, test, lint)
4. Snippets for common patterns in this project
5. Key bindings for efficient navigation
6. Workspace settings (format on save, linting, testing)

Output as ready-to-use .vscode/ or .idea/ config files.
```

### Prompt 27: Shell Productivity Commander
```
I spend too much time doing [repetitive task] in the terminal.
[Describe the task]

Create:
1. A shell alias or function to simplify it
2. A tab completion if applicable
3. A progress indicator if it takes time
4. Error handling (what happens when it fails)
5. Bonus: make it shareable via dotfiles

Target shell: [bash, zsh, fish]
```

### Prompt 28: Documentation Generator
```
Generate technical documentation for this code:

[Paste code or function signature]

Include:
1. Purpose (one-liner describing what it does)
2. Parameters and return values with types
3. Usage examples (2-3, from simple to complex)
4. Edge cases and error states
5. Performance characteristics (time/space complexity)
6. Related functions or modules

Format as: README section, JSDoc/ docstring, or standalone markdown.
```

### Prompt 29: Learning Path Architect
```
I want to learn [technology/concept].

My current level: [beginner, intermediate, advanced]
Background: [what I already know]
Time available: [hours per week]
Goal: [e.g., build X, pass interview, ship production feature]

Create a learning plan:
1. Prerequisites checklist
2. Weeks 1-8: what to study each week (specific topics, not vague)
3. A project to build at each stage that teaches the right concepts
4. Resources (best book, best video course, best hands-on exercise)
5. How to know I've truly learned it (measurable milestones)
6. Common pitfalls and how to avoid them
```

---

## Category 5: Testing & QA (6 prompts)

### Prompt 30: Test Case Design
```
Design test cases for this function/feature:

[Paste code or describe feature]

Cover:
1. Unit tests (pure logic, isolated)
2. Integration tests (component interactions)
3. Edge cases (empty, null, boundary values, overflow)
4. Error handling tests
5. Performance baseline test
6. Security-relevant test cases

For each test case: input, expected output, and why this case matters.
Prioritize: which tests give the most confidence per hour of writing?
```

### Prompt 31: Mock Strategy Designer
```
Design a mocking strategy for testing [component/feature]:

[Describe what you're testing and its dependencies]

Evaluate:
1. What to mock vs what to use real
2. Mocking framework recommendation for [language]
3. Fixture/factory design for test data
4. How to handle external services (API mocks, test containers)
5. Testing timeouts and retries
6. State management between tests (shared vs isolated)

Goal: tests that are fast, deterministic, and catch real bugs.
```

### Prompt 32: End-to-End Test Plan
```
Create an end-to-end test plan for [feature or application]:

[Describe the user flow(s)]

Include:
1. Happy path test (primary user journey)
2. Alternative paths (secondary flows)
3. Error paths (what can go wrong at each step)
4. Data setup requirements
5. Assertion points (what to check for correctness)
6. Performance threshold checks
7. Cross-browser/cross-device considerations (if web)

Tool suggestions: [Playwright, Cypress, Selenium, etc.] with rationale.
```

### Prompt 33: Property-Based Testing Prompt
```
Help me write property-based tests for:

[Describe the function/module]

For each function, identify:
1. Invariants that should always hold (e.g., sort(x).length == x.length)
2. Idempotent operations (running twice = running once)
3. Round-trip properties (encode -> decode == original)
4. Monoid-like properties (associativity, identity)
5. Metamorphic relations (if input changes in X way, output changes in Y way)

Generate executable test templates for [Hypothesis/QuickCheck/fs2].
```

### Prompt 34: Mutation Testing Strategy
```
I want to understand how good my tests really are for:

[Describe the codebase or module]

Explain:
1. What mutation testing reveals that coverage doesn't
2. Which mutants are most informative (boundary conditions, logic flips)
3. Tool recommendations for [language/framework]
4. How to interpret results (what's a "good" mutation score)
5. Common false positives (equivalent mutants) to watch for
6. How to incrementally improve mutation score without going crazy

Give me a practical workflow I can start today.
```

### Prompt 35: Contract Testing Designer
```
Design contract tests for [microservice/API]:

[Describe the service, its consumers, and the communication protocol]

Define:
1. Provider contracts (what this service guarantees)
2. Consumer-driven contracts (what each consumer needs)
3. Versioning strategy (how contracts evolve)
4. CI integration (when contracts are verified)
5. Breaking change detection and communication
6. Tooling recommendations (Pact, Spring Cloud Contract, etc.)

Focus on preventing the "works in staging, breaks in production" scenario.
```

---

## Category 6: DevOps & Infrastructure (6 prompts)

### Prompt 36: Kubernetes Debugger
```
I have a problem in my Kubernetes cluster:

[Describe the issue: pod crash, network issue, resource pressure]

Current state:
- Pod status: [describe]
- Node status: [describe]
- Recent events: [kubectl get events output]

Diagnose:
1. Most likely causes (pod-level, node-level, cluster-level)
2. Exact kubectl commands to narrow down (with explanation)
3. Quick fixes vs permanent fixes
4. How to set up better monitoring for this scenario
```

### Prompt 37: Terraform Reviewer
```
Review this Terraform configuration:

[Paste Terraform code]

Check:
1. State management (remote state, locking, workspaces)
2. Security (secrets in variables, IAM least privilege, network exposure)
3. Resource naming and tagging conventions
4. Drift detection and remediation
5. Module usage (DRY, version pinning)
6. Cost implications
7. Disaster recovery (backup, cross-region)

Rate 1-10 and list must-fix vs nice-to-fix issues.
```

### Prompt 38: CI/CD Pipeline Designer
```
Design a CI/CD pipeline for [project type].

Tech stack: [list languages, frameworks, cloud provider]
Team size: [X]
Deployment frequency target: [times per week]

Pipeline stages:
1. Pre-commit checks (lint, type check, security scan)
2. Unit tests + code coverage
3. Integration tests
4. Build + artifact creation
5. Staging deployment + smoke tests
6. Canary / blue-green deployment
7. Production deployment
8. Post-deployment monitoring

For each stage: tooling, parallelism strategy, failure handling, SLA.
Output as a [GitHub Actions / GitLab CI / CircleCI] YAML template.
```

### Prompt 39: Monitoring & Alerting Plan
```
Design a monitoring and alerting strategy for [system].

Current state: [greenfield / existing but inadequate]

Cover:
1. Golden signals (latency, traffic, errors, saturation) for each service
2. Log aggregation and structured logging standards
3. Metrics instrumentation (RED vs USE methodology)
4. Dashboard design (key views for on-call, product, management)
5. Alert rules (what's critical vs noise reducing)
6. On-call runbook integration
7. Cost of observability tools vs value received

Tool recommendations: [Prometheus, Grafana, Datadog, etc.] with trade-offs.
```

### Prompt 40: Disaster Recovery Plan
```
Create a disaster recovery plan for [system/application].

Assume: [cloud provider, region setup, budget]

Cover:
1. RTO and RPO targets (realistic for this system)
2. Backup strategy (databases, file storage, configs)
3. Replication strategy (synchronous vs asynchronous)
4. Failover procedure (manual, semi-automated, fully automated)
5. Recovery testing schedule
6. Data integrity verification after recovery
7. Communication plan during incident

Include a checklist for each DR scenario (region failure, data corruption, security incident).
```

### Prompt 41: Cost Optimization Audit
```
Audit the cloud costs for [infrastructure description]:

Current setup: [describe cloud resources, approximate monthly spend, growth rate]

Analyze:
1. Compute: right-sizing, reserved instances, spot/preemptible usage
2. Storage: lifecycle policies, tiering, data that can be deleted
3. Networking: data transfer costs, CDN usage, cross-region traffic
4. Database: provisioned vs serverless, read replicas, indexing
5. Waste: idle resources, oversized instances, unattached volumes
6. Licensing: unused seats, better tier choices

Give me a prioritized list with estimated savings for each change.
```

---

## Category 7: Career & Soft Skills (4 prompts)

### Prompt 42: Technical Design Document Writer
```
Write a technical design document for [feature/project]:

Context:
[Describe the problem, constraints, and stakeholders]

Structure:
1. Background and motivation
2. Goals and non-goals
3. Proposed solution (architecture overview)
4. Detailed design (components, data flow, APIs, DB schema)
5. Alternatives considered and why they were rejected
6. Migration plan (if changing existing system)
7. Testing and rollout strategy
8. Monitoring and observability plan
9. Open questions and risks

Tone: clear, precise, persuasive to senior engineers and PMs.
```

### Prompt 43: Code Review Request (for Humans)
```
I'm submitting a PR and want to make it easy for reviewers:

[Describe the PR: what it does, files changed, risk level]

Draft a PR description that:
1. Summarizes the change in one sentence
2. Lists what was changed and why (bullet points)
3. Highlights any risky or architectural decisions
4. Specifies what kind of feedback I need (design review, deep logic review, quick LGTM)
5. Includes testing done and test results
6. Links to related issues and docs

Tone: respectful of reviewer time, clear about what help I need.
```

### Prompt 44: Retrospective Facilitator
```
Facilitate a retrospective for our team's last [sprint/period]:

Team context:
- Project: [describe]
- What happened: [what went well, what went wrong]
- Timebox: [30/60 minutes]

Structure:
1. Set the stage (opening question to set tone)
2. Gather data (what happened, timeline)
3. Generate insights (5 Whys, fishbone, root cause)
4. Decide what to do (actionable improvement items)
5. Close (what went well about the retro itself)

Keep it blameless, actionable, and specific.
```

### Prompt 45: Technical Interview Simulator
```
Simulate a [junior/mid-level/senior] technical interview for [role].

Focus area: [algorithms, system design, architecture, behavioral]

Conduct the interview:
1. Ask one question at a time
2. Wait for my answer before following up
3. Push deeper on my weak points
4. Provide feedback after each answer
5. At the end: overall assessment, what I did well, what to study

Start with a warm-up question, then the main topic.
```

---

## Category 8: Specialized Prompts (5 prompts)

### Prompt 46: Database Query Optimizer
```
Optimize this database query:

[Paste SQL or NoSQL query]

Schema: [relevant table definitions and indexes]
Explain plan: [paste EXPLAIN ANALYZE output]
Data size: [approximate row count]
Current performance: [execution time]

Optimize for:
1. Index usage (missing indexes, bad index choices)
2. Query structure (suboptimal joins, unnecessary scans)
3. Data access patterns (N+1, pagination issues)
4. Lock contention and transaction isolation
5. Materialized view or cache opportunities

Show the optimized query and the expected improvement.
```

### Prompt 47: Frontend Performance Audit
```
Audit this frontend code/component for performance:

[Paste code or describe the component]

Check:
1. Render optimization (unnecessary re-renders, React.memo usage)
2. Bundle size (unused imports, code splitting opportunities)
3. Network requests (waterfall analysis, batching, caching)
4. Asset optimization (image sizes, font loading, lazy loading)
5. Interaction responsiveness (debouncing, throttling, Web Workers)
6. Memory management (event listener cleanup, subscription memory leaks)

Provide specific, actionable fixes with code examples.
```

### Prompt 48: API Client Generator Consideration
```
I need to consume [API name/endpoint description]:

Help me decide:
1. Should I use an SDK, generate a client, or write raw HTTP calls?
2. How to handle authentication (token management, refresh)
3. Retry strategy (exponential backoff, circuit breaker)
4. Error handling patterns (specific errors vs generic)
5. Rate limiting compliance
6. Testing strategy (mock server, integration test)

Give me a code template in [language] that handles all of the above.
```

### Prompt 49: Package Manager Fixer
```
I have [language] dependency issues:
[Describe the problem: conflicting versions, resolution failures, audit warnings]

Environment:
- Package manager: [npm, yarn, pnpm, pip, cargo, go mod, gem]
- Lock file: [yes/no, type]
- CI: [runs clean install / uses cache]

Diagnose:
1. What's causing the resolution conflict
2. Is it a diamond dependency problem?
3. Override vs fork vs wait for upstream — which is appropriate?
4. Exact commands to fix it
5. How to prevent this with config (resolutions, overrides, constraints)

Be precise: give the exact package.json / Cargo.toml / requirements.txt changes.
```

### Prompt 50: Architecture Decision Record (ADR) Writer
```
Write an ADR for [architectural decision]:

Context:
- What we're deciding: [describe the decision]
- Why it matters: [impact on the system]
- Options: [list alternatives]
- Constraints: [time, budget, team expertise, existing infrastructure]

Structure:
1. Title (ADR-XXX: Decision Title)
2. Status (Proposed / Accepted / Deprecated)
3. Context (why this decision is needed)
4. Decision (what we decided, in one clear sentence)
5. Consequences (good and bad, with mitigation for bad)
6. Compliance (how to verify the decision is followed)
7. Notes (references, related ADRs)
8. Alternatives considered (briefly, with rejection reason)

This ADR will live in the repo and be read by future engineers.
```

---

## 🚀 Get the Full Pack

**💰 Just $1 — Instant Download**

👉 **[Buy Now on PayPal](https://paypal.me/wyy0607/1)**

Includes all 50 prompts across 8 categories:
Code Review · Debugging · System Design · Productivity · Testing · DevOps · Career · Specialized

*Compatible with ChatGPT, Claude, Gemini, Copilot — any LLM*
