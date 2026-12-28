# Could this test ever fail?

[Case studies](README.md) / AI-assisted engineering

During a player review I found two smoke tests that caught exceptions and still passed. A screen could fail to open and CI could remain green. Asking an agent for more tests would not solve that problem.

I replaced the checks with ones that open the screen in a realistic host, verify usable controls, recreate the screen and check the controls again. Unexpected failures now reach the test runner. I also expanded validation beyond the default debug build.

## How I work with coding agents

```mermaid
flowchart LR
    A["Describe expected behaviour"] --> B["Draft a small change"]
    B --> C["Review the diff"]
    C --> D["Exercise the failure case"]
    D --> E["Verify the build"]
    E --> F["Decide whether to ship"]
```

I write down what must remain true and what the agent should leave alone. I use agents for investigation, repetitive implementation and test drafts. I keep credentials and personal data out of examples. When a mistake recurs, I improve the guidance rather than making every prompt longer.

**The review question:** If the implementation were wrong in exactly the way I fear, what would fail? For playback transitions, a JVM test is useful but not enough. Real devices, operating-system behaviour and purchases require their own checks.
