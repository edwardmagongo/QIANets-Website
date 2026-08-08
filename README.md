# QIANets: Quantum-Integrated Adaptive Networks for Reduced Latency and Improved Inference Times in CNN Models

Project landing page for the paper, accepted to the NeurIPS 2024 workshop on Neural
Compression.

**[Live site →](https://edwardmagongo.github.io/QIANets-Website/)**

## Paper

[*"QIANets: Quantum-Integrated Adaptive Networks for Reduced Latency and Improved Inference
Times in CNN Models"*](https://arxiv.org/abs/2410.10318) — Zhumazhan Balapanov, Vanessa
Matvei, Olivia Holmberg, Edward Magongo, Jonathan Pei, Kevin Zhu. Accepted to the NeurIPS
2024 workshop on Neural Compression.

The evaluated results (model size reduction, accuracy retention, inference latency) are
reported there and on the live site's Results section — this README doesn't restate them
separately to avoid the numbers drifting out of sync with the source.

## What's here

A static HTML project page presenting the paper: motivation, the quantum-inspired
compression techniques (pruning, tensor decomposition, annealing-based matrix
factorization), the CNN backbones they're applied to (GoogLeNet, DenseNet, ResNet-18), and
the results, in the standard academic-paper-landing-page format.

The implementation behind the paper lives in
[Quantum-Inspired-Model-Compression](https://github.com/edwardmagongo/Quantum-Inspired-Model-Compression);
this repository is the presentation layer only — plain HTML/CSS/JS, no build step.

```
index.html          # page content and layout
index.css           # page-specific styles
index.js            # carousel / interaction behavior
Diagram.png          # architecture figure
Github Logo.jpg      # GitHub link icon
bulma*.css / bulma*.js       # vendored Bulma framework + carousel/slider plugins
fontawesome*.css / .js       # vendored Font Awesome
```

## Running locally

No build tooling required — open `index.html` directly in a browser, or serve the directory:

```bash
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## License

[MIT](LICENSE)
