# Axway Amplify Fusion: one stuck payment, four steps to fix it

An independent product story and clickable prototype for Axway Amplify Fusion, built from public information. Every figure is illustrative. It is not affiliated with Axway.

**Live:** https://axway-amplify-fusion-final-github.vercel.app

## What it shows

A €14.2M payment is stuck 14 minutes before the bank cut-off. The page tells that story, and the prototype lets you live it:

1. The Live Traffic screen shows the held orders and a running cut-off clock.
2. One trace finds the cause: an expired partner certificate.
3. The fix is tested on a safe copy, and the 14 orders replay one by one.
4. A second person approves, and the name goes on the audit trail.
5. The orders release, the counts update everywhere, and the follow-up appears (certificates about to expire).

## Try it

- **Free play:** "Open prototype", then click anywhere to take over. The clock in the top bar jumps to the next step of the incident, and the replay button resets it.
- **Deep links:** `#proto=traffic`, `#proto=trace`, `#proto=sec`, `#proto=reports` and the other screen ids open the prototype on that screen.
- **Ask Fusion** and the `⌘K` palette both know where the incident stands.
- **Open prototype** plays five short story journeys by itself (connect safely, investigate, anticipate, know the whole picture, build it in days). Click anywhere to pause and take over, use the bar at the bottom, or pick one journey from the **Journeys** menu in the top bar.
- **Business Insights:** "Find me savings" costs the savings from sample telemetry, with sliders for the assumptions.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole product: story, diagrams, prototype and eval canvas. No build step, no dependencies. |
| `assets/maria.jpg` | Photo of the illustrative persona (Rodrigo Rodrigues, Unsplash). |
| `assets/ashish.jpg` | Author photo. |
| `.nojekyll` | Lets GitHub Pages serve the files as they are. |

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Any static host works. For GitHub Pages, publish `main` from the repository root.

## Notes

- **Who builds it:** Chapter 06 compares building with your own team or an integrator, having an agent write a tested script, and using a unified-API partner such as Merge or Kombo, and suggests a mix. It then shows how to prove it works. Partner scope is as the vendors describe it publicly. No relationship with them is assumed.
- Competitor and market views are the author's reading of public information, not verified fact.
- Sample data only. No customer data is used anywhere.
