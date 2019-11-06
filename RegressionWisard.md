# RegressionWisard
### just in the alfa version 2.0.0a4
## constructor:
```python
addressSize = 3
mean = PowerMean(1)

rwsd = RegressionWisard(
   addressSize,                # required
   orderedMapping=False,       # optional
   completeAddressing=True,    # optional
   mean=mean,                  # optional
)
```
The default value for the optional parameters are showing in the example above.

- **addressSize: [int]** is the size of addressing RAM.
- **orderedMapping: [boolean]** this enable or disable the random mapping.
- **completeAddressing: [boolean]** this enable or disable the automatic complete of addressing in the case when the size of entry is not divisible by address size, this create redundant information, but address all indexes of entry.
- **mean: [Mean]** this is the function used to make predictions [see more](https://bitbucket.org/fellowshipoftheram/hiddenwisardpkg/wiki/Mean).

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
ds = DataSet(X, y)
wsd.train(ds)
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
ds = DataSet(X)
# the output is a list of floats, this represent the target value reached based on input.
out = wsd.predict(ds)
```