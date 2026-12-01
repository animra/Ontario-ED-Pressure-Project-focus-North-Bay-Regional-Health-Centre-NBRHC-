I've built NBRHC_Ontario_ED_Project.ipynb. Open it in Colab and choose Runtime → Run all. NBRHC is in the public data, so the project focuses on it and compares it with Ontario and regional peers.

What the data shows (Ontario Health's ED page, January 2026 data)

NBRHC's average wait to first assessment by a doctor is 2.9 h, against 1.7 h for Ontario. That ranks 6th longest of 164 sites.
Admitted patients in Ontario spend 20.3 h in the ED on average, and only 26% leave within the 8 h target. That is the clearest public signal of the bed bottleneck.
Ontario's monthly first-assessment wait fell slightly over the 13 months on the page. The scenario model below shows waits rising, so the two don't agree. The scenarios depend on my assumptions, not on that trend.

What the notebook does

It reads the Ontario Health page's tables directly and falls back to an embedded January 2026 snapshot if that fails. The first cell's output tells you which one it used.
It benchmarks NBRHC against Ontario and Northern/regional peers and saves a chart.
It plots Ontario's monthly trend with a 12-month linear projection and a wide interval. Only 13 months are public, so treat that as indicative.
It runs a scenario model for volume growth, physician coverage and inpatient beds, covering both ED wait and admitted-patient boarding. All the elasticities are my assumptions and you can edit them at the top of that cell.
An LLM writes a briefing from the computed numbers only.
Claude: it uses Claude if you add ANTHROPIC_API_KEY in Colab Secrets.
Local model: otherwise it tries a small local Qwen model, which downloads a few GB, so use a GPU runtime.
Fallback: if that fails, it writes a rule-based summary.
Asking questions: an ask("...") cell lets you question the results.
It saves CSVs, charts and the briefing to /content/outputs and downloads them as a zip.
