# Latent Space Loom: Attention & Entropy Sandbox

An interactive, single-file educational sandbox that visualizes how transformer self-attention weaves weighted connections across tokens in a latent embedding space. Styled in a warm watercolor-and-ink field guide aesthetic.

**Live Demo:** https://btaira.github.io/ai-latent-space-loom/

## What "Latent Space Loom" Means
- **Latent Space:** The hidden, high-dimensional mathematical map inside a neural network where tokens live as coordinates (embeddings), with related concepts clustering together.
- **Loom:** A weaving machine that pulls threads together to form a pattern—mirroring how **self-attention** stretches weighted arcs between tokens to build context and meaning across a sentence.

## Features
- **Zero dependencies:** Single self-contained `index.html` file with no build step required.
- **Interactive Attention Arcs:** Live HTML5 Canvas Bézier curves showing token-to-token attention weights.
- **4 Simulated Attention Heads:** Switch between `Syntax/Pos`, `Semantic Echo`, `Long-Range Ref`, and `Next-Token Focus`.
- **Real-Time Controls:** Adjust **Temperature** and **Context Decay** to see how softmax sharpness and distance bias reshape attention.
- **Shannon Entropy Telemetry:** Hover or click any token to pin its arcs and inspect its entropy and probability distribution.
- **2D Embedding Constellation:** Synchronized visualization showing how tokens cluster in latent space.
- **Explanation Bubbles (`?`):** Built-in popovers explaining every control, metric, and panel (with a header **Show Hints / Hide Hints** toggle).
- **Inline Explanations:** Short notes inside the card each one describes: why models have many heads, how to read the arcs, how to read the entropy numbers, other attention diagrams, and what red vs. blue means.
- **JSON Snapshot Export:** One-click copy of the current token-attention state.

## Running Locally
Open `index.html` directly in any modern browser—no server or package manager needed.

## License
MIT (or your preferred license)
