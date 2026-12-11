# ETH/BNB MEV Arbitrage Bot

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-williandev-ff5f5f?logo=ko-fi)](https://ko-fi.com/williandev)

**English** | [Português](#ethbnb-mev-arbitrage-bot-1)

A Node.js + Solidity (Hardhat) project for monitoring DEX arbitrage opportunities on **Ethereum and BNB Chain**, with a flashloan arbitrage contract skeleton. Configurable via `.env`, with optional Telegram alerts.

> ⚠️ **Disclaimer**: experimental code, provided for educational purposes. Real MEV/arbitrage trading involves substantial risk of loss — including gas costs on failed transactions. Never use your main wallet.

## Features

- Multi-DEX arbitrage monitoring (Uniswap/SushiSwap on Ethereum; PancakeSwap/Biswap/ApeSwap on BNB Chain)
- Solidity `FlashloanArbitrage.sol` contract (Hardhat workspace)
- WebSocket provider support for near-real-time monitoring
- Telegram alerts (optional)
- Configurable per-chain settings via `.env`

## Stack

- **Node.js 16+**, ethers.js v5, web3.js
- **Hardhat** + Solidity 0.8.x - smart contract development
- **telegraf** - Telegram bot integration
- **winston** - logging
- **dotenv** - configuration

## Quick start

```bash
npm install
cp .env.example .env   # fill in your values
npm run check-setup    # validates configuration
npm start              # runs the bot (src/index.js)
```

Contract development:

```bash
npm run compile        # hardhat compile
npm run deploy         # deploy flashloan contract (scripts/deploy.js)
```

## Configuration

Copy `.env.example` to `.env`. Main variables:

| Variable | Where to get |
|---|---|
| `BNB_RPC_URL` / `RPC_URL` | [Alchemy](https://www.alchemy.com/), [Infura](https://www.infura.io/) or public RPCs (e.g. `https://bsc-dataseed.binance.org/`) |
| `BNB_WSS_URL` | WebSocket endpoint from your RPC provider |
| `PRIVATE_KEY` / `WALLET_ADDRESS` | Your own wallet — use a **disposable** one, never your main wallet |
| `ARBITRAGE_CONTRACT_ADDRESS` | Filled after deploying the contract |
| `TELEGRAM_BOT_TOKEN` | Create a bot with [@BotFather](https://t.me/BotFather) on Telegram |
| `TELEGRAM_CHAT_ID` | Get it with [@userinfobot](https://t.me/userinfobot) |

## Project structure

```text
ethereum-bnb-mev-bot/
├── src/
│   ├── index.js          # entry point
│   ├── bot/              # ArbitrageBot logic
│   ├── config/           # chain/network config loader
│   ├── services/         # monitoring / execution services
│   ├── abis/             # contract ABIs
│   └── utils/            # logger, helpers
├── contracts/
│   ├── FlashloanArbitrage.sol
│   └── interfaces/
├── scripts/              # deploy.js, check-setup.js
├── config/  docs/  examples/
└── hardhat.config.js
```

## Known limitations

- The flashloan contract is a **skeleton** — deploying a profitable, production-grade MEV setup requires further work (DEX-specific calldata, gas optimization, mempool strategy).
- Mempool monitoring is disabled by default (`ENABLE_MEMPOOL_MONITORING=false`).
- Arbitrage on public mempools is highly competitive; expect most opportunities to be taken by established searchers.

## ☕ Support this project

This project is open-source and free. If it helped you, consider supporting —
it keeps development going and new bots coming.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/williandev)

**Crypto donations**

| Coin | Address |
|------|---------|
| Solana (SOL) | `G72iZdL88jHPgU3N2nPACVea9vrXJnMPBEwFp7MKg1S3` |
| Ethereum (ETH) | `0x9B61b863a3B88feCb98F7530e6Caf7D620a35E6f` |
| Bitcoin (BTC) | `bc1qc7ds7jtypuc9tu09x8txvx5pfxaap8qtae7at7` |

**Contact:** willianfcamara.dev@gmail.com

---

# ETH/BNB MEV Arbitrage Bot

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-williandev-ff5f5f?logo=ko-fi)](https://ko-fi.com/williandev)

Projeto em Node.js + Solidity (Hardhat) para monitorar oportunidades de arbitragem entre DEXs nas redes **Ethereum e BNB Chain**, com esqueleto de contrato de arbitragem via flashloan. Configurável via `.env`, com alertas opcionais no Telegram.

> ⚠️ **Aviso**: código experimental, fornecido para fins educacionais. Trading de MEV/arbitragem real envolve risco substancial de perda — incluindo custos de gas em transações falhas. Nunca use sua carteira principal.

## Funcionalidades

- Monitoramento de arbitragem multi-DEX (Uniswap/SushiSwap na Ethereum; PancakeSwap/Biswap/ApeSwap na BNB Chain)
- Contrato Solidity `FlashloanArbitrage.sol` (workspace Hardhat)
- Suporte a provider WebSocket para monitoramento quase em tempo real
- Alertas no Telegram (opcional)
- Configuração por chain via `.env`

## Stack

- **Node.js 16+**, ethers.js v5, web3.js
- **Hardhat** + Solidity 0.8.x — desenvolvimento de contratos
- **telegraf** — integração com bot do Telegram
- **winston** — logging
- **dotenv** — configuração

## Como rodar

```bash
npm install
cp .env.example .env   # preencha os valores
npm run check-setup    # valida a configuração
npm start              # roda o bot (src/index.js)
```

Desenvolvimento do contrato:

```bash
npm run compile        # hardhat compile
npm run deploy         # deploy do contrato flashloan (scripts/deploy.js)
```

## Configuração

Copie `.env.example` para `.env`. Variáveis principais:

| Variável | Onde obter |
|---|---|
| `BNB_RPC_URL` / `RPC_URL` | [Alchemy](https://www.alchemy.com/), [Infura](https://www.infura.io/) ou RPCs públicos (ex.: `https://bsc-dataseed.binance.org/`) |
| `BNB_WSS_URL` | Endpoint WebSocket do seu provedor RPC |
| `PRIVATE_KEY` / `WALLET_ADDRESS` | Sua própria wallet — use uma **descartável**, nunca a principal |
| `ARBITRAGE_CONTRACT_ADDRESS` | Preenchido após o deploy do contrato |
| `TELEGRAM_BOT_TOKEN` | Crie um bot com [@BotFather](https://t.me/BotFather) no Telegram |
| `TELEGRAM_CHAT_ID` | Obtenha com [@userinfobot](https://t.me/userinfobot) |

## Estrutura do projeto

```text
ethereum-bnb-mev-bot/
├── src/
│   ├── index.js          # ponto de entrada
│   ├── bot/              # lógica do ArbitrageBot
│   ├── config/           # loader de config de chain/rede
│   ├── services/         # serviços de monitoramento/execução
│   ├── abis/             # ABIs de contratos
│   └── utils/            # logger, helpers
├── contracts/
│   ├── FlashloanArbitrage.sol
│   └── interfaces/
├── scripts/              # deploy.js, check-setup.js
├── config/  docs/  examples/
└── hardhat.config.js
```

## Limitações conhecidas

- O contrato de flashloan é um **esqueleto** — um setup MEV lucrativo e pronto para produção exige trabalho adicional (calldata específico por DEX, otimização de gas, estratégia de mempool).
- Monitoramento de mempool vem desabilitado por padrão (`ENABLE_MEMPOOL_MONITORING=false`).
- Arbitragem em mempools públicos é extremamente competitiva; espere que a maioria das oportunidades seja capturada por searchers estabelecidos.

## ☕ Apoie o projeto

Este projeto é open-source e gratuito. Se ele te ajudou, considere apoiar —
ajuda a manter o desenvolvimento e novos bots chegando.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/williandev)

**Doações em cripto**

| Moeda | Endereço |
|-------|----------|
| Solana (SOL) | `G72iZdL88jHPgU3N2nPACVea9vrXJnMPBEwFp7MKg1S3` |
| Ethereum (ETH) | `0x9B61b863a3B88feCb98F7530e6Caf7D620a35E6f` |
| Bitcoin (BTC) | `bc1qc7ds7jtypuc9tu09x8txvx5pfxaap8qtae7at7` |

**Contato:** willianfcamara.dev@gmail.com
