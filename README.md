# Business Decision Exercise
This project is part of a TripleTen Practicum exercise focused on making data-driven marketing decisions. The objective is to prioritize hypotheses for business growth and analyze the outcomes of an A/B test to determine the most effective strategy.

## Project Overview
The analysis is divided into two primary parts:
1.  **Hypothesis Prioritization**: Evaluating marketing hypotheses using the ICE and RICE frameworks to identify high-impact, high-confidence initiatives.
2.  **A/B Test Analysis**: Monitoring and evaluating the performance of two different groups (A and B) based on revenue, average order size, and conversion rates to determine the winner of the experiment.

## Data Description
The project utilizes three simulated datasets located in the `/datasets/` directory:

-   **`hypotheses_us.csv`**: Contains marketing hypotheses with scores for Reach, Impact, Confidence, and Effort.
-   **`orders_us.csv`**: Log of individual transactions, including revenue and group assignment (A/B).
-   **`visits_us.csv`**: Daily traffic counts for each test group.

## Tech Stack
-   **Environment**: Jupyter Notebook
-   **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, SciPy (for statistical significance testing).

## Methodology
-   **Prioritization**: Calculation of ICE and RICE scores to rank hypotheses.
-   **Visual Analysis**: Plotting cumulative revenue, average order size, and relative changes.
-   **Statistical Testing**: Conducting Z-tests and non-parametric tests (Mann-Whitney U) to validate A/B test results.
