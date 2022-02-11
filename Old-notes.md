Some old notes from when I was trying to add Luivatra's ETH/USD pool to EW.
Was basically trying to find active oracles (by looking for their tokens).
Decided to keep this for after EW v2 in the end.

---

Find all oracle address hashes
```
select additional_registers #>> '{R4,renderedValue}'
from node_outputs nos
where nos.address = <datapoint-address>
group by 1
order by 1;
```

Convert to plain text using http://<node>:9053/swagger#/utils/RawToAddress

Seems we have 4 oracles (4 different datapoint R4's)
and some other addresses posting to them.
Seems one wallet own all of them (9h7L7 was able to spend all four)

Would be good to show all addresses used by each oracle instead of unhashed R4 only.



```
select nio.address
	, nos.additional_registers #>> '{R4,renderedValue}' as oracle_hash
	, count(*)
from node_outputs nos
join node_transactions txs on txs.id = nos.tx_id
join node_inputs nis on nis.tx_id = txs.id
join node_outputs nio on nio.box_id = nis.box_id
where nos.address = 'jL2aaqw6XU61SZznvcri5VZnx1Gn8hfZWK87JH6PM7o1YMDMZfpH1uoGJSd3gDQabX6AmCZKLyMSBqSoUAo8X7E5oNRV9JgCdLBFjV6i1BEjZLwgGo3RUr4p8zchqrJ1FeGPLf2DidW6F41aeM1zCM64ZjfBqcy8d6fgEnAn53W28GEDQi5W1XCWRjFvgTFuDdAzd6Yj65KGJhdvMSgffP7pELpCtqK5Z4dX9SQKtt8Y4RMBaeEKtKB1pEx1n'
group by 1, 2
order by 1, 2;

"9fW44QPPGBDBFUtKARG96RzAgtJbZ7gVp3Pn7TkuvUB8gRG3fQA"	"0365a4195d508bb07b740b10a07b4451ee82637582acb5f5cee13c6efacf34c3dd"	105
"9h7L7sUHZk43VQC3PHtSp5ujAWcZtYmWATBH746wi75C5XHi68b"	"03553448c194fdd843c87d080f5e8ed983f5bb2807b13b45a9683bba8c7bfb5ae8"	1380
"9h7L7sUHZk43VQC3PHtSp5ujAWcZtYmWATBH746wi75C5XHi68b"	"0365a4195d508bb07b740b10a07b4451ee82637582acb5f5cee13c6efacf34c3dd"	48
"9h7L7sUHZk43VQC3PHtSp5ujAWcZtYmWATBH746wi75C5XHi68b"	"03a7405d595770313bae0b88f97cf0543750df771f0d183283a4b0f86127ad4f29"	3
"9h7L7sUHZk43VQC3PHtSp5ujAWcZtYmWATBH746wi75C5XHi68b"	"03f0d3a9e6122129af36a5f48b0bc51619612d37cab093d7c94709753bb53c80ae"	3
"9hEZyV3xCHVqx6SzD9GiL8wFMu4WKSodeakK3uyX3KQ1rKKkSDr"	"0365a4195d508bb07b740b10a07b4451ee82637582acb5f5cee13c6efacf34c3dd"	37
"9iFE33ETqyiDkZiPYLTcG3JLigbKxwMFWzSHCgBoeYQDKq92x8t"	"03a7405d595770313bae0b88f97cf0543750df771f0d183283a4b0f86127ad4f29"	714
"jL2aaqw6XU61SZznvcri5VZnx1Gn8hfZWK87JH6PM7o1YMDMZfpH1uoGJSd3gDQabX6AmCZKLyMSBqSoUAo8X7E5oNRV9JgCdLBFjV6i1BEjZLwgGo3RUr4p8zchqrJ1FeGPLf2DidW6F41aeM1zCM64ZjfBqcy8d6fgEnAn53W28GEDQi5W1XCWRjFvgTFuDdAzd6Yj65KGJhdvMSgffP7pELpCtqK5Z4dX9SQKtt8Y4RMBaeEKtKB1pEx1n"	"03553448c194fdd843c87d080f5e8ed983f5bb2807b13b45a9683bba8c7bfb5ae8"	1376
"jL2aaqw6XU61SZznvcri5VZnx1Gn8hfZWK87JH6PM7o1YMDMZfpH1uoGJSd3gDQabX6AmCZKLyMSBqSoUAo8X7E5oNRV9JgCdLBFjV6i1BEjZLwgGo3RUr4p8zchqrJ1FeGPLf2DidW6F41aeM1zCM64ZjfBqcy8d6fgEnAn53W28GEDQi5W1XCWRjFvgTFuDdAzd6Yj65KGJhdvMSgffP7pELpCtqK5Z4dX9SQKtt8Y4RMBaeEKtKB1pEx1n"	"0365a4195d508bb07b740b10a07b4451ee82637582acb5f5cee13c6efacf34c3dd"	188
"jL2aaqw6XU61SZznvcri5VZnx1Gn8hfZWK87JH6PM7o1YMDMZfpH1uoGJSd3gDQabX6AmCZKLyMSBqSoUAo8X7E5oNRV9JgCdLBFjV6i1BEjZLwgGo3RUr4p8zchqrJ1FeGPLf2DidW6F41aeM1zCM64ZjfBqcy8d6fgEnAn53W28GEDQi5W1XCWRjFvgTFuDdAzd6Yj65KGJhdvMSgffP7pELpCtqK5Z4dX9SQKtt8Y4RMBaeEKtKB1pEx1n"	"03a7405d595770313bae0b88f97cf0543750df771f0d183283a4b0f86127ad4f29"	716
```
