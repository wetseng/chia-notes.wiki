## 1. Modify Plotman config first
```shell
nano /home/[username]/.config/plotman/plotman.yaml
```
## 2. Reattach plotman screen
Find out the screen session
```shell 
screen -list
```
Reattach the screen session
```shell
screen -r [session]
```

## 3. Kill the current plotman process, hit `Ctrl + Z`

## 4. Restart the plotman process
```shell
plotman plot
```

## 5. Exit the session, hit 'Ctrl + A` then `Ctrl + D`