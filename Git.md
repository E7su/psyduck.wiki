# Git
```
.------------------------------------------------------------------------------.
|                             .mmMMMMMMMMMMMMMmm.                              |
|                         .mMMMMMMMMMMMMMMMMMMMMMMMm.                          |
|                      .mMMMMMMMMMMMMMMMMMMMMMMMMMMMMMm.                       |
|                    .MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM.                     |
|                  .MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM.                   |
|                 MMMMMMMM'  `"MMMMM"""""""MMMM""`  'MMMMMMMM                  |
|                MMMMMMMMM                           MMMMMMMMM                 |
|               MMMMMMMMMM:                         :MMMMMMMMMM                |
|              .MMMMMMMMMM                           MMMMMMMMMM.               |
|              MMMMMMMMM"                             "MMMMMMMMM               |
|              MMMMMMMMM                               MMMMMMMMM               |
|              MMMMMMMMM                               MMMMMMMMM               |
|              MMMMMMMMMM                             MMMMMMMMMM               |
|              `MMMMMMMMMM                           MMMMMMMMMM`               |
|               MMMMMMMMMMMM.                     .MMMMMMMMMMMM                |
|                MMMMMM  MMMMMMMMMM         MMMMMMMMMMMMMMMMMM                 |
|                 MMMMMM  'MMMMMMM           MMMMMMMMMMMMMMMM                  |
|                  `MMMMMM  "MMMMM           MMMMMMMMMMMMMM`                   |
|                    `MMMMMm                 MMMMMMMMMMMM`                     |
|                      `"MMMMMMMMM           MMMMMMMMM"`                       |
|                         `"MMMMMM           MMMMMM"`                          |
|                             `""M           M""`                              |
'------------------------------------------------------------------------------'
```

## Config
```bash
[user]
        name = Etsu
        email = etsu4296@gmail.com

[alias]
        home = !git config --global user.email etsu4296@gmail.com && git config --global user.name \"Etsu\"
        ivi = !git config --global user.email pazarova@ivi.ru && git config --global user.name \"pazarova\"
        alfa = !git config --global user.email pazarova@alfabank.ru && git config --global user.name \"pazarova\"

        homerepo = !git config --local user.email etsu4296@gmail.com && git config --local user.name \"Etsu\"
        ivirepo = !git config --local user.email pazarova@ivi.ru && git config --local user.name \"pazarova\"
        alfarepo = !git config --local user.email pazarova@alfabank.ru && git config --local user.name \"pazarova\"
```


## Настройка автора коммитов в git и добавление ключа
```bash
git config --global user.name "<name>"
git config --global user.email <email>
git config --list

ssh-keygen -t rsa -b 4096 -C "<email>"
eval "$(ssh-agent -s)"
```
On Linux:
```
ssh-add ~/.ssh/id_rsa
```
On Mac:
```bash
ssh-add -K ~/.ssh/id_rsa
pbcopy < ~/.ssh/id_rsa.pub
```

If you aren't already running an ssh agent you will get the following message:
```Could not open a connection to your authentication agent.```
In that situation, you can start one and set your environment up thusly
```bash
eval $(ssh-agent)
ssh-add
```



## Изменение автора коммита (если нечего терять :) )
```bash
git log --graph
git rebase -i <hash>  # от предыдущего
git log
git commit --amend --author = "Etsu"
git rebase --continue <<email>>
git log --graph
git push --force
git log --graph
```

## For VIM!
```bash
sudo update-alternatives --config editor
git config --global core.editor vim
```

## Удаление ветки testing
```bash
git branch -d testing
```

## Show remote repositories
```bash
git remote -v
```

## Rename git branch locally and remotely
```bash
git branch -m old_branch new_branch         # Rename branch locally    
git push origin :old_branch                 # Delete the old branch    
git push --set-upstream origin new_branch # Push the new branch, set local branch to track the new remote
```

## Print only commit's timestamps
```bash
git log -n1 --format="%at
```

## remote origin already exists
```
https://stackoverflow.com/questions/10904339/github-fatal-remote-origin-already-exists
```