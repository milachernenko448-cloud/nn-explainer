# A dense network learning to read digits, observed step by step

An interactive explainer for the 784 → 64 (ReLU) → 10 (softmax) MNIST network from 2MA LMT AI, Class 8 (dense networks).
The network starts from random weights and trains live in the browser on 10,000 MNIST digits. It shows:

- every hidden neuron's weights as a 28 × 28 picture, updating while it trains, plus loss and test-accuracy curves
- a single neuron up close: what it looks for, which digits it votes for, which test digits excite it most
- one digit and one gradient step: softmax output, cross-entropy loss, a single nudge of the weights
- a confusion matrix over 2,000 held-out test digits, where you can tap any cell to see those mistakes
- a drawing pad to test the network on your own handwriting
- the matching Keras code for the current settings

You can change hidden layer size, optimizer (Adam / SGD), batch size and learning rate.

## Files

- `index.html`: the whole app (no libraries, no build step)
- `data.json`: 10,000 training + 2,000 test MNIST digits, gzipped and base64-encoded

## Run locally

`fetch()` doesn't work from `file://`, so start a small server:

```
python3 -m http.server
```

Then open http://localhost:8000

Data: MNIST (LeCun, Cortes & Burges).
