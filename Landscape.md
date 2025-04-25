
# Landscape Client install
```
sudo apt install landscape-client
```
```
sudo landscape-config --computer-title "My Web Server" --account-name standalone  --url https://192.168.65.165/message-system --ping-url http://192.168.65.165/ping
```
```
scp bluser@192.168.65.165:/etc/ssl/certs/landscape_server_ca.crt .
```
```
sudo chown root:root landscape_server_ca.crt
```
```
sudo mv landscape_server_ca.crt /etc/landscape/
```
```
sudo nano /etc/landscape/client.conf
```
`in that file paste this at last`
```
include_manager_plugins = ScriptExecution
script_users = root,landscape,nobody
ssl_public_key = /etc/landscape/landscape_server_ca.crt
```