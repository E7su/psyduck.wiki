## Dict to string
```python
''.join('{}{}'.format(key, val) for key, val in adict.items())
```

## Magic to transform string representation of a Dictionary to a dictionary
```python
string = ast.literal_eval(string)
assert type(new_dict) is dict
```