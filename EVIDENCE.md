# Project notes

The three projects below are published as offline review builds. The SideStore guide is maintained separately. All example inputs are synthetic.

## SleepPlan Link

In the standalone SwiftUI preview, start with a fictional agreement from 23:00 to 07:00. Confirm it, deliver the receipt and request a nine-hour window. Before the new receipt the displayed end time remains 07:00. After simulated delivery it becomes 08:00. The preview has no real transport.

Run `sh Checks/verify.sh` in the SleepPlan Link review build. It exercises Swift state transitions and a JavaScript transport with separate synthetic times. The cross-language replay includes rejection of a stale cancellation. The separate SwiftUI preview simulates reminders. The native client has a local notification path. The tests do not establish successful notification delivery, device restrictions, signing or a particular Apple entitlement.

## ChatGPT and Codex

When a reply is lost, look up the original submission before considering another attempt. Reusing the same key for different work must fail. A recovered acceptance says the task reached the agent. A later observation is needed to say it finished.

The review build implements this rule in memory. Run `node demo.mjs`. The underlying project extends a third-party bridge. Production authentication, device access and the tool runtime stay outside the sample. The separately labeled recovery experiment uses an invented badge printer and synthetic states. Its counts have no statistical interpretation for live deployments.

## Private Workplace

A finished task has two passing checks. Now advance the clock until the task report expires. The interface should withhold a current verdict while retaining the last observation. A report that cannot be stored reliably needs separate treatment.

The offline board adapts an existing frontend module. Run `node demo.mjs` or open `task-board.html` from the review build. No actions in this view send an approval. A separate context example uses role letters instead of conversations. A Swift example exercises lost receipts and duplicate imports in temporary directories. Neither tests a production memory service or a live watch.

## Public reference

[SideStore Refresh Guide](https://github.com/Rilvy/sidestore-refresh-guide) includes instructions, safety checks and an error map. Its automated tests check the documents. No device, account or certificate operation is performed by those tests.

## Attribution

Rilvy directed these projects and selected the behaviors to verify. AI assistance included extracting components, adapting tests, writing new models and preparing documentation. Prior human and AI authorship cannot reliably be divided by line count. Credit for third-party tools, upstream code and interfaces remains with their authors.
