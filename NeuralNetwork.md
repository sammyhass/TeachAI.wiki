### `TeachAI.NeuralNetwork`
_Create a simple three-layer architecture_

### Initialisation
```python
nn = TeachAI.NeuralNetwork(input_nodes: int, hidden_nodes: int, output_nodes: int)
```

### Methods
* ```python
  fit(xs: list, ys: list, lr=0.01: float, epochs=10: int)
   ```
  * Fit xs to ys with neural network
  * _Example_
    ```python
     nn = TeachAI.NeuralNetwork([2, 4, 1])
     nn.fit([[1, 2]], [[1]], 0.01)
     ```
* ```python
   predict(x: list) : list
  ```
  * Predicts x based on model trained in fit

