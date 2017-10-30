**miner_system**

||	miner_system	|	field name	|	claymore (html)	|	ewbf	|	sgmier (json)	|
|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
|	hashrate	|	hr	|	ETH - Total Speed	|	sum of all GPU speed_sps	|	.summary[0].SUMMARY[0]."MHS 5s"	|
|	hashrate (dcoin)*	|	hr_dcoin	|	<dcoin> - Total Speed	|	-	|	-	|
|	valid shares	|	valid_shares	|	Total Shares	|	sum of all GPU accepted_shares	|	.summary[0].SUMMARY[0].Accepted	|
|	valid shares (dcoin)	|	valid_shares_dcoin	|	Total Shares	|	-	|	-	|
|	stale shares	|	stale_shares	|	-	|	-	|	.summary[0].SUMMARY[0].Stale	|
|	stale shares (dcoin)	|	stale_shares_dcoin	|	-	|	-	|	-	|
|	invalid shares	|	inc_shares	|	(sum all GPU) Incorrect and Rejected  shares  	|	sum of all GPU rejected_shares	|	.summary[0].SUMMARY[0].Rejected	|
|	invalid shares (dcoin)	|	inc_shares_dcoin	|	-	|	-	|	-	|
|	hardware errors	|	hw_errors	|	-	|	-	|	.summary[0].SUMMARY[0]."Hardware Errors"	|
|	mining time	|	mining_time	|	Mining Time	|	.start_time	|	.summary[0].SUMMARY[0].Elapsed	|
|	power_usage	|	-	|	-	|	sum of all GPU power_usage	|	-	|

**miner_gpu**

|	miner_gpu	|	field name	|	claymore	|	ewbf	|	sgmier	|
|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
|	gpu hashrate	|	gpu_hr	|	ETH: GPU0 XXX.XXX Mh/s	|	.result[].speed_sps	|	.devs[0].DEVS[]."MHS 5s"	|
|	gpu hashrate (dcoin)*	|	gpu_hr_dcoin	|	<dcoin>: GPU0 XX.XXX Mh/s 	|	-	|	-	|
|	gpu valid shares	|	gpu_valid_shares	|	Total Shares: XXX (YYYY+ZZZZ+…)	|	.result[].accepted_shares	|	.devs[0].DEVS[].Accepted	|
|	gpu valid shares (dcoin)	|	gpu_valid_shares_dcoin	|	Total Shares: XXX (YYYY+ZZZZ+…)	|	-	|	-	|
|	gpu stale shares	|	gpu_stale_shares	|	-	|	-	|	.devs[0].DEVS[].Stale	|
|	gpu stale shares (dcoin)	|	gpu_stale_shares_dcoin	|	-	|	-	|	-	|
|	gpu invalid shares	|	gpu_inc_shares	|	Incorrect ETH shares  	|	.result[].rejected_shares	|	.devs[0].DEVS[].Rejected	|
|	gpu invalid shares (dcoin)	|	gpu_inc_shares_dcoin	|	-	|	-	|	-	|
|	gpu hardware errors	|	gpu_hw_errors	|	-	|	-	|	.devs[0].DEVS[]."Hardware Errors"	|
|	gpu temperature	|	gpu_temp	|	GPU X t=	|	.result[].temperature	|	.devs[0].DEVS[]."Temperature"	|
|	gpu fan speed	|	gpu_fan	|	GPU X fan=	|	-	|	.devs[0].DEVS[]."Fan Percent"	|
|	gpu power usage	|	gpu_power	|	-	|	.result[].gpu_power_usage	|	-	|