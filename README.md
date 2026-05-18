# Gradient Descent on a Polynomial

Applies gradient descent to `f(x) = x⁴ - 3x³ + 2` with three learning rates (0.1, 1.0, 10.0). Tracks both the x trajectory and f(x) value over iterations, with early stopping to handle numerical overflow from divergence.

## Key findings
- **lr = 0.1** → smooth convergence, final x ≈ 2.34, f(x) ≈ -6.46
- **lr = 1.0** → diverges within a few steps, x explodes
- **lr = 10.0** → diverges almost immediately

## What's covered
- Analytical gradient: `df/dx = 4x³ - 9x²`
- Trajectory plots (x vs iterations)
- Function value plots (f(x) vs iterations)
- Overflow handling via early stopping

## Tech
Python, NumPy, Matplotlib

## Run
```bash
jupyter notebook gradient_descent_on_polynomial.ipynb
```
