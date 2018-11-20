## Contents
- [Steps to setup](#steps-to-setup)
- [How to launch Bridge UI Application](#how-to-launch-bridge-ui-application)
- [How to use DApps for governance in your PoA network](#how-to-use-dapps-for-governance-in-your-poa-network)
- [How to call contract's method with MyEtherWallet](#how-to-call-contracts-method-with-myetherwallet)

## Setup Steps

0. Deploy infrastructure using https://github.com/poanetwork/deployment-terraform with at least 3 validator nodes and at least 2 bootnodes out of balancer, one of them should be used for blockscout later.

   Use the following terraform options to install latest parity binary.
   ```yaml
   PARITY_BIN_LOC: "https://releases.parity.io/v2.1.3/x86_64-unknown-linux-gnu/parity"
   PARITY_BIN_SHA256: "47b41e65e2b2622ddebc57a5742f024076d996e5578eef44c6454e8b59b8689a"
   ```

    After infrastructure is deployed, stop parity on all of the nodes and remove existing data directory, because you will have to make a different ceremony: `rm -rf parity_data/{cache,chains}`.

    On the bootnode for blockscout, add/replace the following sections in the `node.toml` file.
    ```toml
    [rpc]
    apis = ["web3","eth","net", "parity", "traces"]
    processing_threads = 2
    server_threads = 2
    cors=["all"]

    [footprint]
    tracing = "on"
    pruning = "archive"
    fat_db = "on"

    [websockets]
    #max_connections = 1000
    apis = ["web3","eth","net","parity", "pubsub", "traces"]
    ```

    Also, add the following section into the `/etc/nginx/conf.d/default.conf` file to enable websockets.
    ```
    location /ws {
      proxy_set_header Host localhost:8546;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Content-Type application/json;
      #add_header Access-Control-Allow-Origin "*";
      #add_header Access-Control-Allow-Headers "Origin, X-Requested-With, Content-Type, Accept";

      if ($request_method = 'OPTIONS') {
        add_header Access-Control-Allow-Headers "Origin, X-Requested-With, Content-Type, Accept";
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
        add_header Access-Control-Allow-Origin "*";
        add_header Access-Control-Max-Age 600;
        add_header Content-Type 'text/plain charset=UTF-8';
        add_header Content-Length 0;
        return 204;
      }
      proxy_pass http://localhost:8546;
      proxy_read_timeout 3600s;
      proxy_send_timeout 3600s;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
    }
    ```

    When configuring blockscout (see below), you need to assign a public domain name to this node (make sure 443 port is open), e.g. `https://blockscout-node-trace-ws.nowhere` and use it for blockscout configuration, along with `wss://blockscout-node-trace-ws.nowhere/ws` for web-sockets.

1. Make a `spec.json` like this: https://raw.githubusercontent.com/poanetwork/wiki/master/assets/configs/spec.json.

    The important parameters are:
    - `engine.authorityRound.params.blockReward` must be `0x0`
    - `engine.authorityRound.params.validators.multi.0.list` must contain the `Master of Ceremony` address
    - `params.networkID` must be ID of your network
    - `genesis.gasLimit` - change it if needed

2. `node.toml` for Parity node should be as follows: https://raw.githubusercontent.com/poanetwork/wiki/master/assets/configs/node.toml

    **Note**: this toml is only for a validator's node (including the `Master of Ceremony` node).

    - `parity.chain` must be a path to spec.json
    - `account.unlock` must contain the `Master of Ceremony` address
    - `mining.min_gas_price` is a min gas price in Wei
    - `mining.engine_signer` must contain the `Master of Ceremony` address
    - `mining.gas_floor_target` is a max block size in gas
    
3. Launch the `Master of Ceremony` node.

4. Deploy `Registrar` and `Certifier` contracts.

    - Download https://github.com/parity-contracts/name-registry repository locally on `Master of Ceremony` node.
    - Set `gasPrice` to `0` in `truffle-config.js`:

        ```diff
        diff --git a/truffle-config.js b/truffle-config.js
        index ee5a576..62681ac 100644
        --- a/truffle-config.js
        +++ b/truffle-config.js
        @@ -4,8 +4,9 @@ module.exports = {
           networks: {
             development: {
               host: "127.0.0.1",
        -      port: 7545,
        +      port: 8545,
               network_id: "*",
        +      gasPrice: "0"
             },
           },
         };
        ```
    - Unlock `Master of Ceremony` by uncommenting `unlock=[...]` line in `node.toml` and restarting Parity.
    - Deploy contracts:

        ```bash
        $ npm i
        $ node_modules/.bin/truffle migrate --reset --network development
        ```

5. Launch a bootnode with externally enabled RPC and with the same `spec.json` described above.

6. Temporary set zero fee in `Registrar` contract for registering addresses.
    - Call `Registrar.setFee(0)` using MoC key. [How to do that with MEW](#how-to-call-contracts-method-with-myetherwallet).

7. Add an address of `Certifier` contract to `Registrar`:
    - `Master of Ceremony` should firstly call `reserve` method with `_name = 0x6d3815e6a4f3c7fcec92b83d73dda2754a69c601f07723ec5a2274bd6e81e155` (`== keccak256("service_transaction_checker")`).
    - Then call `setAddress` method with `_name = 0x6d3815e6a4f3c7fcec92b83d73dda2754a69c601f07723ec5a2274bd6e81e155`, `_key = "A"`, `_value = 0xCERTIFIER_ADDRESS`.
    
8. Update `spec.json`:
    - Include an address of `Registrar` contract into `params` section of `spec.json`:
    
        ```json
          "name": "...",
          "engine": {
            ...
          },
          "params": {
            ...,
            "registrar": "0xREGISTRAR_ADDRESS"
          },
          ...
        ```
    - Restart Parity.
    
9. On this step validators and owners are generating keys for the bridge.
**Note**: it is important that `deployment account` for bridge and all `validator`s accounts have some coins on the foreign side of the network. Coins are required to deploy bridge contracts, initialize it, and then validators use coin to pay for txs on the foreign side. 

10. `Master of Ceremony` adds the addresses of bridge validators (`VALIDATORS`), the address of bridge deployment account (`DEPLOYMENT_ACCOUNT`), and HomeOwner's address into `Certifier` contract - call its `certify` method. [How to do that with MEW](#how-to-call-contracts-method-with-myetherwallet).

11. Deploy bridge contracts:

    - Clone the repo:
    
        ```bash
        $ git clone -b develop https://github.com/poanetwork/poa-bridge-contracts.git
        $ cd poa-bridge-contracts
        ```

    - Create `deploy/.env` file:

        ```
        BRIDGE_MODE=ERC_TO_NATIVE
        DEPLOYMENT_ACCOUNT_PRIVATE_KEY=91..fc
        DEPLOYMENT_GAS_LIMIT=4000000
        HOME_DEPLOYMENT_GAS_PRICE=0
        FOREIGN_DEPLOYMENT_GAS_PRICE=15000000000
        GET_RECEIPT_INTERVAL_IN_MILLISECONDS=3000

        HOME_RPC_URL=https://<public.rpc.url>
        HOME_OWNER_MULTISIG=<address of account which will be able to manage the bridge on Home>
        HOME_UPGRADEABLE_ADMIN_VALIDATORS=<address of account which will be able to manage the bridge on Home>
        HOME_UPGRADEABLE_ADMIN_BRIDGE=<address of account which will be able to manage the bridge on Home>
        HOME_DAILY_LIMIT=1000000000000000000000000
        HOME_MAX_AMOUNT_PER_TX=100000000000000000000000
        HOME_MIN_AMOUNT_PER_TX=5000000000000000
        HOME_REQUIRED_BLOCK_CONFIRMATIONS=1
        HOME_GAS_PRICE=0

        FOREIGN_RPC_URL=https://<url.to.mainnet>
        FOREIGN_OWNER_MULTISIG=<address of account which will be able to manage the bridge on Foreign>
        FOREIGN_UPGRADEABLE_ADMIN_VALIDATORS=<address of account which will be able to manage the bridge on Foreign>
        FOREIGN_UPGRADEABLE_ADMIN_BRIDGE=<address of account which will be able to manage the bridge on Foreign>
        FOREIGN_DAILY_LIMIT=0
        FOREIGN_MAX_AMOUNT_PER_TX=0
        FOREIGN_MIN_AMOUNT_PER_TX=0
        FOREIGN_REQUIRED_BLOCK_CONFIRMATIONS=8
        FOREIGN_GAS_PRICE=18000000000
        # Here is the address of DAI Stablecoin (https://etherscan.io/token/0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359)
        ERC20_TOKEN_ADDRESS=0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359

        REQUIRED_NUMBER_OF_VALIDATORS=1
        VALIDATORS=<address of validator>
        ```

    - Deploy contracts:

        ```bash
        $ npm i
        $ npm run compile
        $ cd deploy
        $ npm i
        $ node deploy.js
        ```

12. Deploy consensus contracts (on MoC node):

    - Clone the repo:

        ```bash
        $ git clone https://github.com/poanetwork/poa-network-consensus-contracts
        $ cd poa-network-consensus-contracts
        $ npm i
        ```

    - Set `gasPrice` to `0` in `truffle.js`:

        ```diff
        diff --git a/truffle.js b/truffle.js
        index d76a15e..8edbdaf 100644
        --- a/truffle.js
        +++ b/truffle.js
        @@ -25,6 +25,7 @@ module.exports = {
               host: "localhost",
               port: 8545,
               gas: 6400000,
        +      gasPrice: "0",
               network_id: "*" // Match any network id
             },
           },
        ```

    - Edit `contracts/RewardByBlock.sol`: set `blockRewardAmount` and `emissionFundsAmount` constants to `0`, set `bridgesAllowedLength` constant to `1`, set the address of bridge contract in `bridgesAllowed()` function:

        ```solidity
        // These values must be changed before deploy
        uint256 public constant blockRewardAmount = 0 ether; 
        uint256 public constant emissionFundsAmount = 0 ether;
        address public constant emissionFunds = 0x0000000000000000000000000000000000000000;
        uint256 public constant bridgesAllowedLength = 1;

        ...

        function bridgesAllowed() public pure returns(address[bridgesAllowedLength]) {
            // These values must be changed before deploy
            return([
                address(0xBRIDGE_CONTRACT_ADDRESS)
            ]);
        }
        ```

    - Deploy contracts:

        ```bash
        $ DEPLOY_POA=true SAVE_TO_FILE=true MASTER_OF_CEREMONY=0xMASTER_OF_CEREMONY ./node_modules/.bin/truffle migrate --reset --network sokol
        ```

13. Set the address of `RewardByBlock` contract in the bridge.

    - Edit `deploy/src/utils/setBlockReward.js` to add homeowner private key and its address:

        ```diff
        diff --git a/deploy/src/utils/setBlockReward.js b/deploy/src/utils/setBlockReward.js
        index 4709361..9ee2b9d 100644
        --- a/deploy/src/utils/setBlockReward.js
        +++ b/deploy/src/utils/setBlockReward.js
        @@ -3,13 +3,16 @@ const { privateKeyToAddress, sendRawTxHome } = require('../deploymentUtils')
         const HomeBridge = require('../../../build/contracts/HomeBridgeErcToNative.json')
         const env = require('../loadEnv')
 
        -const { BLOCK_REWARD_ADDRESS, DEPLOYMENT_ACCOUNT_PRIVATE_KEY, HOME_BRIDGE_ADDRESS } = env
        +const { BLOCK_REWARD_ADDRESS/*, DEPLOYMENT_ACCOUNT_PRIVATE_KEY*/, HOME_BRIDGE_ADDRESS } = env

        -const DEPLOYMENT_ACCOUNT_ADDRESS = privateKeyToAddress(DEPLOYMENT_ACCOUNT_PRIVATE_KEY)
        +//const DEPLOYMENT_ACCOUNT_ADDRESS = privateKeyToAddress(DEPLOYMENT_ACCOUNT_PRIVATE_KEY)
        +
        +const DEPLOYMENT_ACCOUNT_PRIVATE_KEY = "64 hex symbols"; // homeowner's private key
        +const DEPLOYMENT_ACCOUNT_ADDRESS = "0xHOME_OWNER"; // homeowner's address

         async function setBlockReward() {
           const homeNonce = await web3Home.eth.getTransactionCount(DEPLOYMENT_ACCOUNT_ADDRESS)
        -
        +  console.log('homeNonce = ', homeNonce);
           const homeBridge = new web3Home.eth.Contract(HomeBridge.abi, HOME_BRIDGE_ADDRESS)

           const setBlockRewardAddressData = await homeBridge.methods
        @@ -19,7 +22,7 @@ async function setBlockReward() {
           await sendRawTxHome({
             data: setBlockRewardAddressData,
             to: homeBridge.options.address,
        -    privateKey: deploymentPrivateKey,
        +    privateKey: new Buffer.from(DEPLOYMENT_ACCOUNT_PRIVATE_KEY, "hex"),
             url: HOME_RPC_URL,
             nonce: homeNonce
           })
        ```

    - Launch `deploy/src/utils/setBlockReward.js`:

        ```bash
        $ HOME_BRIDGE_ADDRESS=0xHOME_BRIDGE_CONTRACT_ADDRESS BLOCK_REWARD_ADDRESS=0xBLOCK_REWARD node deploy/src/utils/setBlockReward.js
        ```

14. Update `spec.json` to add the addresses of `PoaNetworkConsensus` and `RewardByBlock` contracts (making hard fork).

    - Add a number of hard fork's transition block and the address of `PoaNetworkConsensus` contract to `engine.authorityRound.params.validators.multi` section:

        **Note:** Change `1234` to your number of the future block.

        ```json
        "validators": {
          "multi": {
            "0": {
              "list": [
                "0xMASTER_OF_CEREMONY"
              ]
            },
            "1234": {
              "safeContract": "0xPOA_NETWORK_CONSENSUS_ADDRESS"
            }
          }
        }
        ```

    - Also add `blockRewardContractAddress` and `blockRewardContractTransition` params to `engine.authorityRound.params` section:

        **Note:** Change `1243` to your number of the future block.

        ```json
        "validators": {
          ...
        },
        "blockRewardContractAddress": "0xBLOCK_REWARD_ADDRESS",
        "blockRewardContractTransition": 1243
        ```
15. Restart Parity and wait until hard fork's block number is reached and `RewardByBlock` is activated.

16. Now, the current `spec.json` can be used on other network nodes (bootnode, explorer). Also update `spec.json` on the rpc bootnode launched earlier and reboot it.

17. On the node of `Master of Ceremony` create `three` initial keys for network's validators using the scripts from https://github.com/poanetwork/poa-scripts-moc/tree/core:

    - Change an address and ABI of `KeysManager` contract inside the root `config.json` file.

    - Set `gasPrice` to `0` in `generateInitialKey/utils/addInitialKey.js`:

        ```diff
        diff --git a/generateInitialKey/utils/addInitialKey.js b/generateInitialKey/utils/addInitialKey.js
        index 0dadf4d..0c6e02f 100644
        --- a/generateInitialKey/utils/addInitialKey.js
        +++ b/generateInitialKey/utils/addInitialKey.js
        @@ -28,8 +28,8 @@ function addInitialKey(contract, initialKey, MoC) {

         //sends tx to activate initial key
         function addInitialKeyTX(contract, initialKey, estimatedGas, MoC) {
        -    let opts = {from: MoC, gasLimit: estimatedGas}
        +    let opts = {from: MoC, gasLimit: estimatedGas, gasPrice: "0"}
             return contract.methods.initiateKeys(initialKey).send(opts);
         }
        ```

    - Comment out the code of sending a small amount of coins to initial keys in `generateInitialKey/utils/sendEtherToInitialKeyTX.js`:

        ```diff
        diff --git a/generateInitialKey/utils/sendEtherToInitialKeyTX.js b/generateInitialKey/utils/sendEtherToInitialKeyTX.js
        index 87ba634..1cb4392 100644
        --- a/generateInitialKey/utils/sendEtherToInitialKeyTX.js
        +++ b/generateInitialKey/utils/sendEtherToInitialKeyTX.js
        @@ -1,6 +1,8 @@
         //sends tx to transafer 0.1 eth from master of ceremony to initial key
         function sendEtherToInitialKeyTX(web3, initialKey, MoC) {
                return new Promise((resolve, reject) => {
        +                resolve();
        +/*
                        let BN = web3.utils.BN;
                        let ethToSend = web3.utils.toWei(new BN(100), "milliether");
                        console.log(`WEI to send to initial key: ${ethToSend}`)
        @@ -17,7 +19,8 @@ function sendEtherToInitialKeyTX(web3, initialKey, MoC) {
                        .on("error", (err) => {
                                reject(err);
                        });
        +*/
                })
         }
        ```

    - Launch `generateInitialKey/index.js`:

        ```bash
        $ cd generateInitialKey
        $ node index
        $ node index
        $ node index
        ```

        The generated keys (json keystores and their passwords) will be saved into `output` directory.

18. The `Master of Ceremony` adds initial keys into the `Certifier` contract so that each validator could complete a transaction for registering the primary keys (mining + voting + payout).

    Call `certify` method with `_who = 0xINITIAL_KEY_ADDRESS` for each initial key. [How to do that with MEW](#how-to-call-contracts-method-with-myetherwallet).

19. Swap each initial key to mining+voting+payout.

    This step can be performed by launching `Ceremony DApp` with or without forking of `poanetwork/poa-chain-spec` repo. To use `Ceremony DApp` with your fork of `poa-chain-spec` see [`How to use DApps for governance in your PoA network`](#how-to-use-dapps-for-governance-in-your-poa-network) section instead.

    - Clone `Ceremony DApp` repo:

        ```bash
        $ git clone https://github.com/poanetwork/poa-dapps-keys-generation
        $ cd poa-dapps-keys-generation
        ```

    - Make `src/addresses.js` use the address of your `KeysManager` contract:

        ```diff
        diff --git a/src/addresses.js b/src/addresses.js
        index 799909e..08c195e 100644
        --- a/src/addresses.js
        +++ b/src/addresses.js
        @@ -1,15 +1,15 @@
         import { constants } from "./constants";
         import helpers from "./helpers";
        -//const local = {
        -//    "KEYS_MANAGER_ADDRESS": "0x3ef32bb244016ad9af8c8f45398511e7e551b581"   
        -//}
        +const local = {
        +    "KEYS_MANAGER_ADDRESS": "0xKEYS_MANAGER"
        +}
 
         export default (web3Config) => {
             const branch = constants.NETWORKS[web3Config.netId].BRANCH;
             return new Promise((resolve, reject) => {
                 fetch(helpers.addressesURL(branch)).then((response) => { 
                     response.json().then((json) => {
        -                resolve({addresses: json, web3Config});
        +                resolve({addresses: local, web3Config});
                     })
                 }).catch(function(err) {
                     let addr = helpers.addressesURL(branch);
        ```

    - Make `src/helpers.js` use the ABI of your `KeysManager` contract:

        ```diff
        diff --git a/src/helpers.js b/src/helpers.js
        index 23b2399..af8ee58 100644
        --- a/src/helpers.js
        +++ b/src/helpers.js
        @@ -28,6 +28,7 @@ function ABIURL(branch, contract) {
         }
 
         function getABI(branch, contract) {
        +  if (contract == 'KeysManager') return [...ABI...];
           let addr = ABIURL(branch, contract);
           return fetch(addr).then(function(response) {
               return response.json();
        ```

    - Launch DApp. Validators should use it to swap their initial keys to mining+voting+payout keys.

    For testing purposes the script from https://github.com/poanetwork/deployment-terraform/tree/master/helper-scripts/gen-prod-keys can be used:
    
    - Edit `helper-scripts/gen-prod-keys/index.js` in the following manner:
    
        ```diff
        diff --git a/helper-scripts/gen-prod-keys/index.js b/helper-scripts/gen-prod-keys/index.js
        index 5266629..ed0802d 100644
        --- a/helper-scripts/gen-prod-keys/index.js
        +++ b/helper-scripts/gen-prod-keys/index.js
        @@ -16,7 +17,7 @@ const keysManagerABI = require('./KeysManager.abi.json');
         var keysManagerContract;
         var chainId;

        -const GASPRICE_GWEI = 2;
        +const GASPRICE_GWEI = 0;

         function loginf(...args) {
             console.log(new Date().toISOString(), ...args);
        @@ -68,11 +69,13 @@ function getInitialKey(address) {
         }
 
         function checkInitialKey(address, next) {
        -    keysManagerContract.methods.getInitialKey(`0x${address}`).call((err, result) => {
        +    keysManagerContract.methods.getInitialKeyStatus(`0x${address}`).call((err, result) => {
                 if (err) throw err;
                 return next(result.toString());
             });
        ```
    
    - Update [KeysManager.abi.json](https://github.com/poanetwork/deployment-terraform/blob/master/helper-scripts/gen-prod-keys/KeysManager.abi.json).

    - Put initial keys into `keystore` subdirectory.
    
    - Call the script for each key once per block:

        ```bash
        $ RPC_ENDPOINT=https://<rpc.endpoint> node index.js 0xKEYS_MANAGER_ADDRESS
        ```
        The primary keys (mining+voting+payout) will be saved into `production-keys` subdirectory grouped by initial key:

        ```
        production-keys/
        ├── validator-2ec2104bc1d45f9faa6d8218c7186222bb2388e5
        │   ├── initial_2ec2104bc1d45f9faa6d8218c7186222bb2388e5.json
        │   ├── initial_2ec2104bc1d45f9faa6d8218c7186222bb2388e5.key
        │   ├── mining_1272b1cea9c5214d6d5ab9152edc7a96f70b3111.json
        │   ├── mining_1272b1cea9c5214d6d5ab9152edc7a96f70b3111.key
        │   ├── payout_c1ae3c98189564f671649affcd777d5eefda2c2b.json
        │   ├── payout_c1ae3c98189564f671649affcd777d5eefda2c2b.key
        │   ├── voting_25d54934564b82be18a32e16be2b0bc6337164f1.json
        │   └── voting_25d54934564b82be18a32e16be2b0bc6337164f1.key
        └── validator-38dd91a11dbd81a6a177d94cfa391dfa771631c8
        ...
        ```

20. Save generated mining keys to `parity_data/keys/$NetworkName/`, change the password in `node.pwd`, and change the address in `node.toml` (use the mining key in `unlock = […]` and `engine_signer = "..."` lines).

21. Configure `poa-scripts-validator` directory on each validator node:

    - Set an address and ABI of `KeysManager` contract in the root [`config.json`](https://github.com/poanetwork/poa-scripts-validator/blob/88c38fbe41a74c1fbdadb6f3030eebb3d0991064/config.json#L9-L10) file.

    - Set zero gas price in `poa-scripts-validator/transferRewardToPayoutKey/transferRewardToPayoutKey.js`.

        Find [the line](https://github.com/poanetwork/poa-scripts-validator/blob/88c38fbe41a74c1fbdadb6f3030eebb3d0991064/transferRewardToPayoutKey/transferRewardToPayoutKey.js#L92)
        ```javascript
        var gasPrice = web3.utils.toWei(big('1'), 'gwei');
        ```
        and change it to
        ```javascript
        var gasPrice = web3.utils.toWei(big('0'), 'gwei');
        ```

22. Start network validators' nodes.

23. Remove initial keys, deployment account's address, and HomeOwner's address from `Certifier` contract calling its `revoke` method. [How to call contract's method with MEW](#how-to-call-contracts-method-with-myetherwallet).

24. Launch bridge nodes.

25. Call `setFee(1000000000000000000)` method of `Registrar` contract to restore previously zeroed fee.

26. For using `Blockscout` explorer follow this repo: https://github.com/poanetwork/blockscout-terraform


## How to launch Bridge UI Application

Please use the repo https://github.com/poanetwork/bridge-ui/tree/add-support-erc20-native to get `Bridge UI` up and running.

Example `.env` file:

```
REACT_APP_HOME_BRIDGE_ADDRESS=0x7301CFA0e1756B71869E93d4e4Dca5c7d0eb0AA6
REACT_APP_HOME_HTTP_PARITY_URL=https://dai.poa.network
REACT_APP_HOME_NETWORK_NAME='POA DAI Chain'
REACT_APP_HOME_NATIVE_NAME=DAI

REACT_APP_FOREIGN_BRIDGE_ADDRESS=0x4aa42145Aa6Ebf72e164C9bBC74fbD3788045016
REACT_APP_FOREIGN_HTTP_PARITY_URL=https://mainnet.infura.io/metamask
REACT_APP_FOREIGN_NETWORK_NAME='ETH Mainnet'

REACT_APP_HOME_EXPLORER_TX_TEMPLATE=https://blockscout.com/poa/dai/tx/%s
REACT_APP_HOME_EXPLORER_ADDRESS_TEMPLATE=https://blockscout.com/poa/dai/address/%s

REACT_APP_FOREIGN_EXPLORER_TX_TEMPLATE=https://blockscout.com/eth/mainnet/tx/%s
REACT_APP_FOREIGN_EXPLORER_ADDRESS_TEMPLATE=https://blockscout.com/eth/mainnet/address/%s

REACT_APP_HOME_GAS_PRICE_FALLBACK=1000000000
REACT_APP_HOME_GAS_PRICE_UPDATE_INTERVAL=900000

REACT_APP_FOREIGN_GAS_PRICE_ORACLE_URL=https://gasprice.poa.network/
REACT_APP_FOREIGN_GAS_PRICE_SPEED_TYPE=standard
REACT_APP_FOREIGN_GAS_PRICE_FALLBACK=18000000000
REACT_APP_FOREIGN_GAS_PRICE_UPDATE_INTERVAL=900000
```


## How to use DApps for governance in your PoA network

There are three DApps for governance:

- Ceremony DApp: https://github.com/poanetwork/poa-dapps-keys-generation
- Voting DApp: https://github.com/poanetwork/poa-dapps-voting
- Validators DApp: https://github.com/poanetwork/poa-dapps-validators

Each of these DApps contains `src/constants.js` script which defines a path to [poa-chain-spec](https://github.com/poanetwork/poa-chain-spec) repo containing the current addresses and ABIs of consensus contracts in the network (in the corresponding branches: `core` - for `Core` network, `sokol` - for `Sokol` network, `dai` - for `Dai` network).

In order to use DApp in your network you should perform the next steps:

1. Fork [poa-chain-spec](https://github.com/poanetwork/poa-chain-spec) repo and create the branch for your network.

    DApps use the following files and directories from `poa-chain-spec`:
    - `abis` (contains the ABIs of consensus contracts). Make sure you only have ABI in each `*.abi.json` file (not combined json obtained by solc compiler). [The example of the correct .abi.json file](https://github.com/poanetwork/poa-chain-spec/blob/1240457278bbb7157717b642dc0901084c829499/abis/BallotsStorage.abi.json);
    - `contracts.json` (contains the addresses of consensus contracts and the address of `Master of Ceremony`).

2. Edit `src/constants.js` changing the following things:
    - change `constants.organization` to the name of your organization on GitHub;
    - make `constants.NETWORKS` describe your network, e.g.:

        ```javascript
        constants.NETWORKS = {
          '1234': { // network ID
            NAME: 'NetworkName',
            RPC: 'https://<rpc.address>',  // only for Validators DApp
            BRANCH: 'branch',  // name of the branch in your poa-chain-spec repo
            TESTNET: true  // is it testnet or mainnet? Affects UI colors
          }
        }
        ```
        
        `constants.NETWORKS` can contain several networks.

3. Launch DApps on your domain names. To host DApps you can use `Netlify` (`GitHub` account is needed) or a similar platform. 


## How to call contract's method with MyEtherWallet

Some steps of this guide require to call some methods of `Registrar` and `Certifier` smart contracts. This section tells how to do that with MyEtherWallet.

**Note:** Ensure you firstly launched your RPC bootnode.

1. Open https://www.myetherwallet.com/ in Google Chrome.

2. Switch the current network in the right-upper corner to your node:

    - Select `Add Custom Network / Node`.
    
        <img src="https://user-images.githubusercontent.com/33550681/47136722-4ac6e200-d2bd-11e8-8e30-0032444f496d.png" width="300" />

    - Fill the form with info about your node:
    
        <img src="https://user-images.githubusercontent.com/33550681/47137817-64b5f400-d2c0-11e8-8f4e-b0ab07f00817.png" width="400" />
        
3. Set `Gas Price` to zero.
    
    - Open context menu for the `Gas Price` slider and choose `Inspect`:
        
        <img src="https://user-images.githubusercontent.com/33550681/47138167-56b4a300-d2c1-11e8-93de-94ba6ac5b6cf.png" width="300" />
            
    - Change the value of `min` attribute of `input` html tag to `0` as it's shown below:
        
        <img src="https://user-images.githubusercontent.com/33550681/47138335-c62a9280-d2c1-11e8-9f6f-4b765cba56b9.png" width="400" />
            
    - Close Chrome Developer Tools. Now, you can set zero gas price in the slider:
        
        <img src="https://user-images.githubusercontent.com/33550681/47138535-61bc0300-d2c2-11e8-9cc5-7d8be58c92b5.png" width="300" />

4. Go to `Contracts` tab:

    <img src="https://user-images.githubusercontent.com/33550681/47138741-e4dd5900-d2c2-11e8-8026-39a032192902.png" width="400" />
    
    On this step we need to know contract's address and ABI. We already know the address of a contract after its deployment. Contracts' ABIs can be retrieved from the `name-registry` repo:

    ABI of `Registrar` contract: https://raw.githubusercontent.com/parity-contracts/name-registry/master/abis/SimpleRegistry.json

    ABI of `Certifier` contract: https://raw.githubusercontent.com/parity-contracts/name-registry/master/abis/SimpleCertifier.json

5. Select contract's method and call it.

    Paste contract's address and ABI into the fields and click on `Access`. You will be able to select contract's method and call it using private key:
    
    <img src="https://user-images.githubusercontent.com/33550681/47139441-8618df00-d2c4-11e8-98a6-1ae2f5141965.png" width="300" />
