|	pool_stats	|	field name	|	ethermine (json)	|	nanopool	|	MPOS	|	Cryptonote-api	|
|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
|	hashrate	|	hr	|	.currentHashrate	|	.data.hashrate	|	.raw.personal.hashrate	|	.hash	|
|	(miner) reported hr 	|	reported_hr	|	.reportedHashrate	|	-	|	-	|	-	|
|	valid shares	|	valid_shares	|	.validShares	|		|	.personal.shares.valid	|	.validShares	|
|	invalid shares	|	valid_shares_dcoin	|	.invalidShares	|		|	.personal.shares.invalid	|	.invalidShares	|
|	stale shares	|	stale_shares	|	.staleShares	|		|	-	|	-	|
|	active workers	|	active_workers	|	.activeWorkers	|	count(.data.workers)	|	-	|	-	|
|	balance	|	balance	|	.unpaid	|	.data.balance	|	.balance.confirmed	|		|
|	unconfirmed balance	|	unconfirmed_balance	|	.unconfirmed	|	.data.unconfirmed_balance	|	.balance.unconfirmed	|		|
|	average hr (1h)	|	hr_avg_1h	|	-	|	.data.avghashrate.h1	|	-	|	-	|
|	average hr (3h)	|	hr_avg_3h	|	-	|	.data.avghashrate.h3	|	-	|	-	|
|	average hr (6h)	|	hr_avg_6h	|	-	|	.data.avghashrate.h6	|	-	|	-	|
|	average hr (12h)	|	hr_avg_12h	|	-	|	.data.avghashrate.h12	|	-	|	-	|
|	average hr (24h)	|	hr_avg_24h	|	.averageHashrate	|	.data.avghashrate.h24	|	-	|	-	|
|		|		|		|		|		|		|
												
												
|	worker_stats	|	field name	|	ethermine	|	nanopool	|	MPOS	|	Cryptonote-api	|
|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
|	worker	|	rig_id	|	.worker	|	.data.worker.id	|	.data.username	|	<API param>	|
|	hashrate	|	hr	|	.currentHashrate	|	.data.worker.hr	|	.data.hashrate	|	.hash	|
|	(miner) reported hr 	|	reported_hr	|	.reportedHashrate	|	-	|	-	|	-	|
|	valid shares	|	valid_shares	|	.validShares	|	-	|	-	|	.validShares	|
|	invalid shares	|	valid_shares_dcoin	|	.invalidShares	|	-	|	-	|	.invalidShares	|
|	stale shares	|	stale_shares	|	.staleShares	|	-	|	-	|	-	|
|	average hr (1h)	|	hr_avg_1h	|	-	|	.data.worker.avg_h1	|	-	|	-	|
|	average hr (3h)	|	hr_avg_3h	|	-	|	.data.worker.avg_h3	|	-	|	-	|
|	average hr (6h)	|	hr_avg_6h	|	-	|	.data.worker.avg_h6	|	-	|	-	|
|	average hr (12h)	|	hr_avg_12h	|	-	|	.data.worker.avg_h12	|	-	|	-	|
|	average hr (24h)	|	hr_avg_24h	|	.averageHashrate	|	.data.worker.avg_h24	|	-	|	-	|
|		|	-	|		|		|		|		|
												
|	pool_payments	|	field name	|	ethermine	|	nanopool	|	MPOS*	|	Cryptonote-api	|
|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|	-------------------------	|
|	amount	|	amount	|	.amount	|	.amount	|	.amount	|	.amount	|
|	transaction ID	|	txHash	|	.txHash	|	.txHash	|	-	|	.txHash	|
|	date	|	reported_hr	|	.paidOn	|	.date	|	.date	|	.ts	|
|		|		|		|		|		|		|
|		|		|		|		|		|		|