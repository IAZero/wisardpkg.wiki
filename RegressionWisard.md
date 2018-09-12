# RegressionWisard
## constructor:
```python
addressSize = 3

rwsd = RegressionWisard(
   addressSize,                # required
   orderedMapping=False,       # optional
   completeAddressing=True,    # optional
   useQuadradicPrecision=True, # optional
   minZero=0,                  # optional
   minOne=0,                   # optional
)
```
The default value for the optional parameters are showing in the example above.
- **addressSize: [int]** is the size of addressing RAM.
- **orderedMapping: [boolean]** this enable or disable the random mapping.
- **completeAddressing: [boolean]** this enable or disable the automatic complete of addressing in the case when the size of entry is not divisible by address size, this create redundant information, but address all indexes of entry.
- **useQuadraticPrecision: [boolean]** if true it use quadratic precision in the calculation of output y.
- **minZero: [int]** this set a minimum value of zeros in the address to a position in the ram.
- **minOne: [int]** this set a minimum value of ones in the address to a position in the ram.

## methods:
### train
This method train with the data passed to it.
```python

# load input data, just zeros and ones  
X = [
      [1,1,1,0,0,0,0,0],
      [1,1,1,1,0,0,0,0],
      [0,0,0,0,1,1,1,1],
      [0,0,0,0,0,1,1,1]
    ]

# load target data, which must be a float array
y = [
      0.2,
      0.3,
      0.7,
      0.8
    ]

wsd.train(X, y)
```
### predict
This method predict the output value, based on what it learn.
```python

# load input data, just zeros and ones  
X = [
      [1,1,1,0,0,0,0,0],
      [1,1,1,1,0,0,0,0],
      [0,0,0,0,1,1,1,1],
      [0,0,0,0,0,1,1,1]
    ]

# the output is a list of floats, this represent the target value reached based on input.
out = wsd.predict(X)
```