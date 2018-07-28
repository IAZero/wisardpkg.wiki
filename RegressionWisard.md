# RegressionWisard
## constructor:
```python
addressSize = 3

rwsd = RegressionWisard(
   addressSize,              # required
   orderedMapping=False,     # optional
   ignoreZero=False,         # optional
   completeAddressing=True,  # optional
   base=2                    # optional
)
```
The default value for the optional parameters are showing in the example above.
- **addressSize: [int]** is the size of addressing RAM.
- **orderedMapping: [boolean]** this enable or disable the random mapping.
- **ignoreZero: [boolean]** this enable or disable the RegressionWisard to read the address zero in each RAM.
- **completeAddressing: [boolean]** this enable or disable the automatic complete of addressing in the case when the size of entry is not divisible by address size, this create redundant information, but address all indexes of entry.
- **base: [int]** this is the base of addressing, by default is binary addressing.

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