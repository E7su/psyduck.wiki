## dict to string
```python
''.join('{}{}'.format(key, val) for key, val in adict.items())
```