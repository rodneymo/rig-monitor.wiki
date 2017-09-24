# Farm

## Generic 
ACTIVE GPUS (singlestat)
* SUM ACTIVE GPUS / SUM OF INSTALLED GPUS

TOTAL HR (singlestat)
* SUM OF HR (per coin)

TOTAL HR (%) (singlestat)
* SUM OF HR / TARGET HR (per coin) 

POWER USAGE (singlestat)
* SUM OF HPOWER USAGE / SUM OF MAX POWER

## Environment/data center
Power consumption graph per rig
* RIG_ID
* POWER USAGE

Power consumption graph (Total)
* SUM OF RIGS POWER USAGE

# Miner
## RIG
Farm overview (table) 
* RIG_ID
* INSTALLED GPUS/ ACTIVE GPUS
* AVG HR / TARGET HR
* AVG HR DCOIN / TARGET HR DCOIN
* POWER USAGE / MAX POWER
* MINING TIME 

## GPU (table)
Top-10 GPUs with highest temp
* RIG_ID
* GPU_ID
* GPU_TEMP

Top-10 GPUs with highest fan speed (table)
* RIG_ID
* GPU_ID
* GPU_FAN

## HASHRATE
History graph with total HR, aggregated per coin ( irrespective of miner)
* RIG_ID
* TOTAL HR

History graph with total HR per rig
* RIG_ID
* TOTAL HR
* TOTAL HR DCOIN (if applicable)

## Shares
History graph showing total shares per rig
* RIG_ID
* TOTAL_VALID_SHARES
* TOTAL_STALE_SHARES
* TOTAL_INVALID_SHARES

History graph showing GPUs w/ bad shares
* RIG_ID/GPU_ID
* GPU_VALID_SHARES
* GPU_STALE_SHARES
* GPU_INVALID_SHARES

Bar graph showing GPUs w/ bad shares
* RIG_ID/GPU_ID
* GPU_INVALID_SHARES/(GPU_INVALID_SHARES+GPU_VALID_SHARES+GPU_STALE_SHARES)

# Market and profitability

Coinmarket graph
* CRYTPO SYMBOL
* BTC VALUE
* QUOTE CURRENCY VALUE
* VOLUME
* MARKET CAP

Profitability
* CRYTPO SYMBOL
* BTC VALUE
* QUOTE CURRENCY VALUE
* POWER COSTS (KWH) (HIDDEN)
* LAST 24 SHARES
* COINS PER SHARE
* 24 HR PROFITABILITY IN COIN (LAST 24 SHARES * COINS PER SHARE - POWER COSTS * 24)
* 24 HR PROFITABILITY IN BTC (LAST 24 SHARES * COINS PER SHARE * BTC VALUE - POWER COSTS * 24)
* 24 HR PROFITABILITY IN QUOTE CURRENCY (LAST 24 SHARES * COINS PER SHARE * QUOTE_CURRENCY_VALUE - POWER COSTS * 24)

# Pools

## Ethermine

Ethermine hashrate
* reportedHashrate
* currentHashrate
* averageHashrate

Ethermine shares
* validShares
* invalidShares
* staleShares=\(.staleShares)

Ethermine workers
* activeWorkers

Ethermine balance (table)
* unpaid
* unconfirmed

Ethermine revenue graph
* coinsPerMin
* usdPerMin (or other currency. That will require data correlation with coinmarket)
* btcPerMin

Ethermine payments graph
* amount

## Nanopool

## MPOS-based pools