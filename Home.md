Welcome to the blockchain project!
(7 Minute Read)

## Table of Contents
1. [Sprints](Sprints) - Rough Roadmap of project.
2. [Getting Started](#Getting Started) - How to get started developing.
3. [How to contribute](How to Contribute) - If you are new to this project.


---


## Resources


### Blockchain

- [Ethereum Docs](https://ethereum.org/en/developers/docs/) - General Ethereum developer docs, useful for learning concepts
- [Geth Client Docs](https://geth.ethereum.org/docs/interface/command-line-options) - Main source of information regarding geth client
- [Geth RPC AP Docs](https://geth.ethereum.org/docs/rpc/server) -Subsection of Geth Docs dedicated to RPC API calls, used for interacting with geth remotely
- [Web3js Docs](https://docs.web3js.org) - Javascript Wrapper for API calls to Ethereum


### Docker

- [What is Docker?](https://docs.docker.com) - For those who are new to the concept of docker containers
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/) - All the specifications available for writing Dockerfiles, useful for containers
- [Docker-Compose Reference](https://docs.docker.com/compose/compose-file/) - All the specifications available for docker-compose useful for orchestrating multiple containers simultaneously
- [Dockerode](https://github.com/apocas/dockerode#readme) - API Wrapper for Docker Engine Api
- [Docker-Compose Reference](https://github.com/apocas/dockerode#readme) - All the specifications available for docker-compose useful for orchestrating multiple containers simultaneously
- [Ethereum StackExchange](https://ethereum.stackexchange.com)

### Frontend

- [Next.js](https://nextjs.org/docs/getting-started) - Explains how next.js works at a base level
- [Mantine.dev](https://mantine.dev) - Frontend Framework used in project
- [Matterjs](https://brm.io/matter-js/) - Matter.js docs
- [Animejs](https://animejs.com/documentation/#playPause) - Anime.js Animation docs


- - -


## Getting Started

Understanding the architectural choices behind this project.

### Structure

This project consists of Docker Containers orchestrated with a docker compose along with a website acting as a central interface for all controls. 

- 4  [geth](https://geth.ethereum.org/docs/) clients
- 4  [blockscout](https://blockscout.com/eth/mainnet/) clients
- 1  [Next.js Website](https://nextjs.org)

#### Geth Client Containers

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

#### Blockscout

Luckily, there was a well polished frontend dashboard published on docker hub. Once configured and properly connected things worked perfectly.

Blockscout is loaded as an iframe on the central web page

It consists of:

- postgresql
- redis_db
- Blockscout
- Smart Contract Verifier

#### Website

The UI library [Mantine.dev](https://mantine.dev) allows you to quickly craft clean websites.

Matterjs and animejs are the primary animation engines utilized for the front dashboard.

Behind that we will have the necessary api calls through dockerode and web3js to perform the attacks and provide events from the frontend.










