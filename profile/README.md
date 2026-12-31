<a href="https://vezryn.com/"><img src="https://raw.githubusercontent.com/Vezryn-LLC/.github/main/profile/assets/long-view-4x1.jpg" width="100%" alt="Vezryn — a single light trail crosses a mountain pass at dawn"></a>

## What survives a session?

We’re building tools for AI employees whose work spans many sessions. An employee should be able to resume work on a different machine with the same identity, responsibilities and record of the team’s decisions.

Suppose an editor withdraws publishing rights overnight. In the morning, the employee should still know the draft, the sources and the deadline. It should no longer be able to publish.

<a href="https://github.com/Vezryn-LLC/graph-community"><img src="https://raw.githubusercontent.com/Vezryn-LLC/.github/main/profile/assets/graph.jpg" width="100%" alt="Graph Community"></a>

### From a ready issue to a pull request

[**Graph Community**](https://github.com/Vezryn-LLC/graph-community) is our flagship open-source project. You choose which GitHub repositories to enroll. A native Codex coordinator checks ownership and prerequisites for issues marked `status:ready`, then gives a worker an isolated checkout. You review the changes and tests in GitHub.

Community runs headlessly under Apache 2.0. Graph Studio is a separate private interface.

**Try it locally.** Use Python 3.11+ and Git on Linux or macOS. [Download and verify v0.2.0](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md#acquire-source-and-make-a-fresh-runtime-copy), then run these commands from the package root.

```sh
cd examples/first-issue
python3 -B greet.py Ada
```

The [example](https://github.com/Vezryn-LLC/graph-community/blob/main/examples/first-issue/README.md) prints `Hello, Ada!` without signing in, calling a model or writing to GitHub.

<details>
<summary>What changes for a real pull request?</summary>

Start from a clean Git checkout. Follow the [native setup](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md#prepare-for-native-work) to authenticate GitHub CLI and Codex, verify worker delegation and confirm trusted lifecycle hooks. Check the [platform limits](https://github.com/Vezryn-LLC/graph-community/blob/main/PLATFORMS.md) before unattended work. The Linux adapter is enabled in v0.2.0. The macOS and Windows adapters are experimental.

</details>

[Quickstart](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md) · [Releases](https://github.com/Vezryn-LLC/graph-community/releases) · [Documentation](https://github.com/Vezryn-LLC/graph-community/blob/main/docs/wiki/Home.md) · [Architecture](https://github.com/Vezryn-LLC/graph-community/blob/main/ARCHITECTURE.md) · [Contribute](https://github.com/Vezryn-LLC/graph-community/blob/main/CONTRIBUTING.md)

<a href="https://github.com/Vezryn-LLC/janus-openclaw-demo"><img src="https://raw.githubusercontent.com/Vezryn-LLC/.github/main/profile/assets/janus.jpg" width="100%" alt="Janus experiment"></a>

### Can you revoke access mid-session?

An OpenClaw agent made a protected request inside an NVIDIA OpenShell sandbox. One synthetic action succeeded. The owner withdrew authority while the sandbox kept running.

```text
Protected   200 OK
Owner withdraws authority
Next        403 Forbidden
Control     200 OK
```

**Janus denied the next protected request.** A separate control request still succeeded. OpenShell enforced the sandbox and network policy. Its separate provider detach did not cause the 403.

No protected action committed after withdrawal. The experiment did not establish whether an action already in flight could be canceled.

[**Internal qualification**](https://github.com/Vezryn-LLC/janus-openclaw-demo/blob/main/evidence/canonical-summary.json) · All 30 checks passed using proprietary Janus, OpenClaw and OpenShell.

[**Public reference exercise**](https://github.com/Vezryn-LLC/janus-openclaw-demo) · Run seven lifecycle checks on a separate local example. It runs without Janus, OpenShell or a model. It does not reproduce the internal qualification.

## What our evidence can establish

- [Which permission let this message through?](https://vezryn.com/updates/janus-tracing-a-message-to-its-admission/) — We linked new messages to the decision that admitted them. The original exchange still has a gap.
- [Twelve hours. Zero assignments.](https://vezryn.com/updates/twelve-hours-zero-assignments/) — We spent nearly twelve hours on recovery. The requested investigation never started.
- [Building a Local-First Intelligence Control Plane](https://vezryn.com/updates/building-a-local-first-intelligence-control-plane/) — Why a model can be installed and still be ineligible for a job.
- [Human Intention as the Organizing Principle of Computing](https://vezryn.com/updates/human-intention-as-the-organizing-principle-of-computing/) — How a question stays connected to its sources as a person moves between applications.

[Website](https://vezryn.com/) · [Products](https://vezryn.com/products/) · [Engineering notes](https://vezryn.com/updates/) · [LinkedIn](https://www.linkedin.com/company/vezryn/) · [Contact](https://vezryn.com/#contact)
