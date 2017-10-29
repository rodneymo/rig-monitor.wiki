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