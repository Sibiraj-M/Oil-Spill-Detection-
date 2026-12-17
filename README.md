# Oil spill detection · vessel anomaly prototype

[Smart India Hackathon 2024 problem statement](PROBLEM%20STATEMENT%20DETAILS.pdf) · [Team presentation](PS1655.pptx) · [Python demo](Democode.py)

The demo flags unusual ship movements using latitude, longitude, speed and course. An Isolation Forest selects anomalous observations and the code requests satellite imagery around those coordinates.

## What the prototype can establish

A flagged position is a candidate for further investigation. Vessel movement alone cannot establish an oil spill. The Sentinel Hub evaluation script and image classification step are unfinished. The repository contains no validated spill detection accuracy results.

## Before running

The demo requires external API access and a configured satellite image request. Its monitoring loop repeats every ten minutes. Keep credentials outside version control, check service usage limits, and use a time window aligned with the vessel observations. The sample uses a fixed January 2024 interval.
