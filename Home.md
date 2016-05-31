Welcome to the rancher-stack wiki!

Once the virtual machines are up do:

#heuvo

`docker-machine ssh huevo`

`sudo ros config set rancher.network.interfaces.eth1.address "192.168.99.7/24"`

`sudo ros config set rancher.network.interfaces.eth1.dhcp false`

`exit`

`docker-machine restart huevo`

`docker-machine regenerate-certs huevo`

#paco

`docker-machine ssh paco`

`sudo ros config set rancher.network.interfaces.eth1.address "192.168.99.10/24"`

`sudo ros config set rancher.network.interfaces.eth1.dhcp false`

`exit`

`docker-machine restart paco`

`docker-machine regenerate-certs paco`

#Install Rancher server

`docker-machine ssh paco`

`sudo docker run -d --restart=always -p 8080:8080 rancher/server`
