# Coaching clips from dashcam recordings

Triage dashcam recordings: Gemini finds safety events, a filter drops uneventful drives, a review step checks events, and a template renders blurred coaching clips.

[Walkthrough](GUIDE.md) · [Interactive guide](https://editframe.com/docs/guides/pipelines/fleet-dashcam)

## Quick start

Use Node.js 24 and npm. You need an Editframe organization with [Pipelines and LLM steps enabled](https://editframe.com/factory#contact). Hosted processing can incur charges.

```bash
git clone https://github.com/editframe/quickstart-fleet-dashcam.git
cd quickstart-fleet-dashcam
```

Set `EDITFRAME_TOKEN` in your terminal to the organization’s API key from the [Developers dashboard](https://editframe.com/resource/developers). Keep it out of browser code and Git.

Run the [sample footage](examples/fleet-dashcam/sources.json) through [pipeline.json](examples/fleet-dashcam/pipeline.json). The source list includes credits and usage terms.

```bash
node examples/scripts/run-example.mjs fleet-dashcam --review wait
```

When a run pauses, [review the proposed results](https://editframe.com/docs/api/pipeline-runs#reviews) in the dashboard. The command waits for your decision.

Open `summary.json` in the printed directory. Each recording has its own `outputs/` folder and any downloaded renders in `media/`.

An uneventful drive can finish as `filtered`. Check the overlays on the other drive’s coaching clips.

## Adapt with a coding agent

> Read GUIDE.md and the [Editframe pipeline skill](https://github.com/editframe/skills/tree/main/editframe-pipelines). Adapt this example to my inputs. Show me how to verify the result. Ask before uploading media or starting a paid run.
