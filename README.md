# Nonlinear Curve Fitting and Parameter Estimation

This project compares four optimization algorithms for estimating parameters of nonlinear models from noisy synthetic data. It was prepared for CEN 536 - Optimization Methods and Algorithms, Project 11.

The experiments ask how accurately and reliably each optimizer recovers model parameters under different noise levels and starting guesses. The implementation and plots are in [`curve_fitting.ipynb`](curve_fitting.ipynb).

## Models and experiment

The notebook generates 100 evenly spaced observations for each of three models at noise levels of 1%, 5%, and 10% of the noise-free output range:

| Model | Function | True parameters | x range |
|---|---|---|---|
| Exponential decay | `a * exp(-b*x) + c` | `(5, 1.2, 1)` | `[0, 5]` |
| Logistic growth | `L / (1 + exp(-k*(x - x0)))` | `(10, 1.5, 5)` | `[0, 10]` |
| Damped sinusoid | `A * exp(-lambda*x) * cos(omega*x + phi)` | `(5, 0.3, 3, 0.5)` | `[0, 10]` |

The four optimizers compared are:

- Gradient descent with an Armijo backtracking line search
- Full-batch Adam
- Levenberg-Marquardt
- Nelder-Mead

For each optimizer, the notebook runs 30 trials per model/noise case with both close and far initial guesses, for 2,160 comparison runs total. A trial is counted as a success when its estimated parameters are within 1% mean relative difference of a reference least-squares solution. The notebook also tunes Adam's learning rate using separate runs.

## Run the notebook

Requirements: Python 3, Jupyter, NumPy, SciPy, pandas, and Matplotlib.

Install the Python packages and launch Jupyter:

```bash
python -m pip install numpy scipy pandas matplotlib jupyter
jupyter notebook
```

Open `curve_fitting.ipynb` and run all cells from top to bottom. The notebook uses fixed random seeds for reproducibility and takes approximately one to two minutes to run. Running it regenerates `synthetic_data.csv` and `results.csv`, replacing their existing contents.

## Project files

- [`curve_fitting.ipynb`](curve_fitting.ipynb) — experiment code, methodology, plots, and discussion.
- [`synthetic_data.csv`](synthetic_data.csv) — generated observations for all model/noise combinations (900 rows).
- [`results.csv`](results.csv) — comparison-run outcomes (2,160 rows).
- [`Nonlinear_Curve_Fitting_Report.pdf`](Nonlinear_Curve_Fitting_Report.pdf) — project report.
- [`Nonlinear_Curve_Fitting_Presentation.pptx`](Nonlinear_Curve_Fitting_Presentation.pptx) — project presentation.

The results CSV includes the initial-guess category, model, noise level, run number, optimizer, success flag, parameter error, sum of squared errors (`S`), iteration and evaluation counts, and elapsed time. `n_grad` and `n_jac` count gradient and Jacobian evaluations; counts not applicable to an optimizer are zero.

## Main findings

In the notebook's 30-run-per-case experiments, all four optimizers had 100% success with close initial guesses. With far initial guesses, Adam and Nelder-Mead each succeeded in 99.3% of runs, Levenberg-Marquardt in 95.2%, and gradient descent in 90.7%. Levenberg-Marquardt was the least costly when the starting guess was close to the solution; Adam and Nelder-Mead were more reliable when it was far away.

These are results for the tested synthetic models and settings, not a general guarantee. The study uses only three small models, Gaussian noise, two starting-guess ranges, and 30 runs per case; measured runtimes also depend on the machine.
