# Yashwant Sinha - Power Systems Lab

An interactive, browser-based simulator for three-phase AC power systems, with a guided 120-minute virtual lab.

## Explore

- Adjust line-to-line voltage, frequency, phase resistance, and reactance.
- Compare balanced star (Y) and delta (Δ) loads.
- View three-phase waveforms and the load connection diagram.
- Inspect RMS phase and line values, real and reactive power, and power factor.
- Follow the timed star–delta experiment, including the power-factor design challenge.
- Print the lab sheet or export recorded trials as CSV.

## Run

Open `index.html` in a modern browser. The simulator uses client-side HTML, CSS, and JavaScript.

## Live simulator

[Open the public simulator](https://three-phase-power-lab.yashwant-sin-5026.chatgpt.site)

## Model notes

The simulator uses a balanced sinusoidal source and identical series R–X load branches. Reactance is entered directly and is held fixed when frequency changes; a physical inductor's reactance changes with frequency.
