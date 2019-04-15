## RStudio Server
### Install and run RStudio server on Debian/Ubuntu
```
$ sudo apt-get install r-base
$ sudo apt-get install gdebi-core
$ wget https://download2.rstudio.org/rstudio-server-0.99.486-amd64.deb
$ sudo gdebi rstudio-server-0.99.486-amd64.deb
```
Open your browser and go to url `http://<your_server_ip>:8787` then you should be at the RStudio login.

### Start/Stop/Restart your RStudio server
```
$ sudo rstudio-server stop
$ sudo rstudio-server start
$ sudo rstudio-server restart
```