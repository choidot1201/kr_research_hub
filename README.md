# kr_research_hub

One tabbed page for three existing dashboards, each kept in its own project:

| Tab | Source (symlink) |
|---|---|
| KR HC/Consumer Monitor | `monitor` → `../Equity research/kr_hc_consumer_ra/dashboard` |
| Amazon Tracker | `amazon` → `../amazon_beauty_dashboard` |
| Global Pipeline | `pipeline` → `../clinical_pipeline_tracker` |

Each tab is an iframe, so the apps stay isolated and are still edited in their own folders.

Same `index.html` serves both modes, picked by hostname:

- **localhost** → all 3 tabs from the symlinks.
- **anywhere else** (GitHub Pages: https://choidot1201.github.io/kr_research_hub/) → Amazon + Pipeline only, framed from their own github.io deploys. Monitor tab is dropped because it needs `config.local.js` tokens; the symlinks are gitignored.

Run locally:

    python3 -m http.server --bind 127.0.0.1 8800   # then open http://localhost:8800

Or the `kr-research-hub` launch config in `~/Desktop/Coding/.claude/launch.json`.
