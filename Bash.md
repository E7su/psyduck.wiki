ncurses dialog


### Считывает строчки из файла и использует их как аргумент для питонячьего скрипта
```bash
cat ./dt | xargs -I {} ./add_partition_for_events.py {}
```


# Date & time for logs
```bash
date +"%y/%m/%d %T"
```


# Xargs
```bash
xargs -I {} -P 60 bash -c "whoami" 
```
## Debug xargs
```bash
 xargs -I {} -P 60 echo "whoami" 
```

## Magic for xargs if input is one sting
```bash
tr " " "\n"

echo "one teo three" | tr " " "\n" | xargs -I {} echo HELLO {}
```

# Set
[Set Params](https://sites.google.com/site/bashhackers/commands/set)