---
title: "A browser readiness check that leaves a paused browser paused"
author: "Zuch Huang"
date: "2026-12-15"
tags:
  - devops
  - reliability
  - browser-automation
summary: "Pair browser lifecycle state with a bounded CDP request to tell an expected pause from a running browser that rejects your credential."
---

# A browser readiness check that leaves a paused browser paused

A scheduled worker calls its remote Chrome and gets HTTP 403 during the WebSocket upgrade. Is the browser paused, or has the worker lost access? In the Chrome service I tested, both cases returned 403. They called for different operator actions. Resuming the browser in response to every 403 would have turned a health check into a compute scheduler.

## Decide whether the browser should be serving work

Keep two signals. The lifecycle API tells your scheduler whether the resource is paused, changing state, or running. A bounded CDP request tells a worker whether its current connection can actually reach Chrome. Route a job only when the desired lifecycle state and the connection check agree.

1. **Paused.** Record that the browser is intentionally unavailable. Let the job scheduler, with separate authorization and quota, decide when to resume it.
2. **Starting or resuming.** Wait for the existing operation to finish. An accepted resume request can take time to produce a usable runtime.
3. **Running.** Open one connection and ask for the browser version. On rejection, reread lifecycle state once to account for a concurrent pause. If it is still running, record an access or transport failure for investigation.
4. **Browser answered.** Allow the next stage to run its application-specific checks. A successful browser connection says little about whether a site still accepts an old login or whether the page rendered correctly.

If you use Kubernetes, apply this check where you decide whether to dispatch work. Putting it in a worker Pod's liveness check would tie the worker's restart policy to a browser that might be deliberately off. The [Kubernetes probe guide](https://kubernetes.io/docs/concepts/workloads/pods/probes/) explains the difference between readiness and liveness.

## Probe one disposable Chrome

The probe sends only `Browser.getVersion` and closes the connection. It creates no tab, navigates nowhere, and has a deadline. You need Node.js and the `ws` package (`npm install ws` in a scratch directory). Set `BROWSER_PROBE_CDP` in the process environment from your secret store. Use a browser you own, since CDP access grants control even though this probe sends a single read-only command.

Save this as `probe.cjs` and run `node probe.cjs`.

```javascript
const assert = require("node:assert/strict");
const WebSocket = require("ws");

function probe(endpoint) {
  return new Promise((resolve, reject) => {
    const socket = new WebSocket(endpoint, { handshakeTimeout: 9000 });
    const deadline = setTimeout(() => finish(new Error("The CDP check exceeded its deadline")), 12000);
    let finished = false;

    function finish(error, result) {
      if (finished) return;
      finished = true;
      clearTimeout(deadline);
      socket.terminate();
      if (error) reject(error);
      else resolve(result);
    }

    socket.on("error", () => finish(new Error("CDP transport did not complete")));
    socket.on("unexpected-response", (_request, response) => {
      response.resume();
      finish(null, { upgrade: response.statusCode, commandSucceeded: false });
    });
    socket.on("open", () => socket.send(JSON.stringify({ id: 1, method: "Browser.getVersion" })));
    socket.on("message", (bytes) => {
      const message = JSON.parse(bytes.toString());
      if (message.id !== 1) return;
      if (message.error || typeof message.result?.product !== "string") {
        finish(new Error("Browser.getVersion did not return a browser version"));
        return;
      }
      finish(null, { upgrade: 101, commandSucceeded: true, product: message.result.product });
    });
  });
}

(async () => {
  const endpoint = process.env.BROWSER_PROBE_CDP;
  assert(endpoint);
  console.log(JSON.stringify(await probe(endpoint)));
})().catch(error => {
  console.error(error.message);
  process.exitCode = 1;
});
```

I ran this on a disposable Chrome 158 using [Cloudbrowser's browser lifecycle interface](https://cloudbrowser.tv/docs/browsers). I work on Cloudbrowser. The instance had website egress blocked. The probe used the same browser-level connection URL throughout the sequence.

| Action before the probe | State read from the lifecycle API after the probe | What Chrome's gateway returned |
| --- | --- | --- |
| Create and wait until running | Running | WebSocket upgrade 101, then a Chrome version |
| Pause and wait until paused | Paused | HTTP 403 during upgrade |
| Explicitly resume and wait, using the same link | Running | WebSocket upgrade 101, then a Chrome version |
| Revoke the link while the browser is running | Running | HTTP 403 during upgrade |

The access rejection alone did not distinguish the two cases. The lifecycle readback showed that the first probe left the browser paused and that the last probe left it running. The experiment used one provider and one disposable profile. Other gateways can choose different status codes and lifecycle states. Keep provider statuses at the adapter boundary and send your scheduler the coarse outcomes it can act on.

Log the operation state, a timestamp, and the outcome from this probe. Leave the endpoint and response body out of your logs. A CDP URL can carry a credential in its path or query string. For an idle-paused service, keep the probe tied to a planned job or diagnostic. Frequent successful connections can affect how the provider measures inactivity.

Codex helped prepare the fixture and this article.
