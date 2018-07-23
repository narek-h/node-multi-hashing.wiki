This is a guide to setup UNOMP with forked modules `merged-pooler` and `unomp-multi-hashing` which were modified to include `nrghash` support.

Note: For the setup we used pretty old version of node.js and some old npm packages. 
Most probably the codes can be refactored to work with newer packages but for now we keep using the packages which don't require fixes in original code.
 
##Install UNOMP 

Refer to [this section](https://github.com/UNOMP/unified-node-open-mining-portal#1-downloading--installing) for getting unomp. Make sure to use `node 0.10.25` as described in the page. 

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

## Replace the modules from our forks 
Just follow the steps below 
```bash
cd unomp
npm install
npm install bindings #in case missing
cd node_modules
rm -rf merged-pooler
git clone git@github.com:narek-h/node-merged-pool.git  merged-pooler
cd merged-pooler
git checkout develop
npm install 
cd node_modules
rm -rf  unomp-multi-hashing
git clone git@github.com:narek-h/node-multi-hashing.git unomp-multi-hashing
cd  unomp-multi-hashing 
git checkout develop
node-gyp configure
node-gyp build 
```

## Configs 
There are 3 config files needed 

###config.json
As described in [configuration section](https://github.com/UNOMP/unified-node-open-mining-portal#2-configuration) move `config_example.json` to `config.json`. 
Without any change, this config is supposed to work for your system. I prefer changing server port from 80 to a non privileged port (like 8008). 

###coins/energi.json
```
{
    "name": "Energi",
    "symbol": "NRG",
    "algorithm": "nrghash"
}
```

###pool_config/energi.json

Set 
`"address":` value can be retrieved by `energi-cli getaccountaddress label`,
`daemon` configs
(user/pass, port ֊ 19796 by default) to allow connecting to energid.

Set `"enabled"` to 'true' and coin to `"energi.json"`, `"auxes": []`, `"diff:"` can be set to 30, `"minimumPayment":` can be set to 0.1, also set correct `"rewardRecipients"` addresses.

For more info refer to the same [config section](https://github.com/UNOMP/unified-node-open-mining-portal#pool-config). 

## Run
1. Run `sudo service redis status` to make sure redist service is started (it shows green "active (running)" text), if no, then Run `sudo service redis start`
2. Run `energid`
3. Run unomp server with `node --harmony init.js`. Make sure it runs without error and got connected to the daemon
4. To run gpu miner with `./energiminer/energiminer -P stratum+tcp://<yourTransactionAddress>@<serverAddress>:3256 ` and append `-G` (for openCL) or `-U` (for CUDA)