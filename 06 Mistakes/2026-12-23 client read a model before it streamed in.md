---
tags: [mistake, client, streaming]
game: all
---
# Client script stopped because a model had not streamed in
- What happened: Rocket map step 1. The client read `myPlot.Pump.Barrel` directly at start. The pump had not arrived yet, the script stopped, and the telescope did nothing. The first Play run looked fine.
- Rule now: at client start, use `WaitForChild` for every workspace model the script reads. Read the console again after every Play run, not only the first.
- Came back?
