# ml-from-scratch

Core machine learning and deep learning, implemented from first principles: one concept a day, in plain Python/NumPy and PyTorch.

Every implementation comes with a short derivation of the math behind it and tests that check its outputs and gradients against PyTorch or NumPy, so the math, the code and the results agree.

## Layout

| Folder | Contents |
|---|---|
| [`implementations/`](implementations) | From-scratch code, one folder per topic, each with tests against a reference implementation |
| [`derivations/`](derivations) | Short write-ups of the math: gradients, losses, optimizers, normalization, attention |

## Roadmap

1. **Autograd and backpropagation:** scalar autograd engine, MLP, training loop
2. **Classical ML:** linear and logistic regression, regularization, SVMs, decision trees
3. **Training deep nets:** initialization, batch norm, optimizers, manual backprop through a full network
4. **Transformers and LLMs:** attention, BPE tokenizer, a GPT-style model

## Index

Each entry links to its implementation and derivation. Entries are added as each one lands.

Larger projects live in their own repositories.
