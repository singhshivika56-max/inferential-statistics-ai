# Inferential Statistics in Physics

A comprehensive Jupyter notebook demonstrating practical applications of inferential statistics with real-world physics and materials science data.

## Project Description

This project explores fundamental statistical inference techniques using Python, with applications drawn from physics and chemistry experiments. The notebook implements and interprets various statistical tests and methodologies on real experimental data including pH measurements, catalyst enthalpy reactions, critical heat flux (CHF) data, and temperature measurements.

## Objective

To demonstrate how inferential statistics can be applied to analyze experimental data, test hypotheses, estimate population parameters, and assess the distribution properties of datasets in scientific contexts.

## Statistical Concepts Covered

### 1. Sampling and Sampling Distributions
- Central Limit Theorem visualization
- Demonstration of sampling distributions with different sample sizes
- Impact of sample size on distribution shape

### 2. Sampling Techniques
- Simple Random Sampling
- Systematic Sampling
- Stratified Sampling
- Cluster Sampling

### 3. Estimation
- Point estimation (sample mean as estimate)
- Confidence intervals for means
- Confidence intervals for proportions

### 4. Hypothesis Testing - Parametric Tests
- **One-Sample T-Test**: Testing if mean pH differs from theoretical value; testing mean molar conductivity against 120 s·cm²/mol
- **Independent T-Test (Two-Tailed)**: Comparing mean enthalpy between two different catalysts
- **Independent T-Test (One-Tailed)**: Testing if mean values exceed specified thresholds
- **Paired Samples T-Test**: Analyzing pH changes before and after adding strong acid
- **Z-Test**: Large sample testing on critical heat flux and pressure data; two-sample comparisons on diameter and CHF measurements

### 5. Goodness of Fit Tests
- **Shapiro-Wilk Test**: Assessing normality of distributions
- **Kolmogorov-Smirnov Test**: Testing against exponential and normal distributions
- **Anderson-Darling Test**: Alternative normality assessment
- **Chi-Square Test**: Testing categorical variable distributions
- **Q-Q Plots**: Visual assessment of normality

## Methodology and Workflow

1. **Data Preparation**: Load experimental data or generate synthetic datasets
2. **Exploratory Analysis**: Visualize distributions using histograms, plots, and summary statistics
3. **Test Selection**: Choose appropriate statistical test based on:
   - Sample size and population distribution
   - Whether samples are independent or paired
   - Number of samples being compared
4. **Hypothesis Formulation**: Establish null (H₀) and alternative (Hₐ) hypotheses
5. **Test Execution**: Calculate test statistics and p-values
6. **Interpretation**: Compare p-values to significance level (α = 0.05) and draw conclusions
7. **Visualization**: Create plots to support findings

## Libraries and Technologies Used

- **NumPy**: Numerical computations and array operations
- **Pandas**: Data manipulation and analysis
- **SciPy (scipy.stats)**: Statistical tests and probability distributions
- **Matplotlib**: Data visualization and plotting
- **Seaborn**: Advanced statistical visualizations
- **Scikit-learn**: Data splitting and stratified sampling
- **Statsmodels**: Additional statistical tools and diagnostics

## Key Observations and Results

### pH and Conductivity Analysis
- Demonstrated that mean pH significantly decreases when strong acid is added (paired t-test results)
- Verified mean molar conductivity of salt solution against theoretical values

### Catalyst Comparison
- One-sample and two-sample t-tests revealed significant differences in enthalpy values between catalyst A and catalyst B
- Illustrates comparative analysis in chemical experiments

### CHF Data Analysis
- Large-scale z-test analysis on critical heat flux data with multiple geometric configurations
- Tested relationships across different channel geometries (annulus, tube, plate)
- Compared pressure parameters between geometric types

### Normality Assessment
- Multiple tests (Shapiro-Wilk, KS, Anderson-Darling) applied to assess distribution shapes
- Q-Q plots provided visual diagnostics for normality
- Demonstrated that not all experimental data follows normal distributions

## How to Run the Notebook

### Prerequisites
1. Install Python 3.8 or higher
2. Install required packages (see `requirements.txt`)

### Setup and Execution
```bash
# Create a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate          # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Open the notebook in Jupyter
jupyter notebook inferential_stats.ipynb
```

### Running Cells
- Execute cells in order from top to bottom
- Each section is self-contained and can be re-run independently
- Output includes both text results and visualizations

### Note on Data Files
Some cells reference external CSV data files:
- `Data_CHF_Zhao_2020_ATE.csv` - Critical heat flux experimental data
- `physics_experiment_data.csv` - Physics experiment temperature data

If these files are not available, those sections will raise file-not-found errors. The core statistical concepts demonstrated in other sections remain executable with the synthetic or embedded data.

## Project Structure

```
inferential-statistics-ai/
├── inferential_stats.ipynb      # Main Jupyter notebook with all analyses
├── README.md                     # Project documentation
├── requirements.txt              # Python package dependencies
└── .gitignore                    # Git ignore rules for Python/Jupyter
```

## Author

Shivika

## License

This project is provided as-is for educational and portfolio purposes.
