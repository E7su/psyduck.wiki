ncurses dialog


### Считывает строчки из файла и использует их как аргумент для питонячьего скрипта
```
cat ./dt | xargs -I {} ./add_partition_for_events.py {}
```


# Date & time for logs
```
date +"%y/%m/%d %T"
```