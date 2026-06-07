**ripgrep (rg) **
```
sudo apt install ripgrep
```
Search for a string recursively in the current directory:
```
rg "TODO"
```
Search in a specific directory:
```
rg "localhost" /etc

```

***
**neovim**
```
sudo apt install neovim
```
To replace vi
```
sudo update-alternatives --install /usr/bin/vi vi /usr/bin/nvim 60
```
***
FZF
```
sudo apt install fzf
```
To add fzf to key bind ctl+F and open in nano 
```
sudo nano /etc/bash.bashrc
nano /root/.bashrc
```
paste this at end
```
# ===== FZF SMART FILE OPENER =====
fzf_open_file() {
  local file

  file=$(find . -type f 2>/dev/null | fzf --preview 'cat {}')

  if [ -n "$file" ]; then
    nano "$file"
  fi
}

bind '"\C-f": "fzf_open_file\n"'

```
Apply
```
source /etc/bash.bashrc
source /root/.bashrc
```