Welcome to the multivarite wiki!

pip install scikit-learn\
import numpy as np\
from sklearn.linear_model import LinearRegression\

Sample data\
Replace this with your own dataset\
X = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) # Features\
y = np.array([10, 20, 30]) # Target variable

Create a linear regression model\
model = LinearRegression()

Fit the model to the data\
model.fit(X, y)

 Predict using the model\
new_data = np.array([[2, 3, 4], [5, 6, 7]])  # New data for prediction\
predictions = model.predict(new_data)

Print the predictions\
print("Predictions:")\
for i in range(len(predictions)):
    print(f"Sample {i + 1}: {predictions[i]}")


Predictions:
Sample 1: 13.333333333333332
Sample 2: 23.333333333333336
