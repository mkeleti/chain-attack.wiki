


## Structure

This project consists of Docker Containers orchestrated with a docker compose along with a website acting as a central interface for all controls. 

- 4  [geth](https://geth.ethereum.org/docs/) clients
- 4  [blockscout](https://blockscout.com/eth/mainnet/) clients
- 1  [Next.js Website](https://nextjs.org)

### Geth Client Containers

The Geth ([go-ethereum](https://github.com/ethereum/go-ethereum)) client is responsible for all the primary functions of the ethereum blockchain. 

These functions include, for example:

1. Validating [Blocks](https://ethereum.org/en/developers/docs/blocks/) in order to reach [Consensus](https://ethereum.org/en/developers/docs/consensus-mechanisms/#top)
2. [Executing](https://ethereum.org/en/developers/docs/evm/) Ethereum [Contracts](https://ethereum.org/en/developers/docs/smart-contracts/)
3. Acting as a [JSON RPC](https://ethereum.org/en/developers/docs/apis/json-rpc/) API Gateway
4. Signing & Sending [Transactions](https://ethereum.org/en/developers/docs/transactions/)

It consists of:

- *bootNode* - Boots up the chain
- *rpcNode* - Communicates with block scout and website, sends transactions
- *minerNode* - Validates blocks

### Blockscout

Luckily, there was a well polished frontend dashboard published on docker hub. Once configured and properly connected things worked perfectly.

Blockscout is loaded as an iframe on the central web page

It consists of:

- postgresql
- redis_db
- Blockscout
- Smart Contract Verifier

### Website

The UI library [Mantine.dev](https://mantine.dev) allows you to quickly craft clean websites.

Matterjs and animejs are the primary animation engines utilized for the front dashboard.

Behind that we will have the necessary api calls through dockerode and web3js to perform the attacks and provide events from the frontend.

### Figma Design

![figma1.png](https://github.com/mkeleti/docker-eth-attack/blob/master/docs/figma1.png)






