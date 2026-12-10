# CIRA TBR Tracker

> Automated archive and analytics for CIRA **To-Be-Released (TBR)** `.CA` domain
> drop sessions. Updated every **Wednesday ≈ 19:30 UTC** via GitHub Actions.

**Last updated:** 2026-12-10 &nbsp;|&nbsp; **Total sessions tracked:** 34

---

## What is TBR?

CIRA releases expired `.CA` domains every **Wednesday at 19:00 UTC** via a
first-come, first-served process. Whichever registrar submits a registration
request first wins the domain (one connection, one request per 5 s per registrar).

Capture latency is measured from the official session open at **19:00:00.000 UTC**.

---

## Last Session

- **Date:** 2026-12-09
- **Domains released:** 302
- **Domains registered:** 302
- **Registration rate:** 100.0%
- **Unique registrars:** 7
- **Session duration:** 182,225 ms
- **Market concentration (HHI):** 3,740.0

**Capture latency across all registrars:**
- Min: 3 ms | Median: 11656 ms | Mean: 19280.3 ms | P95: 91887 ms | Max: 182228 ms

**Per-registrar latency breakdown:**

| Registrar | Domains | Min (ms) | Median (ms) | Mean (ms) | P95 (ms) | Max (ms) | StdDev (ms) |
|-----------|--------:|---------:|------------:|----------:|---------:|---------:|------------:|
| WHC Online Solutions Inc. | 160 | 18 | 11566 | 11316.3 | 20355 | 21332 | 5853.9 |
| BareMetal.com inc | 88 | 15 | 12109 | 12414.2 | 21717 | 22364 | 6371.3 |
| Webnames.ca Inc. | 18 | 337 | 89372 | 96495.4 | 182228 | 182228 | 58404.2 |
| Register.ca Inc. | 16 | 3 | 4999 | 4236.7 | 10074 | 10074 | 3779.4 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 11 | 1499 | 118873 | 98909.6 | 172919 | 172919 | 56037.1 |
| Grape Inc. | 8 | 20 | 2734 | 2734.1 | 5435 | 5435 | 2840.5 |
| FastWebServer Internet Services Inc. | 1 | 5003 | 5003 | 5003 | 5003 | 5003 | 0 |

**Timing distribution (captures by second offset from 19:00:00 UTC):**

| Offset (s) | Domains Captured |
|-----------:|-----------------:|
| +0 | 30 |
| +1 | 5 |
| +4 | 3 |
| +5 | 35 |
| +6 | 28 |
| +7 | 3 |
| +9 | 1 |
| +10 | 25 |
| +11 | 32 |
| +12 | 14 |
| +15 | 25 |
| +16 | 31 |
| +17 | 6 |
| +18 | 1 |
| +19 | 10 |
| +20 | 19 |
| +21 | 7 |
| +22 | 1 |
| +26 | 1 |
| +33 | 1 |
| +36 | 1 |
| +39 | 1 |
| +61 | 1 |
| +65 | 1 |
| +66 | 1 |
| +71 | 1 |
| +81 | 1 |
| +86 | 1 |
| +91 | 1 |
| +97 | 1 |
| +111 | 1 |
| +118 | 1 |
| +122 | 1 |
| +124 | 1 |
| +127 | 1 |
| +135 | 1 |
| +141 | 1 |
| +147 | 1 |
| +157 | 1 |
| +167 | 1 |
| +172 | 2 |
| +177 | 1 |
| +182 | 1 |

![Last Session Market Share](charts/last_session_market_share.png)


![Last Session Latency Distribution](charts/last_session_latency_histogram.png)


![Last Session Latency by Registrar](charts/last_session_latency_by_registrar.png)


![Last Session Timing Distribution](charts/last_session_timing_distribution.png)


---

## Rolling Windows

### Last 4 Sessions

- **Sessions covered:** 4  (2026-11-18 → 2026-12-09)
- **Total domains registered:** 1,329
- **Avg domains/session:** 332.2
- **Unique registrars (ever active):** 10
- **Avg registrars/session:** 8
- **Market concentration HHI:** 4,124.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 760 | 57.19% | 4 | 12593.7 |
| BareMetal.com inc | 378 | 28.44% | 4 | 12564.7 |
| Webnames.ca Inc. | 61 | 4.59% | 4 | 92548.9 |
| Register.ca Inc. | 45 | 3.39% | 4 | 2343.9 |
| Grape Inc. | 31 | 2.33% | 4 | 1943.7 |
| MyID.ca INC. | 28 | 2.11% | 3 | 3308.4 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 20 | 1.5% | 4 | 75866.1 |
| easyDNS Technologies Inc. | 2 | 0.15% | 1 | 10307.5 |
| FastWebServer Internet Services Inc. | 2 | 0.15% | 2 | 2537.5 |
| DomainePlus.com (3612040 CANADA inc.) | 2 | 0.15% | 2 | 313.5 |

![Last 4 Sessions Market Share](charts/last_4_sessions_market_share.png)


---

### Last ~6 Months (26 Weeks)

- **Sessions covered:** 25  (2026-06-17 → 2026-12-09)
- **Total domains registered:** 7,367
- **Avg domains/session:** 294.7
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.7
- **Market concentration HHI:** 4,131.0

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 4,284 | 58.15% | 25 | 12004.7 |
| BareMetal.com inc | 1,946 | 26.42% | 25 | 15242.6 |
| Webnames.ca Inc. | 359 | 4.87% | 25 | 103397.2 |
| MyID.ca INC. | 279 | 3.79% | 23 | 12942.9 |
| Register.ca Inc. | 223 | 3.03% | 25 | 2880.6 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 119 | 1.62% | 23 | 59685.7 |
| Grape Inc. | 91 | 1.24% | 20 | 3086.2 |
| DomainePlus.com (3612040 CANADA inc.) | 21 | 0.29% | 14 | 3365.5 |
| Namespro Solutions Inc. | 11 | 0.15% | 8 | 25808.1 |
| FastWebServer Internet Services Inc. | 10 | 0.14% | 9 | 2644.5 |
| PlanetHoster | 9 | 0.12% | 8 | 601.1 |
| CanSpace Solutions Inc. | 8 | 0.11% | 6 | 4225.6 |
| easyDNS Technologies Inc. | 7 | 0.1% | 6 | 6412.1 |

![Last 26 Weeks Market Share](charts/last_26_weeks_market_share.png)


---

### Last 52 Weeks

- **Sessions covered:** 34  (2026-04-15 → 2026-12-09)
- **Total domains registered:** 9,336
- **Avg domains/session:** 274.6
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,204.6

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 5,527 | 59.2% | 34 | 11472.0 |
| BareMetal.com inc | 2,382 | 25.51% | 34 | 14282.9 |
| Webnames.ca Inc. | 432 | 4.63% | 34 | 98757.4 |
| MyID.ca INC. | 376 | 4.03% | 31 | 13067.1 |
| Register.ca Inc. | 260 | 2.78% | 31 | 2935.8 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 138 | 1.48% | 30 | 52830.1 |
| Grape Inc. | 107 | 1.15% | 28 | 2531.4 |
| DomainePlus.com (3612040 CANADA inc.) | 36 | 0.39% | 22 | 3040.1 |
| Namespro Solutions Inc. | 23 | 0.25% | 13 | 24380.5 |
| PlanetHoster | 20 | 0.21% | 14 | 1166.9 |
| easyDNS Technologies Inc. | 15 | 0.16% | 11 | 10176.0 |
| CanSpace Solutions Inc. | 10 | 0.11% | 8 | 63125.8 |
| FastWebServer Internet Services Inc. | 10 | 0.11% | 9 | 2644.5 |

![Last 52 Weeks Market Share](charts/last_52_weeks_market_share.png)


---

## All Time

- **Sessions covered:** 34  (2026-04-15 → 2026-12-09)
- **Total domains registered:** 9,336
- **Avg domains/session:** 274.6
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,204.6

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 5,527 | 59.2% | 34 | 11472.0 |
| BareMetal.com inc | 2,382 | 25.51% | 34 | 14282.9 |
| Webnames.ca Inc. | 432 | 4.63% | 34 | 98757.4 |
| MyID.ca INC. | 376 | 4.03% | 31 | 13067.1 |
| Register.ca Inc. | 260 | 2.78% | 31 | 2935.8 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 138 | 1.48% | 30 | 52830.1 |
| Grape Inc. | 107 | 1.15% | 28 | 2531.4 |
| DomainePlus.com (3612040 CANADA inc.) | 36 | 0.39% | 22 | 3040.1 |
| Namespro Solutions Inc. | 23 | 0.25% | 13 | 24380.5 |
| PlanetHoster | 20 | 0.21% | 14 | 1166.9 |
| easyDNS Technologies Inc. | 15 | 0.16% | 11 | 10176.0 |
| CanSpace Solutions Inc. | 10 | 0.11% | 8 | 63125.8 |
| FastWebServer Internet Services Inc. | 10 | 0.11% | 9 | 2644.5 |

![All Time Market Share](charts/all_time_market_share.png)


---

## Trends

![Domains Per Session Trend](charts/trend_domains_per_session.png)


![Market Share Trend](charts/trend_market_share.png)


![HHI Trend](charts/trend_hhi.png)


![Latency Trend by Registrar](charts/trend_latency_by_registrar.png)


---

## By Year

### 2026

- **Sessions covered:** 34  (2026-04-15 → 2026-12-09)
- **Total domains registered:** 9,336
- **Avg domains/session:** 274.6
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,204.6

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 5,527 | 59.2% | 34 | 11472.0 |
| BareMetal.com inc | 2,382 | 25.51% | 34 | 14282.9 |
| Webnames.ca Inc. | 432 | 4.63% | 34 | 98757.4 |
| MyID.ca INC. | 376 | 4.03% | 31 | 13067.1 |
| Register.ca Inc. | 260 | 2.78% | 31 | 2935.8 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 138 | 1.48% | 30 | 52830.1 |
| Grape Inc. | 107 | 1.15% | 28 | 2531.4 |
| DomainePlus.com (3612040 CANADA inc.) | 36 | 0.39% | 22 | 3040.1 |
| Namespro Solutions Inc. | 23 | 0.25% | 13 | 24380.5 |
| PlanetHoster | 20 | 0.21% | 14 | 1166.9 |
| easyDNS Technologies Inc. | 15 | 0.16% | 11 | 10176.0 |
| CanSpace Solutions Inc. | 10 | 0.11% | 8 | 63125.8 |
| FastWebServer Internet Services Inc. | 10 | 0.11% | 9 | 2644.5 |

![Market share 2026](charts/year_2026_market_share.png)


---

## By Month

#### 2026-04

- **Sessions covered:** 3  (2026-04-15 → 2026-04-29)
- **Total domains registered:** 746
- **Avg domains/session:** 248.7
- **Unique registrars (ever active):** 12
- **Avg registrars/session:** 10
- **Market concentration HHI:** 5,094.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 512 | 68.63% | 3 | 11691.0 |
| BareMetal.com inc | 140 | 18.77% | 3 | 12138.8 |
| MyID.ca INC. | 31 | 4.16% | 3 | 5312.3 |
| Webnames.ca Inc. | 24 | 3.22% | 3 | 91027.8 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 8 | 1.07% | 3 | 23467.1 |
| DomainePlus.com (3612040 CANADA inc.) | 8 | 1.07% | 3 | 5592 |
| Grape Inc. | 7 | 0.94% | 3 | 1755.4 |
| Namespro Solutions Inc. | 5 | 0.67% | 2 | 21235.8 |
| PlanetHoster | 4 | 0.54% | 2 | 2473.2 |
| easyDNS Technologies Inc. | 3 | 0.4% | 2 | 9532.5 |
| Register.ca Inc. | 3 | 0.4% | 2 | 5020.8 |
| CanSpace Solutions Inc. | 1 | 0.13% | 1 | 472283 |

#### 2026-05

- **Sessions covered:** 4  (2026-05-06 → 2026-05-27)
- **Total domains registered:** 863
- **Avg domains/session:** 215.8
- **Unique registrars (ever active):** 12
- **Avg registrars/session:** 8.2
- **Market concentration HHI:** 4,411.2

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 530 | 61.41% | 4 | 9509.0 |
| BareMetal.com inc | 210 | 24.33% | 4 | 11662.0 |
| Webnames.ca Inc. | 40 | 4.63% | 4 | 97153.4 |
| MyID.ca INC. | 39 | 4.52% | 3 | 15531.4 |
| Register.ca Inc. | 19 | 2.2% | 2 | 999.5 |
| Grape Inc. | 5 | 0.58% | 3 | 49.7 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 5 | 0.58% | 2 | 47995.1 |
| DomainePlus.com (3612040 CANADA inc.) | 5 | 0.58% | 4 | 735.9 |
| Namespro Solutions Inc. | 3 | 0.35% | 2 | 17200.2 |
| PlanetHoster | 3 | 0.35% | 2 | 2718.8 |
| easyDNS Technologies Inc. | 3 | 0.35% | 2 | 12175.8 |
| CanSpace Solutions Inc. | 1 | 0.12% | 1 | 7370 |

#### 2026-06

- **Sessions covered:** 4  (2026-06-03 → 2026-06-24)
- **Total domains registered:** 794
- **Avg domains/session:** 198.5
- **Unique registrars (ever active):** 11
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,202.1

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 477 | 60.08% | 4 | 9082.6 |
| BareMetal.com inc | 183 | 23.05% | 4 | 10680.8 |
| MyID.ca INC. | 49 | 6.17% | 4 | 12134.8 |
| Register.ca Inc. | 28 | 3.53% | 4 | 3083.2 |
| Webnames.ca Inc. | 19 | 2.39% | 4 | 61415.4 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 13 | 1.64% | 4 | 21115.8 |
| Grape Inc. | 8 | 1.01% | 3 | 1671.7 |
| Namespro Solutions Inc. | 6 | 0.76% | 2 | 21410.8 |
| DomainePlus.com (3612040 CANADA inc.) | 5 | 0.63% | 3 | 4468.5 |
| PlanetHoster | 4 | 0.5% | 2 | 571.8 |
| easyDNS Technologies Inc. | 2 | 0.25% | 1 | 30047.5 |

#### 2026-07

- **Sessions covered:** 5  (2026-07-01 → 2026-07-29)
- **Total domains registered:** 1,243
- **Avg domains/session:** 248.6
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 9.8
- **Market concentration HHI:** 4,255.0

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 748 | 60.18% | 5 | 10484.8 |
| BareMetal.com inc | 298 | 23.97% | 5 | 15128.8 |
| MyID.ca INC. | 79 | 6.36% | 5 | 3309.2 |
| Webnames.ca Inc. | 33 | 2.65% | 5 | 75460.8 |
| Register.ca Inc. | 32 | 2.57% | 5 | 3368.1 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 24 | 1.93% | 5 | 46077.7 |
| Grape Inc. | 9 | 0.72% | 3 | 2242.8 |
| PlanetHoster | 6 | 0.48% | 5 | 699.4 |
| DomainePlus.com (3612040 CANADA inc.) | 4 | 0.32% | 2 | 8745.8 |
| Namespro Solutions Inc. | 4 | 0.32% | 3 | 44709.7 |
| easyDNS Technologies Inc. | 3 | 0.24% | 3 | 4654.3 |
| FastWebServer Internet Services Inc. | 2 | 0.16% | 2 | 3029.5 |
| CanSpace Solutions Inc. | 1 | 0.08% | 1 | 549 |

#### 2026-08

- **Sessions covered:** 3  (2026-08-05 → 2026-08-26)
- **Total domains registered:** 838
- **Avg domains/session:** 279.3
- **Unique registrars (ever active):** 11
- **Avg registrars/session:** 8.7
- **Market concentration HHI:** 4,338.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 505 | 60.26% | 3 | 11862.8 |
| BareMetal.com inc | 216 | 25.78% | 3 | 20684.8 |
| MyID.ca INC. | 34 | 4.06% | 3 | 1924.2 |
| Webnames.ca Inc. | 30 | 3.58% | 3 | 77406.9 |
| Register.ca Inc. | 22 | 2.63% | 3 | 1204.8 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 20 | 2.39% | 3 | 46853.3 |
| Grape Inc. | 4 | 0.48% | 2 | 6010.5 |
| CanSpace Solutions Inc. | 3 | 0.36% | 2 | 2473 |
| Namespro Solutions Inc. | 2 | 0.24% | 2 | 23856 |
| DomainePlus.com (3612040 CANADA inc.) | 1 | 0.12% | 1 | 75 |
| PlanetHoster | 1 | 0.12% | 1 | 418 |

#### 2026-09

- **Sessions covered:** 5  (2026-09-02 → 2026-09-30)
- **Total domains registered:** 1,563
- **Avg domains/session:** 312.6
- **Unique registrars (ever active):** 12
- **Avg registrars/session:** 8.2
- **Market concentration HHI:** 4,042.4

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 903 | 57.77% | 5 | 13243.2 |
| BareMetal.com inc | 387 | 24.76% | 5 | 17715.3 |
| Webnames.ca Inc. | 131 | 8.38% | 5 | 189495.8 |
| Register.ca Inc. | 52 | 3.33% | 5 | 3348.2 |
| MyID.ca INC. | 45 | 2.88% | 5 | 1985.1 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 17 | 1.09% | 3 | 56901.7 |
| Grape Inc. | 16 | 1.02% | 4 | 3589.0 |
| DomainePlus.com (3612040 CANADA inc.) | 5 | 0.32% | 3 | 1829.8 |
| Namespro Solutions Inc. | 3 | 0.19% | 2 | 7705.8 |
| CanSpace Solutions Inc. | 2 | 0.13% | 2 | 4273 |
| FastWebServer Internet Services Inc. | 1 | 0.06% | 1 | 5091 |
| PlanetHoster | 1 | 0.06% | 1 | 394 |

#### 2026-10

- **Sessions covered:** 4  (2026-10-07 → 2026-10-28)
- **Total domains registered:** 1,352
- **Avg domains/session:** 338.0
- **Unique registrars (ever active):** 11
- **Avg registrars/session:** 8.5
- **Market concentration HHI:** 4,093.4

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 773 | 57.17% | 4 | 13461.2 |
| BareMetal.com inc | 376 | 27.81% | 4 | 13765.9 |
| Webnames.ca Inc. | 67 | 4.96% | 4 | 93696.1 |
| MyID.ca INC. | 55 | 4.07% | 3 | 80618.1 |
| Register.ca Inc. | 35 | 2.59% | 4 | 3381.2 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 19 | 1.41% | 4 | 78761.1 |
| Grape Inc. | 17 | 1.26% | 4 | 2907.5 |
| FastWebServer Internet Services Inc. | 4 | 0.3% | 3 | 2516.5 |
| DomainePlus.com (3612040 CANADA inc.) | 3 | 0.22% | 2 | 2500.2 |
| CanSpace Solutions Inc. | 2 | 0.15% | 1 | 11312.5 |
| PlanetHoster | 1 | 0.07% | 1 | 500 |

#### 2026-11

- **Sessions covered:** 4  (2026-11-04 → 2026-11-25)
- **Total domains registered:** 1,250
- **Avg domains/session:** 312.5
- **Unique registrars (ever active):** 10
- **Avg registrars/session:** 9.2
- **Market concentration HHI:** 3,760.5

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 652 | 52.16% | 4 | 11564.4 |
| BareMetal.com inc | 392 | 31.36% | 4 | 13555.2 |
| Webnames.ca Inc. | 65 | 5.2% | 4 | 89848.2 |
| Register.ca Inc. | 44 | 3.52% | 4 | 2847.2 |
| MyID.ca INC. | 37 | 2.96% | 4 | 3873.1 |
| Grape Inc. | 29 | 2.32% | 4 | 3219.1 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 20 | 1.6% | 4 | 67645.2 |
| DomainePlus.com (3612040 CANADA inc.) | 5 | 0.4% | 4 | 1425.2 |
| easyDNS Technologies Inc. | 4 | 0.32% | 3 | 8169.8 |
| FastWebServer Internet Services Inc. | 2 | 0.16% | 2 | 49 |

#### 2026-12

- **Sessions covered:** 2  (2026-12-02 → 2026-12-09)
- **Total domains registered:** 687
- **Avg domains/session:** 343.5
- **Unique registrars (ever active):** 8
- **Avg registrars/session:** 7
- **Market concentration HHI:** 4,580.7

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 427 | 62.15% | 2 | 13139.8 |
| BareMetal.com inc | 180 | 26.2% | 2 | 12135.9 |
| Register.ca Inc. | 25 | 3.64% | 2 | 2263.4 |
| Webnames.ca Inc. | 23 | 3.35% | 2 | 79605.1 |
| Grape Inc. | 12 | 1.75% | 2 | 1418.1 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 12 | 1.75% | 2 | 103384.3 |
| MyID.ca INC. | 7 | 1.02% | 1 | 4418.1 |
| FastWebServer Internet Services Inc. | 1 | 0.15% | 1 | 5003 |


---

## Data & Files

| Path | Description |
|------|-------------|
| `data/YYYY/MM/DD.json` | Raw API response for each session |
| `tally.json` | Machine-readable aggregate statistics |
| `charts/` | Auto-generated visualizations (PNG) |
| `README.md` | This file — auto-generated each week |

---

## Metrics Glossary

| Metric | Description |
|--------|-------------|
| **Market Share %** | Percentage of session domains captured by a registrar |
| **HHI (Herfindahl-Hirschman Index)** | Market concentration; 10,000 = monopoly, <1,500 = competitive |
| **Capture Latency (ms)** | Milliseconds from session open (19:00:00.000 UTC) to domain registration timestamp |
| **Session Duration (ms)** | Time elapsed between the first and last domain captured in a session |
| **P95 Latency** | 95th-percentile capture latency — 95% of captures happened at or below this value |
| **StdDev Latency** | Standard deviation of capture latencies; lower = more consistent timing |
| **Session Presence %** | Share of sessions in which a registrar captured at least one domain |
| **Mean of Means Latency** | Average of per-session mean latencies across multiple sessions |
| **Timing Distribution** | Histogram of domain captures bucketed by second offset from session open |
| **Registration Rate %** | Fraction of released domains that were actually registered in the session |
