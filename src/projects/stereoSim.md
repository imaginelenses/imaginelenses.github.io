---
title: 'Stereo Sim - Interactive Binaural Audio Simulator'
date: '2026-11-01'
when: 'Nov 2026'
techStack: ['python', {'NumPy': 'https://numpy.org/'}, {'SciPy': 'https://scipy.org/'}, {'PyAudio': 'https://people.csail.mit.edu/hubert/pyaudio/'}, {'Matplotlib': 'https://matplotlib.org/'}, {'Tkinter': 'https://docs.python.org/3/library/tkinter.html'}, {'Pillow': 'https://pillow.readthedocs.io/'}]
source: 'https://github.com/imaginelenses/stereoSim'
badge: '<a class="github-button" href="https://github.com/imaginelenses/stereoSim" data-icon="octicon-star" data-show-count="true" aria-label="Star imaginelenses/stereoSim on GitHub">Star</a>'
---

An interactive desktop application for exploring how interaural time and level differences shape spatial hearing. stereoSim renders mono audio in real time and lets the listener move a source from 90° left to 90° right through a graphical Tkinter interface.

<div class="projectDemoFrame">
  <video class="projectDemo" width="576" height="864" poster="/media/projects/stereosim-demo-poster.jpg" autoplay muted loop playsinline preload="metadata" aria-label="stereoSim interface demonstration">
    <source src="/media/projects/stereosim-demo.mp4" type="video/mp4">
    <a href="/media/projects/stereosim-demo.mp4">View the stereoSim demonstration.</a>
  </video>
</div>

The audio engine uses a head-radius model for fractional-sample ITD delays and a frequency-dependent Brown-Duda head-shadow filter for ILD. Loudness compensation keeps the perceived level stable as the source moves, while decorrelated early reflections and a short reverberation tail place the directional sound in a simulated room.

A guided 10-trial listening sequence fits the cue strength to the listener and saves the resulting head-radius and level-difference profile locally. The application also plots the latest direct signal at each ear, exposing the timing and amplitude cues as the source moves.

The result combines real-time ITD and ILD panning for stereo headphones with smooth fractional-delay and directional-filter transitions, stereo early reflections and reverberation, personalized listening calibration with local profile persistence, and a live left/right ear waveform view.
