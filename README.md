# tail ℓ₁-Deep Knockoff Machine

## Project Structure

```
tailDeepKnockoff/
├── __init__.py         
├── tailtrain.py        #  training example
├── tailmachine.py      #  neural network  + pruning
├── mmd.py              # MMD loss functions
├── gaussian.py         # Gaussian knockoff baseline
├── data.py             # Data samplers for 4 distributions
└── parameters.py       # Hyperparameter configurations per model
```

## Requirements

```bash
pip install numpy torch scipy cvxpy cvxopt pandas
```

## Run training example

```bash
python tailtrain.py
```

This trains a **tail ℓ₁ Deep Knockoff machine** on a **multivariate Student's-t** distribution. The code references the code provided in the following article.
Y. Romano, M. Sesia, E. Candès, Deep knockoffs, {\em Journal of the American Statistical Association}, 2020, 115 (532):1861–1872.
