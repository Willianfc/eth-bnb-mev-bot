# 🔧 Guia de Configuração para BNB Chain

## 📋 Variáveis Obrigatórias no .env

### 1️⃣ **PRIVATE_KEY** (OBRIGATÓRIO)
```env
PRIVATE_KEY=sua_chave_privada_aqui
```
- **O que é**: Chave privada da sua carteira MetaMask/Trust Wallet
- **Como obter**: 
  - MetaMask: Configurações → Segurança e Privacidade → Revelar Chave Privada
  - Trust Wallet: Configurações → Carteiras → ... → Mostrar Chave Privada
- **⚠️ IMPORTANTE**: NUNCA compartilhe sua chave privada!

### 2️⃣ **BNB_RPC_URL** (OBRIGATÓRIO)
```env
BNB_RPC_URL=https://bsc-dataseed.binance.org/
```

**Opções Gratuitas:**
- `https://bsc-dataseed.binance.org/`
- `https://bsc-dataseed1.defibit.io/`
- `https://bsc-dataseed1.ninicoin.io/`

**Opções Pagas (Recomendado para produção):**
- **Alchemy**: https://bnb-mainnet.g.alchemy.com/v2/YOUR-API-KEY
  - Cadastro: https://www.alchemy.com/
  - Plano gratuito: 300M unidades de computação/mês
  
- **QuickNode**: https://YOUR-ENDPOINT.bnb.quiknode.pro/YOUR-API-KEY/
  - Cadastro: https://www.quicknode.com/
  - Plano gratuito disponível
  
- **Ankr**: https://rpc.ankr.com/bsc/YOUR-API-KEY
  - Cadastro: https://www.ankr.com/

### 3️⃣ **CHAIN** (OBRIGATÓRIO)
```env
CHAIN=bnb
```
- **Valor**: `bnb` (para BNB Chain)
- Não altere este valor se quiser rodar na BNB Chain

## 📋 Variáveis Opcionais (mas Recomendadas)

### 4️⃣ **BNB_WSS_URL** (Recomendado)
```env
BNB_WSS_URL=wss://bsc-ws-node.nariox.org:443
```
- **O que é**: WebSocket para monitoramento em tempo real
- **Benefício**: Detecção mais rápida de oportunidades
- **Opções**:
  - `wss://bsc-ws-node.nariox.org:443`
  - Se usar Alchemy/QuickNode, eles fornecem WSS também

### 5️⃣ **TELEGRAM_BOT_TOKEN** e **TELEGRAM_CHAT_ID** (Opcional)
```env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
TELEGRAM_CHAT_ID=123456789
```
- **Como obter**:
  1. Abra o Telegram e procure por `@BotFather`
  2. Envie `/newbot` e siga as instruções
  3. Copie o token fornecido
  4. Para obter o CHAT_ID, procure por `@userinfobot` e envie `/start`

### 6️⃣ **ARBITRAGE_CONTRACT_ADDRESS** (Será preenchido após deploy)
```env
ARBITRAGE_CONTRACT_ADDRESS=
```
- Deixe vazio inicialmente
- Após fazer o deploy do contrato, cole o endereço aqui

## 🚀 Passos para Configurar

### Passo 1: Copiar o arquivo .env
O arquivo `.env` já foi criado com valores padrão para BNB Chain.

### Passo 2: Editar variáveis obrigatórias
Abra o arquivo `.env` e configure:

```env
# OBRIGATÓRIO: Sua chave privada
PRIVATE_KEY=0x1234567890abcdef...

# OBRIGATÓRIO: Endereço da carteira (opcional, será derivado)
WALLET_ADDRESS=0xYourWalletAddress...

# RECOMENDADO: URL RPC (já configurado com valor padrão)
BNB_RPC_URL=https://bsc-dataseed.binance.org/
```

### Passo 3: Verificar saldo
Certifique-se de ter BNB na sua carteira para:
- ✅ Pagar taxas de gas (mínimo 0.1 BNB recomendado)
- ✅ Deploy do contrato (~0.05 BNB)
- ✅ Executar trades (opcional se usar flashloan)

### Passo 4: Configurar parâmetros do bot
Ajuste conforme necessário:

```env
# Lucro mínimo para executar (1% = 0.01)
MIN_PROFIT_THRESHOLD=0.01

# Gas máximo (BNB Chain é barato, 5 Gwei é suficiente)
MAX_GAS_PRICE=5

# Slippage tolerado
SLIPPAGE_TOLERANCE=0.5

# Tamanho máximo de trade em BNB
MAX_TRADE_SIZE=10
```

## 🔍 Verificar Configuração

Execute o script de verificação:
```bash
npm run check-setup
```

## 📊 Configuração de Flashloan

Para usar flashloans na BNB Chain, você precisa configurar um provedor:

```env
BNB_FLASHLOAN_PROVIDER=ENDEREÇO_DO_PROVEDOR
BNB_FLASHLOAN_PROVIDER_NAME=PancakeSwap
BNB_FLASHLOAN_FEE=0.0009
```

**Provedores comuns na BNB Chain:**
- PancakeSwap V3
- DODO V2
- Outros protocolos DeFi

⚠️ **Nota**: Você precisará pesquisar e configurar o endereço correto do provedor de flashloan.

## 🌐 Testnet vs Mainnet

### Para usar Testnet (recomendado para testes):
```env
NETWORK=testnet
CHAIN_ID=97
BNB_TESTNET_RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545/
```

### Para usar Mainnet (produção):
```env
NETWORK=mainnet
CHAIN_ID=56
BNB_RPC_URL=https://bsc-dataseed.binance.org/
```

## ⚠️ Segurança

1. **NUNCA** compartilhe seu arquivo `.env`
2. **NUNCA** faça commit do `.env` no Git (já está no .gitignore)
3. Use uma carteira separada para o bot
4. Comece com valores pequenos
5. Teste primeiro na testnet

## 📞 Suporte

Se tiver dúvidas sobre a configuração, consulte:
- `README.md` - Documentação completa
- `MULTI_CHAIN_SETUP.md` - Guia de configuração multi-chain
- `QUICKSTART.md` - Guia de início rápido

## ✅ Checklist Final

Antes de iniciar o bot, verifique:

- [ ] Arquivo `.env` criado e configurado
- [ ] `PRIVATE_KEY` configurada
- [ ] `CHAIN=bnb` definido
- [ ] `BNB_RPC_URL` configurado
- [ ] Saldo de BNB na carteira (mínimo 0.1 BNB)
- [ ] Dependências instaladas (`npm install`)
- [ ] Contrato deployado (se necessário)
- [ ] Configuração testada (`npm run check-setup`)

Pronto! Agora você pode executar: `npm start`
