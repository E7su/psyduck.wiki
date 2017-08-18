## Dict to string
```python
''.join('{}{}'.format(key, val) for key, val in adict.items())
```

## Magic to transform string representation of a Dictionary to a dictionary
```python
string = ast.literal_eval(string)
assert type(new_dict) is dict
```

## Read multiple parameters from console
```python
def main():
    a, b = map(int, input().split())
    res = a + b
    print(res)


if __name__ == "__main__":
    main()
```

## Which BLAS we use in out numpy and spark
```python
import numpy as np
np.show_config()
```