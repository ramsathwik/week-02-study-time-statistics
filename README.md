# Week 02 – Mathematics & Statistics for Machine Learning
## Study-time Statistics

### Project overview
This project analyzes eight daily study-hour values and their paired quiz marks.
It calculates descriptive statistics, a vector dot product, covariance,
Pearson correlation, an outlier comparison, and gradient descent using
learning rates 0.01 and 0.1.

### Folder structure
```text
week-02-study-time-statistics/
├── main.py
├── study_data.csv
├── README.md
├── requirements.txt
├── outputs/
│   ├── actual_output.txt
│   └── loss_vs_iteration.png
└── walkthrough/
    ├── README.md
    └── sheet3_walkthrough.py
```

### Requirements
- Python 3.9 or later
- NumPy
- Pandas
- Matplotlib

Install dependencies:
```bash
pip install -r requirements.txt
```

Run the main project:
```bash
python main.py
```

Reproduce the Sheet 3 walkthrough:
```bash
cd walkthrough
python sheet3_walkthrough.py
```

### Data and provenance
The eight paired observations are a self-created synthetic sample for learning
and demonstration. No external dataset or personal student records were used.
The paired values are: study hours [1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 5.0]
and quiz marks [42, 48, 55, 62, 68, 74, 81, 88].

### Calculation conventions
- Mean and median are calculated on study hours.
- Population variance and standard deviation use `ddof=0` (divide by N).
- Sample variance and standard deviation use `ddof=1` (divide by N-1).
- Covariance uses the population convention (`ddof=0`).
- Correlation is Pearson's correlation coefficient.
- The dot product is the sum of element-wise products of the paired lists.

### Gradient descent method
A simple one-feature linear regression model is fitted to standardized study
hours and standardized quiz marks. The loss is mean squared error (MSE).
Standardization keeps the selected learning rates stable and comparable.
Both rates run for 500 iterations. The graph is saved to
`outputs/loss_vs_iteration.png`.

### Key observations
1. The Pearson correlation is strongly positive in this small synthetic
   sample. This describes association only; it does not prove that study time
   causes higher marks.
2. Replacing 5 study hours with 25 sharply increases the mean and population
   variance, while the median changes much less. This demonstrates that the
   mean and variance are sensitive to extreme values.
3. A constant vector has zero standard deviation, so its Pearson correlation
   with another vector is undefined. The program checks for this case instead
   of dividing by zero.
4. A larger learning rate (0.1) reduces the loss faster than 0.01 for this
   standardized example; both are compared using the same iteration count.

### Notes / limitations
The dataset has only eight synthetic observations and is intended for practice,
not for drawing conclusions about real students. Correlation is not causation.
