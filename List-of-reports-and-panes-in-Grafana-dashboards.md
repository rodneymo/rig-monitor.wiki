# Table Panels

## Generic
Farm overview 
* RIG_ID
* INSTALLED GPUS/ ACTIVE GPUS
* AVG HR / TARGET HR
* AVG HR DCOIN / TARGET HR DCOIN
* POWER USAGE / MAX POWER
* MINING TIME 

## GPU
Top-10 GPUs with highest temp
* RIG_ID
* GPU_ID
* GPU_TEMP

Top-10 GPUs with highest fan speed
* RIG_ID
* GPU_ID
* GPU_FAN

# Graphs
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

## Power
Power consumption per rig
* RIG_ID
* POWER USAGE

Power consumption (Total)
* SUM OF RIGS POWER USAGE

## Singlestat
ACTIVE GPUS
* SUM ACTIVE GPUS / SUM OF INSTALLED GPUS

TOTAL HR
* SUM OF HR (per coin)

TOTAL HR (%)
* SUM OF HR / TARGET HR (per coin) 

POWER USAGE
* SUM OF HPOWER USAGE / SUM OF MAX POWER