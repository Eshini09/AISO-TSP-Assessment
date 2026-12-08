TRAVELLING SALESMAN PROBLEM: SIMULATED ANNEALING VS GENETIC ALGORITHM

PROJECT OVERVIEW

This project implements and compares two optimisation algorithms for solving the Travelling Salesman Problem (TSP): Simulated Annealing and Genetic Algorithm.

The objective is to find a short route that visits every city exactly once and returns to the starting city.

ALGORITHMS

1. Simulated Annealing (SA)
A single-solution search algorithm that explores neighbouring routes and uses a temperature-based mechanism to sometimes accept worse solutions.

2. Genetic Algorithm (GA)
A population-based algorithm that evolves candidate routes using tournament selection, Order One Crossover (OX1), mutation and elitism.

DATASET

The project uses the provided cities 2.csv dataset, containing the names and coordinates of 50 cities.

Euclidean distance is used to calculate distances between cities.

Both algorithms are evaluated using 10, 20, 30, 40 and 50 cities.

PROJECT FILES

- TSP SA vs GA(1).ipynb – Main Jupyter Notebook containing the implementations, experiments and visualisations.
- cities 2.csv – Dataset containing city names and coordinates.

REQUIREMENTS

Python 3 and the following libraries:

- NumPy
- Pandas
- Matplotlib
- SciPy
- IPython

SETUP AND INSTALLATION

1. Clone this repository.

2. Navigate to the project directory.

3. Install the required libraries:

pip install numpy pandas matplotlib scipy ipython

4. Make sure cities 2.csv is in the same directory as the Jupyter Notebook.

5. Open the notebook using Jupyter Notebook or JupyterLab.

6. Run the notebook cells from top to bottom.

USAGE

The notebook performs the following tasks:

- Loads and validates the dataset.
- Calculates the distance matrix.
- Implements both optimisation algorithms.
- Performs parameter tuning.
- Evaluates both algorithms across different problem sizes.
- Conducts 30 independent runs for each algorithm and problem size.
- Performs statistical analysis.
- Generates performance and convergence graphs.
- Conducts additional evaluation-budget experiments.
- Exports the best routes found.

EXPERIMENTAL SETTINGS

The main experiments use 30 independent runs per algorithm and problem size, with a common evaluation budget of 5,000 objective-function evaluations per run.

Random seeds are recorded to support reproducibility.

RESULTS

Under the selected parameter configurations and the main evaluation budget, Simulated Annealing achieved better average route distances, particularly for larger problem sizes.

Additional experiments showed that the Genetic Algorithm improved considerably when given a larger evaluation budget.

Detailed results and analysis are available in the Jupyter Notebook and accompanying technical report.

AUTHOR

Developed as part of the AI for Search and Optimisation module at the University of the West of England (UWE Bristol).

AI USAGE DECLARATION

AI tools were used to support concept clarification, code review, and debugging. The implementation and experimental work were reviewed and understood by the author.
