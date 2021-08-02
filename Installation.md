## Beginnergs Method
> just copy and paste those commands, one by one
```bash
$ pkg install git 
$ git clone https://github.com/farhansadik/echominal.git ~/.config/echominal
$ bash ~/.config/echominal/tools/install
```
To **run** echominal type: 
```bash
$ echominal
```

## Manual (git clone) Method
1. Update packages to latest version
    - Update sources `pkg update && pkg upgrade`
    - Install git using `pkg install git` command.
2. Clone repository files in `$HOME/.config/echominal` by typing the following command: 
```bash 
$ git clone https://github.com/farhansadik/echominal.git  ~/.config/echominal
```
3. Install echominal 
```bash 
$ bash ~/.config/echominal/tools/install
```
<!--
4. Enter `ls` command, for check all of files directory. The output looks like ~
  ```
  farhansadik@linux ~ > ls
  ChangeLog  extras.zip  install  LICENSE  README.md
  ```
5. Setup permission to installer `chmod +x install` and hit enter.
6. Then run the installer sctipt `./install`. Remember that, the installer would take few more minutes and it would take about 50 megabytes of internet. This installer will needed 100 megabyte free storage on system. `(PhoneMemory / sdcard)`
-->
4. After install all of packages, close **termux app** and open it again..
5. Hope, everything works fine. If you face any problem please mail me at `farhansadikriduan@gmail.com` or create a issue on [here](https://github.com/farhansadik/echominal/issues). I'll try my best to fix those issue.

*. Thank You

Farhan Sadik