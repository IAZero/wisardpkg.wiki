# KernelCanvas
## constructor:
```python
numberOfKernels = 4
entrySize = 16
entryColumn = 8
k = KernelCanvas(
    numberOfKernels,  # required
    entrySize,        # required
    entryColumn,      # optional
)
```
- **numberOfKernels: [int]** This the number of kernel you wish to create.
- **entrySize: [int]** This is the size of your input.
- **entryColumn: [int]** this is the size of the column of your input. If you doesn't pass a value, it will set a value based in some calculation.

## methods:
# ()
This object works like a function too. So to map you entry to the kernel do the following.
```python
X = [
      [1,1,1,0,0,0,0,0],
      [1,1,1,1,0,0,0,0],
      [0,0,0,0,1,1,1,1],
      [0,0,0,0,0,1,1,1]
    ]
k = KernelCanvas(4,8,4)

new_X = k(X)
```
It will return the list of new input mapped from kernel.

# show
This will print on the screen terminal the mapping of the kernel.
```python
k.show()
```