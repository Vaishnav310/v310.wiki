# MINIO
preparing
```
sudo apt update
```
```
sudo apt upgrade
```
```
sudo apt install -y golang-go
```
Download
```
go install github.com/minio/minio@latest
```
folder creating
```
sudo mkdir -p /s3data/minio
```
Permision assigning
```
sudo chown -R ecsadmin:ecsadmin /s3data/minio
chmod 750 /s3data/minio
```
```
export MINIO_ROOT_USER=minioadmin
export MINIO_ROOT_PASSWORD='@dm!nP@$$w0rd'
```
To check
```
env | grep MINIO_ROOT
minio server /s3data/minio --console-address ":9001"
```