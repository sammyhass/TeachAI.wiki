### `TeachAI.NeuralNetwork`
_Create a simple three-layer architecture_

### Initialisation
```python
nn = TeachAI.NeuralNetwork(architecture=[2, 4, 2]: list)
```
  * Architecture must be a list of length 3

### Methods
* ```python
  fit(xs: list, ys: list, lr=0.01: float)
   ```
  * Fit xs to ys with neural network
  * _Example_
    ```python
     nn = TeachAI.NeuralNetwork([2, 4, 2])
     nn.fit([[[1], [2]]], [[[3], [4]]], 0.01)
     ```
* ```python
   predict(x: list) : list
  ```
  * Predicts x to y 

