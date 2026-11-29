# Rugby World Cup 2027: Where in Melbourne Is the Ticket Demand?

## 1. Introduction

In 2025, my university rugby club in Melbourne couldn't field a Colts (under-21) team. In 2026, only four teams entered the Colts competition. Some clubs in New South Wales and Queensland have two.

Rugby in Victoria needs more fans. I believe a bigger fan base is the first step for the game to grow here. More fans can mean more players at clubs, more money in the competition and better facilities.

The Rugby World Cup 2027 is the best chance in years. Melbourne will host eight matches at Docklands Stadium (Marvel Stadium) in October 2027. However, promotion only works if you know where the fans are.

**Goal:** Show where in Melbourne and Geelong potential demand for Rugby World Cup 2027 tickets is concentrated, so promotion can start there.

Because the Census does not record who follows rugby, I use country of birth instead. My assumption is simple: people born in a competing country are more likely to want to watch their team. I count residents born in the 23 competing countries. Australia is not included, because country of birth cannot identify which Australian-born residents follow rugby.

## 2. Data and Methodology

### 2.1 Data Sources

All population data comes from the ABS 2021 Census.

- **16 countries** come from the General Community Profile DataPacks, tables G09F, G09G and G09H, for Victoria at SA2 level (suburb-sized areas).
- **7 countries** (Argentina, Georgia, Portugal, Romania, Spain, Tonga and Uruguay) have no column in G09. I downloaded them from ABS Census TableBuilder.
- **Area names and boundaries** are taken from the 2021 Census geography descriptions and the ASGS Edition 3 boundary files.
- **Venues and match schedule** are sourced from World Rugby and the official Rugby World Cup 2027 website.

### 2.2 Geographical Scope and Data Processing

I chose Greater Melbourne and Geelong, Victoria's two largest urban areas. Latrobe–Gippsland has a similar population to Geelong, but it is spread across several smaller towns, not one city.

The first three digits of each SA2 code give its SA4 region. I kept the areas in the nine Greater Melbourne SA4 regions (206–214) and the Geelong SA4 region (203).

The TableBuilder file has area names but no SA2 codes, so I joined the two datasets by name. One name had an extra space. After fixing it, every area matched.

I removed areas with fewer than 1,000 residents, such as industrial zones. In these areas, a few people can make the share look extreme. That left 377 areas.

### 2.3 Analytical Approach

For each area, I calculated two things:

- **Number:** residents born in the 23 countries. This reveals where the most potential buyers live.
- **Share:** that number as a percentage of the area's population. This highlights where they make up a large part of the community.

Both matter. A high share does not always mean a large number of people.

I also found the main country in each area, and mapped the share. I used Python (pandas, GeoPandas and Matplotlib) in Kaggle, with the 2021 boundaries so the area codes match the 2021 Census.

## 3. Findings

![Share of residents born in Rugby World Cup 2027 countries, Melbourne and Geelong](notebooks/a03_main_map.png)

### 3.1 About 1 in 11 residents

481,388 of 5,245,328 residents (9.2%) across the 377 areas were born in one of the 23 countries. That's almost half a million people with a team to cheer for.

### 3.2 One clear band along the bay

The highest shares run along the east side of Port Phillip Bay, from St Kilda through the bayside suburbs to the Mornington Peninsula. Nine of the top 10 areas by share are in this band.

St Kilda – Central is the highest at 18.7%, about twice the average.

| Top 5 by share | Share | World Cup-born | Main country (% of World Cup-born) |
|---|---|---|---|
| St Kilda – Central | 18.7% | 2,221 | England (28.0%) |
| St Kilda – West | 17.3% | 2,402 | England (30.6%) |
| Reservoir – North West | 17.0% | 1,664 | Italy (80.6%) |
| South Yarra – North | 16.8% | 1,881 | England (26.4%) |
| Mornington – West | 16.1% | 1,699 | England (58.6%) |

England leads four of the five. Reservoir – North West is different: 80.6% of its World Cup-born residents were born in Italy.

### 3.3 Demand is spread, not in one suburb

By number, the top 10 areas are very close, from 2,724 to 3,071 people. There is no single standout suburb.

| Top 10 by number | World Cup-born | Share | Main country (% of World Cup-born) |
|---|---|---|---|
| Brighton | 3,071 | 13.5% | England (40.2%) |
| Mount Martha | 2,962 | 14.9% | England (58.9%) |
| Bentleigh – McKinnon | 2,917 | 11.7% | England (29.0%) |
| Prahran – Windsor | 2,915 | 15.2% | England (31.2%) |
| Mount Eliza | 2,903 | 15.5% | England (59.7%) |
| Caulfield – North | 2,895 | 12.9% | South Africa (25.8%) |
| Point Cook – East | 2,845 | 14.8% | New Zealand (31.5%) |
| Caulfield – South | 2,818 | 15.6% | South Africa (36.7%) |
| Frankston | 2,769 | 11.7% | England (44.4%) |
| Mordialloc – Parkdale | 2,724 | 12.8% | England (42.2%) |

England leads seven of the ten. In Mount Eliza and Mount Martha, more than half of World Cup-born residents were born in England. South Africa leads both Caulfield areas, and New Zealand leads Point Cook – East.

### 3.4 Each Melbourne team's community lives somewhere different

| Team playing in Melbourne | Residents born there | Area with the most (people) |
|---|---|---|
| New Zealand | 86,451 | Tarneit – Central (979) |
| Hong Kong China | 24,725 | Doncaster (892) |
| USA | 21,297 | Caulfield – North (382) |
| Scotland | 21,268 | Langwarrin (253) |
| Ireland | 15,630 | St Kilda – Central (314) |
| France | 7,385 | Caulfield – North (173) |
| Argentina | 4,320 | Southbank – East (45) |
| Wales | 3,962 | Langwarrin (57) |
| Spain | 3,500 | North Geelong – Bell Park (45) |
| Uruguay | 1,456 | St Albans – North (31) |
| Tonga | 1,406 | Werribee – East (55) |

New Zealand has by far the largest community of the teams playing in Melbourne. The smaller communities, like Argentina, Spain, Uruguay and Tonga, are spread out. No single area has more than 55 of them.

As a result, one campaign for every match won't work. Each match needs its own target.

### 3.5 Geelong is not a priority

None of Geelong's areas appear in either top 10.

## 4. Recommendations

These are ideas, not tested results.

Tickets are already on sale, and demand is very different between matches. The biggest matches will sell out anyway. Promotion matters most for matches between less well-known teams, where seats are more likely to be left.

**1. Start with St Kilda to Brighton.** These areas have high shares, large numbers, and they are the closest part of the band to the stadium. Promote through local rugby clubs, sports pubs, community events and targeted online ads.

**2. Make the trip easy for the Mornington Peninsula.** Mount Eliza and Mount Martha have large England-born populations but are far from the stadium. Match-day transport or ticket and travel packages could help.

**3. Target each match's community.**
- New Zealand v Hong Kong China: New Zealand-born residents in Tarneit and Point Cook, and Hong Kong-born residents in Doncaster.
- France v USA: Caulfield – North, where both communities are largest.
- Scotland and Wales matches: Langwarrin.
- Ireland v Uruguay: St Kilda – Central.
- Argentina, Spain, Uruguay and Tonga: work with community associations, not local ads.

**4. Don't ignore England, South Africa and Italy.** Their pool matches are outside Melbourne, but people born there may still buy tickets. They can watch World Cup rugby in their own city, or see a Round of 16 match in Melbourne if their team qualifies to play there.

## 5. Limitations and Future Improvements

### Limitations

- **Country of birth is only a proxy.** Being born in a competing country doesn't mean you follow rugby. It also misses Australian-born fans, including Wallabies supporters and the children of migrants. They may be a large part of the audience.
- **COVID-19.** The Census was held on 10 August 2021, during lockdown and with the borders closed. Temporary residents, especially international students, may be undercounted.
- **Country of birth is not nationality.** People may hold Australian citizenship or feel closer to another country.
- **SA4 boundaries.** Selecting by SA4 region includes some nearby towns and rural areas, not only the cities.
- **Two data sources.** The ABS randomly adjusts small counts to protect privacy, so totals may differ slightly from other ABS tables.
- **Northern Ireland is missing.** Ireland's team represents the whole island, but the Census records Northern Ireland separately and G09 has no column for it. About 4,334 people in Greater Melbourne were born there, so Ireland's audience is undercounted.
- **No sales data.** This is potential demand, not real ticket purchases. It also treats every country the same, even though some teams and matches are far more popular than others.

### How this could be improved

The recommendations rest on assumptions I didn't test. The limitations expose what the data can't see. Both point to what comes next.

- **More variables.** Age, income and rugby participation would clarify who is actually likely to buy.
- **Distance to the stadium.** Measuring travel time from each area would test whether closer areas buy more.
- **A model.** With more variables, a regression could estimate ticket demand for each area, not just locate potential fans. Team popularity and seats left could be part of it.
- **Real ticket sales.** Sales by postcode would confirm whether country of birth actually predicts buying.
- **Northern Ireland.** It can be added from TableBuilder, like the other seven countries.

## 6. Conclusion

About 1 in 11 people in Melbourne and Geelong were born in a Rugby World Cup 2027 country. They are not in one suburb. They are spread along the east side of Port Phillip Bay, mostly England-born, with communities from New Zealand, South Africa, Italy and others in their own areas.

Promotion should start in St Kilda to Brighton, then target each match's community.

This map shows who might buy a ticket, not who will. Real sales will be lower, and that gap is the next question. Adding more variables, distance and real sales data is the next step, and that is where my next project starts.

## References

- Australian Bureau of Statistics. (2022). *2021 Census of Population and Housing: General Community Profile DataPacks (Tables G09F, G09G and G09H).* https://www.abs.gov.au/census/find-census-data/datapacks
- Australian Bureau of Statistics. (2022). *2021 Census of Population and Housing: Census TableBuilder.* https://www.abs.gov.au/statistics/microdata-tablebuilder/tablebuilder
- Australian Bureau of Statistics. (2022). *2021 Census geography descriptions.*
- Australian Bureau of Statistics. (2021). *Australian Statistical Geography Standard (ASGS) Edition 3: Digital Boundary Files.* https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files
- Australian Bureau of Statistics. (2022). *2021 Census QuickStats: Greater Melbourne – People born in Northern Ireland.* https://www.abs.gov.au/census/find-census-data/quickstats/2021/2104_2GMEL
- Australian Bureau of Statistics. (2021). *Census Dictionary 2021: Country of birth of person (BPLP).* https://www.abs.gov.au/census/guide-census-data/census-dictionary/2021/variables-topic/cultural-diversity/country-birth-person-bplp
- World Rugby. *Eight state-of-the-art venues across Australia to host Men's Rugby World Cup 2027.* https://www.world.rugby/news/1019915/eight-state-of-the-art-venues-across-australia-to-host-mens-rugby-world-cup-2027
- Rugby World Cup 2027. *Official match schedule.* https://experiences.rugbyworldcup.com/rwc2027/match-schedule

## Files

- [notebooks/a03-world-cup-countries.ipynb](notebooks/a03-world-cup-countries.ipynb): the full analysis, with code and checks (written and run in Kaggle)
- [notebooks/a03_main_map.png](notebooks/a03_main_map.png): the map in Findings
- [data/a03_world_cup_born_by_sa2.csv](data/a03_world_cup_born_by_sa2.csv): results, one row per area (377 rows)

Raw ABS files are not stored here because of their size. They can be downloaded from the sources above.

## Earlier exploration

This project started with a wider question about rugby fans and clubs across Victoria (A01 and A02). It was simplified to the single question above. The earlier work is still in the [repository history](https://github.com/somahtr07-code/victoria-rugby-fans/tree/6a5f881).

## Use of AI

I used Claude (Anthropic) to help develop the idea, write and debug code, and draft the written explanations. I ran every step in Kaggle, checked the outputs, and made the final decisions about the question, the data and the conclusions.

## Data licence

Census data © Commonwealth of Australia (Australian Bureau of Statistics), licensed under Creative Commons Attribution 4.0.
