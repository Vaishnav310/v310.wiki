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