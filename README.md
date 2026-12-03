# Rugby World Cup 2027: Where in Melbourne Is the Ticket Demand?

## 1. Introduction

In 2025, my university rugby club in Melbourne was unable to field a Colts (under-21) team, and in 2026 only four teams entered the Victorian Colts competition, whereas most clubs in New South Wales and Queensland field two Colts teams. These experiences convinced me that rugby in Victoria needs a broader fan base. Before such a fan base can be developed, it is necessary to establish where potential supporters live. This report addresses that narrower question as the first of three linked projects, and it does not claim that a larger following alone would cause the sport to grow.

The Men's Rugby World Cup 2027 offers the strongest opportunity in years to build that following. Melbourne will host eight matches at Docklands Stadium (Marvel Stadium) in October 2027. However, promotion is only effective when organisers know where potential spectators live.

This project identifies where potential demand for Rugby World Cup 2027 tickets is concentrated across Melbourne and Geelong, so that promotional activity can be targeted accordingly.

Since the Census does not record who follows rugby, the analysis uses country of birth as a proxy for interest. It assumes that residents born in a competing nation are more likely to want to watch that nation's team, and it therefore counts residents born in the 23 participating countries other than Australia. Australia is excluded because country of birth cannot distinguish Australian-born rugby followers from the rest of the population.

<br>

## 2. Data and Methodology

### 2.1 Data Sources

All population figures are drawn from the Australian Bureau of Statistics (ABS) 2021 Census of Population and Housing.

- **Sixteen countries** were obtained from the General Community Profile DataPacks (tables G09F, G09G and G09H) for Victoria at Statistical Area Level 2 (SA2), the ABS's suburb-sized geographic unit.
- **Seven countries** (Argentina, Georgia, Portugal, Romania, Spain, Tonga and Uruguay) do not have separate columns in the G09 tables, so their counts were extracted from ABS Census TableBuilder.
- **Area names and boundaries** were taken from the 2021 Census geography descriptions and the Australian Statistical Geography Standard (ASGS) Edition 3 digital boundary files.
- **Venues and the match schedule** were sourced from World Rugby and the official Rugby World Cup 2027 website.

### 2.2 Geographical Scope and Data Processing

The analysis covers Greater Melbourne and Geelong, Victoria's two largest urban areas. Although Latrobe–Gippsland has a comparable population to Geelong, its residents are dispersed across several smaller towns rather than concentrated in a single city. Areas were selected using the first three digits of each SA2 code, which identify its SA4 region. The dataset retains SA2s within the nine Greater Melbourne SA4 regions (206–214) and the Geelong SA4 region (203).

Because the TableBuilder extract contains area names but no SA2 codes, the two sources were merged on area name. A single name contained a trailing space, and once this was corrected, every area matched.

To limit distortion from very small populations, areas with fewer than 1,000 residents, such as industrial zones, were excluded, since a handful of residents can produce an extreme share. The final dataset comprises 377 areas.

### 2.3 Analytical Approach

Two measures were calculated for each area:

- **Number:** the count of residents born in the 23 countries, which indicates where the largest potential audience lives.
- **Share:** that count as a proportion of the area's total population, which highlights where these residents form a substantial part of the local community.

Examining both measures matters, because a high share does not necessarily correspond to a large number of potential spectators. Each area was also classified by its largest country-of-birth group, and the results were mapped against the 2021 SA2 boundaries, which match the Census area codes. All processing was carried out in Python (pandas, GeoPandas and Matplotlib) in a Kaggle notebook.

<br>

## 3. Findings

![Share of residents born in Rugby World Cup 2027 countries, Melbourne and Geelong](notebooks/a03_main_map.png)

### 3.1 Overall Scale

Across the 377 areas, 481,388 of 5,245,328 residents (9.2%) were born in one of the 23 competing countries, which amounts to roughly one in every eleven residents. That is almost half a million people with a team to cheer for.

### 3.2 Areas with the Highest Share

Potential demand is concentrated in a clear band along the eastern side of Port Phillip Bay, extending from St Kilda through the bayside suburbs to the Mornington Peninsula. Nine of the ten areas with the highest share lie within this band. St Kilda – Central records the highest proportion at 18.7%, approximately double the overall average.

| Top 5 by share | Share | World Cup-born | Main country (% of World Cup-born) |
|---|---|---|---|
| St Kilda – Central | 18.7% | 2,221 | England (28.0%) |
| St Kilda – West | 17.3% | 2,402 | England (30.6%) |
| Reservoir – North West | 17.0% | 1,664 | Italy (80.6%) |
| South Yarra – North | 16.8% | 1,881 | England (26.4%) |
| Mornington – West | 16.1% | 1,699 | England (58.6%) |

England-born residents form the largest group in four of these five areas. Reservoir – North West stands out as the exception, with 80.6% of its World Cup-born residents born in Italy.

### 3.3 Areas with the Largest Numbers

Ranked by number, the ten leading areas are closely matched, ranging from 2,724 to 3,071 residents. Demand is therefore distributed across several suburbs rather than concentrated in a single location.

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

England-born residents are the largest group in seven of these ten areas, and in Mount Eliza and Mount Martha they account for more than half of all World Cup-born residents. In contrast, South African-born residents lead in both Caulfield areas, while New Zealand-born residents lead in Point Cook – East.

### 3.4 Communities of the Teams Playing in Melbourne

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

Each team's community is concentrated in a different part of the city. New Zealand-born residents form by far the largest group among the teams playing in Melbourne, whereas the Argentine, Spanish, Uruguayan and Tongan communities are small and dispersed, with no more than 55 residents in any single area. A single, city-wide campaign is therefore unlikely to serve every match equally well.

### 3.5 Geelong

None of Geelong's areas appears in either top-ten ranking, which indicates that Geelong is a lower priority than metropolitan Melbourne for initial promotion.

<br>

## 4. Recommendations

The following recommendations are proposals grounded in the findings rather than tested strategies. Tickets are already on sale, and demand varies considerably between fixtures. The most prominent matches are likely to sell out regardless, so promotion matters most for matches between less well-known teams, where seats are more likely to remain.

1. **Begin with the St Kilda–Brighton corridor.** These areas combine high shares, large numbers and the closest proximity to the stadium within the band. Promotion could be delivered through local rugby clubs, sports venues, community events and geographically targeted digital advertising.
2. **Reduce the travel barrier on the Mornington Peninsula.** Mount Eliza and Mount Martha have large England-born populations but are some distance from the stadium. Match-day transport or combined ticket-and-travel packages could make attendance considerably easier.
3. **Tailor promotion to each match's community.**
   - New Zealand v Hong Kong China: New Zealand-born residents in Tarneit and Point Cook, and Hong Kong-born residents in Doncaster.
   - France v USA: Caulfield – North, where both communities are largest.
   - Scotland and Wales fixtures: Langwarrin.
   - Ireland v Uruguay: St Kilda – Central.
   - Argentina, Spain, Uruguay and Tonga: partnerships with community associations are likely to reach these dispersed communities more effectively than local advertising.
4. **Retain England, South Africa and Italy in the target audience.** Although these teams play their pool matches outside Melbourne, residents born there may still purchase tickets to watch World Cup rugby in their own city, or to attend a Round of 16 match in Melbourne should their team qualify to play there.

<br>

## 5. Limitations and Future Improvements

### 5.1 Limitations

- **Country of birth is an imperfect proxy.** Being born in a competing country does not guarantee an interest in rugby. The measure also excludes Australian-born supporters, including Wallabies fans and the children of migrants, who may represent a substantial share of the audience.
- **Timing of the Census.** The 2021 Census was conducted on 10 August 2021, while Melbourne was in lockdown and the international border was closed. Temporary residents, particularly international students, may therefore be undercounted.
- **Country of birth differs from nationality and identity.** Residents may hold Australian citizenship or identify more strongly with a country other than their birthplace.
- **SA4-based selection.** Selecting areas by SA4 region includes some surrounding towns and rural areas, not only the built-up cities.
- **Two data sources.** The ABS randomly adjusts small counts to protect confidentiality, so totals may differ slightly from other published tables.
- **Northern Ireland is not captured.** Ireland's team represents the whole island, yet the Census records Northern Ireland separately and the G09 tables contain no column for it. Approximately 4,334 Northern Ireland-born residents live in Greater Melbourne, so the Irish audience is understated.
- **Potential demand rather than sales.** The analysis does not incorporate ticket sales, seat availability or the popularity of individual teams, and it weights every country equally despite large differences in the appeal of each fixture.

### 5.2 Future Improvements

The recommendations rest on assumptions that this project did not test, and the limitations expose what the data cannot capture. Together, they define the next stage of the work.

- **From where fans live to what fills a stadium.** This project measures only where potential supporters live, which is a single factor. The next project is intended to examine what makes a match well attended, using crowd figures from past matches rather than residential data.
- **Comparing past matches.** Attendance at previous Wallabies Tests and other international matches in Melbourne would be compared with matches in Sydney and Brisbane. Crowds would be measured as a proportion of stadium capacity, so that venues of different sizes can be compared fairly.
- **Match-level factors.** Candidate factors include the opponent, the weather on the day, the day of the week and the kick-off time. Historical observations from the Bureau of Meteorology could supply the weather data.
- **A regression model.** A regression model would estimate how strongly each factor is associated with attendance. Because the number of matches is limited, the model would include only a small number of factors, and its results would indicate relationships rather than causes.
- **Northern Ireland.** Within the present analysis, Northern Ireland-born residents can be added through TableBuilder, in the same way as the other seven countries.

<br>

## 6. Conclusion

Roughly one in eleven residents of Melbourne and Geelong was born in a Rugby World Cup 2027 country. Rather than clustering in a single suburb, this population is spread along the eastern side of Port Phillip Bay, where England-born residents predominate, while the New Zealand, South African, Italian and other communities each occupy distinct parts of the city.

Promotion should begin in the St Kilda–Brighton corridor and then be tailored to the community behind each Melbourne match. This map shows who might buy a ticket, not who will. Actual sales are likely to be lower, and the factors behind that gap form the central question of my next project. That project is intended to compare attendance at past matches in Melbourne, Sydney and Brisbane and to use regression to identify which factors, such as the opponent, the weather and the scheduling, are associated with larger crowds.

<br>

## References

- Australian Bureau of Statistics. (2022). *2021 Census of Population and Housing: General Community Profile DataPacks (Tables G09F, G09G and G09H).* https://www.abs.gov.au/census/find-census-data/datapacks
- Australian Bureau of Statistics. (2022). *2021 Census of Population and Housing: Census TableBuilder.* https://www.abs.gov.au/statistics/microdata-tablebuilder/tablebuilder
- Australian Bureau of Statistics. (2022). *2021 Census geography descriptions.*
- Australian Bureau of Statistics. (2021). *Australian Statistical Geography Standard (ASGS) Edition 3: Digital Boundary Files.* https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files
- Australian Bureau of Statistics. (2022). *2021 Census QuickStats: Greater Melbourne – People born in Northern Ireland.* https://www.abs.gov.au/census/find-census-data/quickstats/2021/2104_2GMEL
- Australian Bureau of Statistics. (2021). *Census Dictionary 2021: Country of birth of person (BPLP).* https://www.abs.gov.au/census/guide-census-data/census-dictionary/2021/variables-topic/cultural-diversity/country-birth-person-bplp
- World Rugby. *Eight state-of-the-art venues across Australia to host Men's Rugby World Cup 2027.* https://www.world.rugby/news/1019915/eight-state-of-the-art-venues-across-australia-to-host-mens-rugby-world-cup-2027
- Rugby World Cup 2027. *Official match schedule.* https://experiences.rugbyworldcup.com/rwc2027/match-schedule

<br>

## Files

- [notebooks/a03-world-cup-countries.ipynb](notebooks/a03-world-cup-countries.ipynb): the full analysis, with code and checks (written and run in Kaggle)
- [notebooks/a03_main_map.png](notebooks/a03_main_map.png): the map in Findings
- [data/a03_world_cup_born_by_sa2.csv](data/a03_world_cup_born_by_sa2.csv): results, one row per area (377 rows)

Raw ABS files are not stored here because of their size. They can be downloaded from the sources above.

<br>

## Earlier exploration

This project started with a wider question about rugby fans and clubs across Victoria (A01 and A02). It was simplified to the single question above. The earlier work is still in the [repository history](https://github.com/somahtr07-code/victoria-rugby-fans/tree/6a5f881).

<br>

## Use of AI

I used Claude (Anthropic) to help develop the idea, write and debug code, and draft the written explanations. I ran every step in Kaggle, checked the outputs, and made the final decisions about the question, the data and the conclusions.

<br>

## Data licence

Census data © Commonwealth of Australia (Australian Bureau of Statistics), licensed under Creative Commons Attribution 4.0.
