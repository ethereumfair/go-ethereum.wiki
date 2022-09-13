## Step 1
### Running geth until the eth2.0 fork point, you can exit the geth.
compile or download geth<br/>
copy geth file into a new directory which will store the chain data<br/>
./geth --datadir=data console<br/>
wait to sync chaindata, several hours ...<br/>
type exit command in the geth console<br/>
## Step 2
### Rerun the geth like this:
 geth --networkid 666
### Now you start the ethereum fair mainnet.