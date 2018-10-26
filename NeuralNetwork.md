### `TeachAI.NeuralNetwork`
_Create a simple three-layer architecture_

### Initialisation
```python
nn = TeachAI.NeuralNetwork(architecture: list)
```
  * Architecture must be a list of length 3

### Methods
* ```python
  fit(xs: list, ys: list)
   ```
  * Fit xs to ys with neural network
  * _Example_
    ```python
     nn = TeachAI.NeuralNetwork([2, 4, 1])
     nn.fit([[[0], [1]]], [[[1]]])
     ```
* ```python
   predict(x: list) : list
  ```
  * Predicts x to y 

