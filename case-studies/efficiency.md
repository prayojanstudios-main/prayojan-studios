# Seven requests became two

[Case studies](README.md) / Service efficiency

An existing viewer reopened Prayojan with six interests and content already available on the device. The screen looked familiar. Why was the service doing so much work again?

I separated reopening from first use, kept the saved interests and cache condition consistent, and compared the number of requests during the same action on an emulator.

```text
Cached reopen  |  requests
Before         |  #######  7
After          |  ##       2
```

The improvement came from eliminating repeated work. I kept another acceptance criterion alongside the count: an incomplete reply should not replace a useful screen with an empty one.

**Five fewer requests, about 71% in this scenario.** That is not a claim of 71% lower infrastructure spend. A request may still perform several operations, and a cold start is a different workload.

The durable result was a set of repeatable checks for common actions. A future change can be evaluated against a budget instead of relying on a one-time graph.
