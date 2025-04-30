# Objectives
* Use scikit-learn to implement simple linear regression
* Create, train, and test a linear regression model on real data

Using a fuel consumption dataset, FuelConsumption.csv, which contains model-specific fuel consumption ratings and estimated carbon dioxide emissions for new light-duty vehicles for retail sale in Canada.

Dataset source: [https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64)


# The task

To create a simple linear regression model from one of these features to predict CO2 emissions of unobserved cars based on that feature.

# Steps

🔹 1. Import Required Libraries
Import the necessary Python libraries:

For data handling: numpy, pandas

For plotting: matplotlib

For scaling and modeling: sklearn

`%matplotlib` inline: ensures plots show inside the Jupyter notebook.

🔹 2. Load and Preview Dataset
Loads a CSV file from a URL into a DataFrame.

Shows a few random rows (sample(5)) and basic stats (describe()) to understand the data structure.

🔹 3. Drop Unnecessary Columns
Removes columns like MAKE, MODEL, etc., which are categorical or not useful for regression.

Prints a correlation matrix to see which numeric variables might be related to CO2 emissions.

Further drops columns that are redundant or highly correlated with others.

🔹 4. Visualize Feature Relationships
Uses a scatter matrix to visualize pairwise relationships between the remaining variables.

Rotates axis labels to make them readable.

🔹 5. Prepare Features and Normalize
Selects the features (ENGINESIZE and FUELCONSUMPTION_COMB_MPG) and the target (CO2EMISSIONS).

Uses StandardScaler to normalize the features (mean = 0, std = 1). This helps in models that are sensitive to feature scale.

🔹 6. Train-Test Split
Splits the standardized data into a training set and test set (80/20 split).

This allows training on one portion and evaluate on unseen data.

🔹 7. Train Multiple Linear Regression Model
Trains a linear regression model using both features.

Prints the learned coefficients and intercept (slope and offset).

Converts the model's results back to the original scale (before standardization) for interpretability.

🔹 8. 3D Visualization of Regression Plane
Creates a 3D plot:

X = engine size (standardized)

Y = fuel consumption (standardized)

Z = predicted CO2 emissions

Colors the test points differently depending on whether they fall above or below the regression plane.

🔹 9. 2D Regression Line Plots (Training Data)
Plots training data for each feature separately, along with the fitted line.

Helps visualize how each individual feature relates to CO2 emissions.

🔹 10. Simple Linear Regression – ENGINESIZE Only
Trains a new model using only ENGINESIZE as input.

Plots predictions vs. actual CO2 values for both training and test data.

🔹 11. Simple Linear Regression – FUELCONSUMPTION_COMB_MPG Only
Same as section 10, but using only FUELCONSUMPTION_COMB_MPG as the feature.

Helps compare how each feature performs on its own.

💡 Summary
Perform multiple linear regression using two features.

Then, evaluate each feature individually using simple regression.

And also visualize the model's predictions in both 2D and 3D.