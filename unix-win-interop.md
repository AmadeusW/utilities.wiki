**Junction** created on win with `mklink /J name target` works on unix and is capable of exposing outside world to the docker container. Contrast this with **symlink** created with `mklink /D name target`:

```
C:\tools> docker exec -it 8574a8446e1a3331ef3b5c696db56e59e97b5ef9c87691b3ffbe88968afab593 ls /data/junction
fileInsideTarget.txt
C:\tools> docker exec -it 8574a8446e1a3331ef3b5c696db56e59e97b5ef9c87691b3ffbe88968afab593 ls /data/symlink
/data/symlink
```
