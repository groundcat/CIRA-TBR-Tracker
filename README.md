# CIRA TBR Tracker

> Automated archive and analytics for CIRA **To-Be-Released (TBR)** `.CA` domain
> drop sessions. Updated every **Wednesday ≈ 19:30 UTC** via GitHub Actions.

**Last updated:** 2026-12-03 &nbsp;|&nbsp; **Total sessions tracked:** 33

---

## What is TBR?

CIRA releases expired `.CA` domains every **Wednesday at 19:00 UTC** via a
first-come, first-served process. Whichever registrar submits a registration
request first wins the domain (one connection, one request per 5 s per registrar).

Capture latency is measured from the official session open at **19:00:00.000 UTC**.

---

## Last Session

- **Date:** 2026-12-02
- **Domains released:** 385
- **Domains registered:** 385
- **Registration rate:** 100.0%
- **Unique registrars:** 7
- **Session duration:** 113,250 ms
- **Market concentration (HHI):** 5,392.3

**Capture latency across all registrars:**
- Min: 2 ms | Median: 12889 ms | Mean: 14393.5 ms | P95: 26891 ms | Max: 113252 ms

**Per-registrar latency breakdown:**

| Registrar | Domains | Min (ms) | Median (ms) | Mean (ms) | P95 (ms) | Max (ms) | StdDev (ms) |
|-----------|--------:|---------:|------------:|----------:|---------:|---------:|------------:|
| WHC Online Solutions Inc. | 267 | 43 | 15384 | 14963.3 | 26900 | 30035 | 8321.8 |
| BareMetal.com inc | 92 | 2 | 11672 | 11857.6 | 21040 | 21546 | 6255.7 |
| Register.ca Inc. | 9 | 9 | 98 | 290.1 | 1757 | 1757 | 562.0 |
| MyID.ca INC. | 7 | 56 | 4979 | 4418.1 | 5670 | 5670 | 1943.3 |
| Webnames.ca Inc. | 5 | 6865 | 83032 | 62714.8 | 113252 | 113252 | 49737.1 |
| Grape Inc. | 4 | 9 | 16 | 102.2 | 368 | 368 | 177.2 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 1 | 107859 | 107859 | 107859 | 107859 | 107859 | 0 |

**Timing distribution (captures by second offset from 19:00:00 UTC):**

| Offset (s) | Domains Captured |
|-----------:|-----------------:|
| +0 | 34 |
| +1 | 13 |
| +2 | 1 |
| +3 | 1 |
| +4 | 13 |
| +5 | 29 |
| +6 | 26 |
| +7 | 4 |
| +8 | 1 |
| +9 | 11 |
| +10 | 21 |
| +11 | 31 |
| +12 | 11 |
| +14 | 9 |
| +15 | 19 |
| +16 | 29 |
| +17 | 8 |
| +18 | 2 |
| +19 | 4 |
| +20 | 25 |
| +21 | 31 |
| +22 | 6 |
| +23 | 2 |
| +24 | 1 |
| +25 | 15 |
| +26 | 24 |
| +27 | 5 |
| +28 | 3 |
| +30 | 2 |
| +83 | 1 |
| +98 | 1 |
| +107 | 1 |
| +113 | 1 |

![Last Session Market Share](charts/last_session_market_share.png)


![Last Session Latency Distribution](charts/last_session_latency_histogram.png)


![Last Session Latency by Registrar](charts/last_session_latency_by_registrar.png)


![Last Session Timing Distribution](charts/last_session_timing_distribution.png)


---

## Rolling Windows

### Last 4 Sessions

- **Sessions covered:** 4  (2026-11-11 → 2026-12-02)
- **Total domains registered:** 1,365
- **Avg domains/session:** 341.2
- **Unique registrars (ever active):** 10
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,276.4

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 800 | 58.61% | 4 | 12953.4 |
| BareMetal.com inc | 388 | 28.42% | 4 | 12870.7 |
| Webnames.ca Inc. | 48 | 3.52% | 4 | 75068.6 |
| Register.ca Inc. | 41 | 3.0% | 4 | 1870.0 |
| MyID.ca INC. | 32 | 2.34% | 4 | 3555.4 |
| Grape Inc. | 30 | 2.2% | 4 | 1992.0 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 18 | 1.32% | 4 | 91766.2 |
| DomainePlus.com (3612040 CANADA inc.) | 3 | 0.22% | 3 | 354.7 |
| easyDNS Technologies Inc. | 3 | 0.22% | 2 | 11575.2 |
| FastWebServer Internet Services Inc. | 2 | 0.15% | 2 | 49 |

![Last 4 Sessions Market Share](charts/last_4_sessions_market_share.png)


---

### Last ~6 Months (26 Weeks)

- **Sessions covered:** 25  (2026-06-10 → 2026-12-02)
- **Total domains registered:** 7,259
- **Avg domains/session:** 290.4
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,137.8

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 4,230 | 58.27% | 25 | 11931.9 |
| BareMetal.com inc | 1,908 | 26.28% | 25 | 15234.6 |
| Webnames.ca Inc. | 346 | 4.77% | 25 | 102647.8 |
| MyID.ca INC. | 294 | 4.05% | 24 | 14170.6 |
| Register.ca Inc. | 214 | 2.95% | 25 | 2855.6 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 112 | 1.54% | 23 | 56249.8 |
| Grape Inc. | 86 | 1.18% | 20 | 3134.2 |
| DomainePlus.com (3612040 CANADA inc.) | 23 | 0.32% | 15 | 3144.2 |
| PlanetHoster | 11 | 0.15% | 9 | 538.9 |
| Namespro Solutions Inc. | 11 | 0.15% | 8 | 25808.1 |
| FastWebServer Internet Services Inc. | 9 | 0.12% | 8 | 2349.7 |
| CanSpace Solutions Inc. | 8 | 0.11% | 6 | 4225.6 |
| easyDNS Technologies Inc. | 7 | 0.1% | 6 | 6412.1 |

![Last 26 Weeks Market Share](charts/last_26_weeks_market_share.png)


---

### Last 52 Weeks

- **Sessions covered:** 33  (2026-04-15 → 2026-12-02)
- **Total domains registered:** 9,034
- **Avg domains/session:** 273.8
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,223.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 5,367 | 59.41% | 33 | 11476.8 |
| BareMetal.com inc | 2,294 | 25.39% | 33 | 14339.5 |
| Webnames.ca Inc. | 414 | 4.58% | 33 | 98825.9 |
| MyID.ca INC. | 376 | 4.16% | 31 | 13067.1 |
| Register.ca Inc. | 244 | 2.7% | 30 | 2892.4 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 127 | 1.41% | 29 | 51241.1 |
| Grape Inc. | 99 | 1.1% | 27 | 2523.9 |
| DomainePlus.com (3612040 CANADA inc.) | 36 | 0.4% | 22 | 3040.1 |
| Namespro Solutions Inc. | 23 | 0.25% | 13 | 24380.5 |
| PlanetHoster | 20 | 0.22% | 14 | 1166.9 |
| easyDNS Technologies Inc. | 15 | 0.17% | 11 | 10176.0 |
| CanSpace Solutions Inc. | 10 | 0.11% | 8 | 63125.8 |
| FastWebServer Internet Services Inc. | 9 | 0.1% | 8 | 2349.7 |

![Last 52 Weeks Market Share](charts/last_52_weeks_market_share.png)


---

## All Time

- **Sessions covered:** 33  (2026-04-15 → 2026-12-02)
- **Total domains registered:** 9,034
- **Avg domains/session:** 273.8
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,223.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 5,367 | 59.41% | 33 | 11476.8 |
| BareMetal.com inc | 2,294 | 25.39% | 33 | 14339.5 |
| Webnames.ca Inc. | 414 | 4.58% | 33 | 98825.9 |
| MyID.ca INC. | 376 | 4.16% | 31 | 13067.1 |
| Register.ca Inc. | 244 | 2.7% | 30 | 2892.4 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 127 | 1.41% | 29 | 51241.1 |
| Grape Inc. | 99 | 1.1% | 27 | 2523.9 |
| DomainePlus.com (3612040 CANADA inc.) | 36 | 0.4% | 22 | 3040.1 |
| Namespro Solutions Inc. | 23 | 0.25% | 13 | 24380.5 |
| PlanetHoster | 20 | 0.22% | 14 | 1166.9 |
| easyDNS Technologies Inc. | 15 | 0.17% | 11 | 10176.0 |
| CanSpace Solutions Inc. | 10 | 0.11% | 8 | 63125.8 |
| FastWebServer Internet Services Inc. | 9 | 0.1% | 8 | 2349.7 |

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

- **Sessions covered:** 33  (2026-04-15 → 2026-12-02)
- **Total domains registered:** 9,034
- **Avg domains/session:** 273.8
- **Unique registrars (ever active):** 13
- **Avg registrars/session:** 8.8
- **Market concentration HHI:** 4,223.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 5,367 | 59.41% | 33 | 11476.8 |
| BareMetal.com inc | 2,294 | 25.39% | 33 | 14339.5 |
| Webnames.ca Inc. | 414 | 4.58% | 33 | 98825.9 |
| MyID.ca INC. | 376 | 4.16% | 31 | 13067.1 |
| Register.ca Inc. | 244 | 2.7% | 30 | 2892.4 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 127 | 1.41% | 29 | 51241.1 |
| Grape Inc. | 99 | 1.1% | 27 | 2523.9 |
| DomainePlus.com (3612040 CANADA inc.) | 36 | 0.4% | 22 | 3040.1 |
| Namespro Solutions Inc. | 23 | 0.25% | 13 | 24380.5 |
| PlanetHoster | 20 | 0.22% | 14 | 1166.9 |
| easyDNS Technologies Inc. | 15 | 0.17% | 11 | 10176.0 |
| CanSpace Solutions Inc. | 10 | 0.11% | 8 | 63125.8 |
| FastWebServer Internet Services Inc. | 9 | 0.1% | 8 | 2349.7 |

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

- **Sessions covered:** 1  (2026-12-02 → 2026-12-02)
- **Total domains registered:** 385
- **Avg domains/session:** 385.0
- **Unique registrars (ever active):** 7
- **Avg registrars/session:** 7
- **Market concentration HHI:** 5,392.3

| Registrar | Domains | Share | Sessions Active | Mean Latency (ms) |
|-----------|--------:|------:|----------------:|------------------:|
| WHC Online Solutions Inc. | 267 | 69.35% | 1 | 14963.3 |
| BareMetal.com inc | 92 | 23.9% | 1 | 11857.6 |
| Register.ca Inc. | 9 | 2.34% | 1 | 290.1 |
| MyID.ca INC. | 7 | 1.82% | 1 | 4418.1 |
| Webnames.ca Inc. | 5 | 1.3% | 1 | 62714.8 |
| Grape Inc. | 4 | 1.04% | 1 | 102.2 |
| 8648255 CANADA LTD. O/A Dynadot LLC | 1 | 0.26% | 1 | 107859 |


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
