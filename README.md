# Random-Forest-Model-on-chemistry-lab-experiments
I applied random forest and linear regression model on a synthetic chemisry lab experiments dataset to predict yield of the reactions of different types
But both models perform poorly due to synthetic dataset
here are the expected ideal results for model
R² Score	Interpretation
0.85 – 1.0	Excellent — rare in real chemistry, usually means the process is well-controlled and features are highly informative (e.g. controlled lab automation data)
0.6 – 0.85	Good, realistic target for a well-designed chemistry dataset with informative features (temperature, catalyst loading, pressure profile, etc.)
0.3 – 0.6	Moderate — common with noisy real lab data, or when some but not all relevant variables were recorded
0.0 – 0.3	Weak — model barely beats guessing the average
Below 0	No real signal — model is worse than just predicting the mean every time (this is where your current result sits, at ≈ -0.09)
