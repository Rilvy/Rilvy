# Rilvy

> **Not yet reviewed by a human · 暂未经过人工审阅**

I build tools for people who move between a conversation, a computer and a phone. The part I keep coming back to is what the interface should say when a reply never arrives.

## Selected projects

### [SleepPlan Link](https://github.com/Rilvy/sleepplan-link) · SwiftUI and JavaScript

A user agrees to a plan ending at 07:00, then asks to extend it to 08:00. While the change is pending, the screen keeps the original time. The interactive preview simulates delivery. A separate protocol test checks that a receipt with the wrong sequence number cannot acknowledge a pending command. All data is fictional. An agreement can be saved with notifications off.

[Follow the revision test](https://github.com/Rilvy/Rilvy/blob/main/EVIDENCE.md#sleepplan-link)

### [ChatGPT ↔ Codex Bridge](https://github.com/Rilvy/chatgpt-codex-bridge) · Task delivery

A connection can drop after an agent has accepted a task. I worked on how a client can check the original request before it tries again. A lookup can return unknown, unconfirmed or accepted. The offline model shows when a retry is blocked and when it returns an existing receipt. The original integration extended [codex-from-chatgpt](https://github.com/joseanu/codex-from-chatgpt). The published model is an independent rewrite.

[Inspect the retry case](https://github.com/Rilvy/Rilvy/blob/main/EVIDENCE.md#chatgpt-and-codex)

### [Private Workplace](https://github.com/Rilvy/private-workplace) · Task review and memory

A workbench for reviewing agent activity. It distinguishes a task that finished, a report that has gone stale and work still waiting for a decision. The review edition uses synthetic snapshots. Related experiments cover conversation boundaries and cross-device receipts.

[Inspect the review rules](https://github.com/Rilvy/Rilvy/blob/main/EVIDENCE.md#private-workplace)

## Published guide

[SideStore Refresh Guide](https://github.com/Rilvy/sidestore-refresh-guide) collects practical steps for telling pairing, certificate and network failures apart. It includes a guide for agents that requires explicit invocation.

## Creative work

I also design the environments of *The Night Remains*. I use architectural layout and the route a viewer takes through a scene to explore how a place tells its story.

I define the use cases, constraints and acceptance checks. I work with AI assistants on implementation, debugging, experiments and documentation. The [project notes](https://github.com/Rilvy/Rilvy/blob/main/EVIDENCE.md) describe what each demonstration and its tests can establish.
