ncurses dialog


### Считывает строчки из файла и использует их как аргумент для питонячьего скрипта
```
cat ./dt | xargs -I {} ./add_partition_for_events.py {}
```


# Date & time for logs
```
date +"%y/%m/%d %T"
```


# Xargs
```
xargs -I {} -P 60 bash -c "whoami" 
```
## Debug xargs
```
 xargs -I {} -P 60 echo "whoami" 
```

## Magic for xargs if input is one sting
```
tr " " "\n"

echo "one teo three" | tr " " "\n" | xargs -I {} echo HELLO {}
```

# Set
[Set Params](https://sites.google.com/site/bashhackers/commands/set)