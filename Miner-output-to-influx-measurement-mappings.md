**miner_system**

|	miner_system	|	field name	|	claymore (html)	|	ewbf	|	sgmier (json)	|
|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
|	hashrate	|	hr	|	ETH - Total Speed	|		|	.summary[0].SUMMARY[0]."MHS 5s"	|
|	hashrate (dcoin)*	|	hr_dcoin	|	<dcoin> - Total Speed	|	-	|	-	|
|	valid shares	|	valid_shares	|	Total Shares	|		|	.summary[0].SUMMARY[0].Accepted	|
|	valid shares (dcoin)	|	valid_shares_dcoin	|	Total Shares	|	-	|	-	|
|	stale shares	|	stale_shares	|	-	|		|	.summary[0].SUMMARY[0].Stale	|
|	stale shares (dcoin)	|	stale_shares_dcoin	|	-	|	-	|	-	|
|	invalid shares	|	inc_shares	|	(sum all GPU) Incorrect ETH shares  	|		|	.summary[0].SUMMARY[0].Rejected	|
|	invalid shares (dcoin)	|	inc_shares_dcoin	|	-	|	-	|	-	|
|	rejected shares	|	rej_shares	|	Rejected:	|		|	-	|
|	rejected shares (dcoin)	|	rej_shares_dcoin	|	Rejected:	|	-	|	-	|
|	hardware errors	|	hw_errors	|	-	|	-	|	.summary[0].SUMMARY[0]."Hardware Errors"	|
|	mining time	|	mining_time	|	Mining Time	|		|	.summary[0].SUMMARY[0].Elapsed	|

**miner_gpu**

miner_gpu	|	field name	|	claymore	|	ewbf	|	sgmier	|
-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
gpu hashrate	|	gpu_hr	|	ETH: GPU0 XXX.XXX Mh/s	|		|	.devs[0].DEVS[]."MHS 5s"	|
gpu hashrate (dcoin)*	|	gpu_hr_dcoin	|	<dcoin>: GPU0 XX.XXX Mh/s 	|	-	|	-	|
gpu valid shares	|	gpu_valid_shares	|	Total Shares: XXX (YYYY+ZZZZ+…)	|		|	.devs[0].DEVS[].Accepted	|
gpu valid shares (dcoin)	|	gpu_valid_shares_dcoin	|	Total Shares: XXX (YYYY+ZZZZ+…)	|	-	|	-	|
gpu stale shares	|	gpu_stale_shares	|	-	|		|	.devs[0].DEVS[].Stale	|
gpu stale shares (dcoin)	|	gpu_stale_shares_dcoin	|	-	|	-	|	-	|
gpu invalid shares	|	gpu_inc_shares	|	Incorrect ETH shares  	|		|	.devs[0].DEVS[].Rejected	|
gpu invalid shares (dcoin)	|	gpu_inc_shares_dcoin	|	-	|	-	|	-	|
gpu rejected shares	|	gpu_rej_shares	|	-	|		|	?	|
gpu rejected shares (dcoin)	|	gpu_rej_shares_dcoin	|	-	|	-	|	-	|
gpu hardware errors	|	gpu_hw_errors	|	-	|	-	|	.devs[0].DEVS[]."Temperature"	|
gpu temperature	|	gpu_temp	|	GPU X t=	|		|	.devs[0].DEVS[]."Temperature"	|
gpu fan speed	|	gpu_fan	|	GPU X fan=	|		|	.devs[0].DEVS[]."Fan Percent"	|