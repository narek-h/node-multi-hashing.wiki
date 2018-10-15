This is a guide to setup UNOMP with Energi support

Note: For the setup we used pretty old version of node.js and some old npm packages. 
Most probably the codes can be refactored to work with newer packages but for now we keep using the packages which don't require fixes in original code.

##Install Dependencies 
```
sudo apt-get install build-essential libssl-dev npm nodejs
curl https://raw.githubusercontent.com/creationix/nvm/v0.16.1/install.sh | sh
source ~/.profile
nvm install 0.10.25
nvm use 0.10.25
nvm alias default v0.10.25
```

Setup instructions in [upstream repo](https://github.com/UNOMP/unified-node-open-mining-portal#1-downloading--installing) for getting unomp. 

 ## Install Redis 
 You can use [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04)


## Install specific npm modules 
```
npm install -g node-gyp@2.0.0
```
If you get errors, do
```
npm config set strict-ssl false 
npm config set registry="http://registry.npmjs.org/" 
```

Replace `request` package
```
cd ~/.nvm/v0.10.25/lib/node_modules/node-gyp/node_modules
rm -rf request 
npm install request@2.51.0
```

## Clone UNOMP
```
git clone git@github.com:energicryptocurrency/unified-node-open-mining-portal.git unomp
cd unomp
npm install
```

## Configs 
There are 3 config files needed 

### config.json
As described in [configuration section](https://github.com/UNOMP/unified-node-open-mining-portal#2-configuration) move `config_example.json` to `config.json`. 
`config.json.example` is modified to contain Energi specific changes. 
Review and modify the needed sections. Particularly set  `"website" : {"stratumHost" : <yourHost>, "port" : 8080}`.
`"switching"` section is not used. 

### coins/energi.json
```
{
    "name": "Energi",
    "symbol": "NRG",
    "algorithm": "nrghash"
}
```

### pool_config/energi.json
Move `pool_configs/energi.json.example` to `pool_config/energi.json`. 

Set 
`"address":` value can be retrieved by `energi-cli getaccountaddress label`,
`daemon` configs
(user/pass, port ֊ 19796 by default) to allow connecting to energid.

For more info refer to the same [config section](https://github.com/UNOMP/unified-node-open-mining-portal#pool-config). 

## Run
### Prerequisites 
1. Redis service is running
   Run `sudo service redis status` to make sure redis service is started 
2. `energid` is running 

Run unomp server with `node --harmony init.js`. Make sure it runs without error and got connected to the daemon

## Create systemd script 
It's more convenient to use the pool as service. 
Create systemd script at location `/etc/systemd/system/pool.service`. 
A simple working script
```
[Unit]
Description=Mining Pool Service
After=basic.target

[Service]
Type=simple
User=root
WorkingDirectory=/home/<yourUser>/unomp
ExecStart= /home/<yourUser>/.nvm/v0.10.25/bin/node --harmony init.js
Restart=on-failure # or always, on-abort, etc

[Install]
WantedBy=multi-user.target

```
Then run the service with 
```
sudo systemctl start pool
```