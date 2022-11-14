**Data Register Reference of H3 type inverter**
Registers with a name ending in ? are guesses at what the data in the register is. These are inconclusive.
If you know any further registers please submit them to be added (Many thanks to [swandler85](https://github.com/swandler85)  
  
Address locations may be different for RS485 and LAN connections.  
  
| LAN | RS485 | Name | data_type | scale | unit | device class | Description | Validated with display values |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `?` | `31000` |PV1-Voltage|int16|0.1|V|||Y|
| `?` | `31001` |PV1-Current|int16|0.1|A|||Y|
| `?` | `31002` |PV1-Power|int16||W|||Y|
| `?` | `31003` |PV2-Voltage|int16|0.1|V|||Y|
| `?` | `31004` |PV2-Current|int16|0.1|A|||Y|
| `?` | `31005` |PV2-Power|int16||W|||Y|
||||||||||
| `?` | `31006` |Grid-Voltage-Phase-L1|int16|0.1|V||suggested||
| `?` | `31007` |Grid-Voltage-Phase-L2|int16|0.1|V||suggested||
| `?` | `31008` |Grid-Voltage-Phase-L3|int16|0.1|V||suggested||
| `?` | `31009` |Grid-Current-Phase-L1|int16|0.1|A|||Y|
| `?` | `31010` |Grid-Current-Phase L2|int16|0.1|A|||Y|
| `?` | `31011` |Grid-Current-Phase L3|int16|0.1|A|||Y|
| `?` | `31012` |Grid-Power-Phase-L1|int16||W||suggested||
| `?` | `31013` |Grid-Power-Phase-L2|int16||W||suggested||
| `?` | `31014` |Grid-Power-Phase-L3|int16||W||suggested||
| `?` | `31015` |Grid-Frequency|int16|0.01|Hz||suggested||
||||||||||
| `?` | `31016` |EPS-Voltage-Phase-L1|int16|0.1|V|||Y|
| `?` | `31017` |EPS-Voltage-Phase-L2|int16|0.1|V|||Y|
| `?` | `31018` |EPS-Voltage-Phase-L3|int16|0.1|V|||Y|
| `?` | `31019` |EPS-Current-Phase-L1|int16|0.1|A|||Y|
| `?` | `31020` |EPS-Current-Phase L2|int16|0.1|A|||Y|
| `?` | `31021` |EPS-Current-Phase L3|int16|0.1|A|||Y|
| `?` | `31022` |EPS-Power-Phase-L1|int16||W|||Y|
| `?` | `31023` |EPS-Power-Phase-L2|int16||W|||Y|
| `?` | `31024` |EPS-Power-Phase-L3|int16||W|||Y|
| `?` | `31025` |EPS-Frequency|int16|0.01|Hz||Frequency (island mode)|Y|
| `?` | `31026` |Smart-Meter-Power-Phase-L1|int16||W|smart-meter|negative=consumption/import|Y|
| `?` | `31027` |Smart-Meter-Power-Phase-L2|int16||W|smart-meter|negative=consumption/import|Y|
| `?` | `31028` |Smart-Meter-Power-Phase-L3|int16||W|smart-meter|negative=consumption/import|Y|
||||||||||
| `?` | `31029` |EPS-Power-Phase-L1|int16||W||same as 31022||
| `?` | `31030` |EPS-Power-Phase-L2|int16||W||same as 31023||
| `?` | `31031` |EPS-Power-Phase-L3|int16||W||same as 31024||
| `?` | `31032` |Temperature Inverter|int16|0.1|°C|||Y|
| `?` | `31033` |Temperature Inner|int16|0.1|°C|||Y|
| `?` | `31034` |Battery-Voltage|int16|0.1|V|battery||Y|
| `?` | `31035` |Battery-Current|int16|0.1|A|battery||Y|
| `?` | `31036` |Battery-Power|int16||W|battery|Negative=charging|Y|
| `?` | `31037` |Battery-Temperature|int16|0.1|°C|battery||Y|
| `?` | `31038` |Battery-SoC|int16||%|battery||Y|
||||||||||
||||||||||
| `?` | `32001` |PV-Energy-total|int16|0.1|kWh||total_increase|Y|
| `?` | `32002` |PV-Energy-daily|int16|0.1|kWh||total_increase, daily reset|Y|
| `?` | `32004` |Battery-Charge-Energy-total|int16|0.1|kWh|battery|total_increase|Y|
| `?` | `32005` |Battery-Charge-Energy-daily|int16|0.1|kWh|battery|total_increase, daily reset|Y|
| `?` | `32007` |Battery-Discharge-Energy-total|int16|0.1|kWh|battery|total_increase|Y|
| `?` | `32008` |Battery-Discharge-Energy-daily|int16|0.1|kWh|battery|total_increase, daily reset|Y|
| `?` | `32013` |Smart-Meter-Import-total|int16|0.1|kWh|smart-meter|total_increase, daily reset (corrected from daily)|Y|
| `?` | `32014` |Smart-Meter-Import-daily|int16|0.1|kWh|smart-meter|total_increase (corrected from total)|Y|
| `?` | `32016` |Smart-Meter-Export-total|int16|0.1|kWh|smart-meter|total_increase, daily reset |Y|
| `?` | `32017` |Smart-Meter-Export-daily|int16|0.1|kWh|smart-meter|total_increase|Y|
| `?` | `32022` |EPS-Energy-total|int16|0.1|kWh||total_increase|Y|
| `?` | `32023` |EPS-Energy-daily|int16|0.1|kWh||total_increase, daily reset|Y|

32032-32037 smart meter handed values?

**Address Bankand 30000 (RS485)**  
30000-30011 - Model name in hex - 'H3-8.0-E'