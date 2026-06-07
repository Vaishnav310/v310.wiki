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

# ==============================
# NEON / CYBERPUNK FZF CONFIG
# ==============================

# Neon theme colors
export FZF_DEFAULT_OPTS="
  --color=bg+:#0f0f1f,bg:#101020,spinner:#ff00ff,header:#00ffff,fg:#ffffff,fg+:#ff00ff,info:#00ffdd,pointer:#ff1493,marker:#00ff00,prompt:#ff00ff
  --height=50%
  --layout=reverse
  --border
  --preview-window=right:60%
  --ansi
"

# ===== FZF SMART FILE OPENER =====
fzf_open_file() {
  local file
  file=$(find . -type f 2>/dev/null | fzf \
    --preview 'batcat --style=numbers --color=always {}' \
    --preview-window=right:60%)
  [ -n "$file" ] && nano "$file"
}

bind '"\C-f": "fzf_open_file\n"'

# ===== NEON DIRECTORY CD =====
cdf() {
  cd "$(
    find / -type d 2>/dev/null | fzf \
      --preview 'eza --long --color=always --icons --group-directories-first --sort=size --all' \
      --preview-window=right:70%:wrap
  )"
}




```
Apply
```
source /etc/bash.bashrc
source /root/.bashrc
```