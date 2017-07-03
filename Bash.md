ncurses dialog


### Многопоточно читает строчки из файла и использует их как аргумент для питонячьего скрипта
```
cat ./dt | xargs -I {} ./add_partition_for_events.py {}
```