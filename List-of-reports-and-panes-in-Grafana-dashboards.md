# Table Panels

## Overview

Farm overview 
* RIG_ID
* INSTALLED GPUS/ ACTIVE GPUS
* AVG HR / TARGET HR
* AVG HR DCOIN / TARGET HR DCOIN
* POWER USAGE / MAX POWER
* MINING TIME 

Top-10 GPUs with highest temp
* RIG_ID
* GPU_ID
* GPU_TEMP

Top-10 GPUs with highest fan speed
* RIG_ID
* GPU_ID
* GPU_FAN

# Graphs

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
TOTAL 
TOTAL HR (%)
POWER USAGE