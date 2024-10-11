# Platform Architecture

## Overview

Sonr is a decentralized platform that allows users to create and manage their own decentralized identity.

## Blockchain (Sonr)

Sonr stores Decentralized Identifiers (DIDs) on its Cosmos-sdk based blockchain. The blockchain's role is to act as the
persistent pointer store for locations of User owned data.

## User Key Vault (Motr)

The Motr node is a service-worker which functions as a personal encrypted key-enclave for users stored on IPFS. They can be allocated and persisted on the
Sonr blockchain for Smart Wallet functionality.
