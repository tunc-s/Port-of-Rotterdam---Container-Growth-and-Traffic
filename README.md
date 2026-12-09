# Container growth and traffic in Rotterdam

If Rotterdam handles more containers, how far would road’s share need to fall to keep truck trips at their 2025 level? 

I used the port’s quarterly throughput figures to work through that question and estimate what a shift to rail and barge would mean in an average week.

[View the analysis in the Jupyter notebook](rotterdam_capacity_(V1.0).ipynb)

*One TEU is the space taken up by a 20-foot container.*

## What I found

Rotterdam handled 14.245 million TEU in 2025 (the latest complete year in the workbook). 
With 2% annual growth through 2030, road’s share of inland container volume would need to fall from **61.2% to about 55.4%** to keep weekly truck trips flat. 
That assumes 70% of port volume goes inland in both years and trucks average 1.6 TEU per trip.

| 2030 scenario | Truck trips per week | Train movements per week | Barge movements per week |
| --- | ---: | ---: | ---: |
| 2% growth, same mode shares | +7,634 | +25 | +40 |
| 2% growth, 52% road / 14% rail / 34% barge | −4,540 | +172 | +99 |
| Same shift, barge slot use falls from 75% to 55% | −4,540 | +172 | +273 |
| 4% growth, same mode shares | +15,891 | +52 | +83 |

The figures are changes from the estimated 2025 baseline. The figures count one-way movements in both directions. 
The two middle rows carry the same volume by barge.

## Data

The workbook covers 2024 Q1 to 2026 Q3. The **Throughput** sheet links each figure to its Port of Rotterdam release. The **Baseline** sheet gives the sources for the mode shares and identifies the assumptions about inland traffic and vehicle loads. [Excel workbook](<rotterdam_port_data.xlsx>)

## Scenario Testing
You can try different scenarios by editing the **Four scenarios** cell.
