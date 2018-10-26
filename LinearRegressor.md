### `TeachAI.LinearRegressor`
_Create a simple linear regression model_

#### Initialisation
```python
model = LinearRegressor()
```

#### Methods
* `fit(xs: list, ys: list) : list`
  * fit xs to ys by linear regression
  * returns line mx + b in form of [m, b]
* `predict(x: float): float`
  * predicts x based on the linear regression model trained in fit