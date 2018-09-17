# KernelCanvas
## constructor:
```python
numberOfKernels = 10
dimension = 2
bitsByKernel = 3 # default value
k = KernelCanvas(
    numberOfKernels,   # required
    dimension,         # required
    bitsBykernel,      # optional
)
```
- **numberOfKernels: [int]** This the number of kernel you wish to create.
- **dimension: [int]** This is the dimension of your input.
- **bitsByKernel: [int]** this is the number of bits by kernel in the output data.

## methods:
# transform
This method receive a list of points in double precision with dimension passed in the creation of KernelCanvas object.
 
```python
from random import random

k = KernelCanvas(10,2,3)

sequenceData = []
for i in range(100):
    point = [0.0,0.0]
    point[0] = 10*random()
    point[1] = 10*random()
    sequenceData.append(point)

out = kc.transform(sequenceData)

```
It will return the list of new input mapped from kernel. It will just zeros and ones of size numberOfKernels * bitsBykernel