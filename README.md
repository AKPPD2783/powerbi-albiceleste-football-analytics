# Albiceleste Analytics — Argentina's Road to Glory
### 2022 FIFA World Cup | Player Performance & Squad Intelligence

## Project Overview
Albiceleste Analytics is an interactive sports business intelligence project examining Argentina's performance during its successful 2022 FIFA World Cup campaign.

Developed using Microsoft Power BI, Power Query and DAX, the project evaluates individual player contributions, attacking and defensive performance, squad composition and player involvement.

The solution includes six analytical dashboard pages, dynamic player comparisons, positional benchmarks, interactive filtering and individual player drill-through functionality.
| Order | Section | Visual content |
|---:|---|---|
| 01 | Project title and badges | Technology badges |
| 02 | Executive summary | Dashboard hero screenshot |
| 03 | Project at a glance | KPI table |
| 04 | Table of contents | Clickable navigation |
| 05 | Business problem | Text |
| 06 | Analytical objectives | Text |
| 07 | Dataset overview | Data dictionary |
| 08 | Tools and technologies | Technology table |
| 09 | Data preparation | Power Query screenshot |
| 10 | Semantic model | Model view screenshot |
| 11 | DAX measures | Formatted code |
| 12 | Dashboard walkthrough | Six screenshots |
| 13 | Interactive player comparison | GIF or live demonstration |
| 14 | Key findings | Statistical tables |
| 15 | Tactical observations | Analytical commentary |
| 16 | Limitations | Methodology notes |
| 17 | Image credits and licensing | Attribution links |
| 18 | Author and contact | Professional links |

## Tournament at a glance
| Performance indicator | Result |
|---|---:|
| Squad size | 26 |
| Players used | 24 |
| Squad utilization | 92.31% |
| Goals scored | 15 |
| Assists provided | 8 |
| Combined goal contributions | 23 |
| Clubs represented | 18 |
| Different goalscorers | 6 |
| Top goalscorer | Lionel Messi |
| Tournament outcome | Champions 🏆 |

These statistics are based on the supplied sample workbook.

## Recommended content
Football analysts, coaches and recruitment departments require accessible analytical tools to evaluate player contributions across multiple performance dimensions.

Traditional statistics tables can make it difficult to identify performance patterns, compare players within the same position and communicate findings to coaching staff.

This project transforms player performance data into an interactive sports analytics platform designed to support exploratory performance assessment and player benchmarking.

### Analytical questions
- Which players contributed the most goals and assists?
- How concentrated was Argentina's attacking output?
- Which players recorded the highest defensive activity rates?
- How did midfielders contribute defensively?
- Which players demonstrated the highest dribbling rates?
- How extensively was the squad utilized?
- Which clubs contributed the most players?
- How do selected players compare across multiple performance metrics?

## Dashboard Screenshots
### 01 - Tournament Overview
The Tournament Overview provides a consolidated summary of Argentina's squad composition, attacking contributions and tournament participation through interactive KPI cards and performance visualizations.

<img width="1442" height="809" alt="tournament-overview" src="https://github.com/user-attachments/assets/b5e6e48c-74f8-46de-92b1-ed3b68ba0f80" />

### 02 - Attacking Intelligence

<img width="1441" height="809" alt="attacking-intelligence" src="https://github.com/user-attachments/assets/07ca3a52-7fd0-47e0-8c6c-88697f409d25" />

| Player | Goals | Assists | Contributions |
|---|---:|---:|---:|
| Lionel Messi | 7 | 3 | 10 |
| Julian Alvarez | 4 | 0 | 4 |
| Angel Di Maria | 1 | 1 | 2 |
| Enzo Fernandez | 1 | 1 | 2 |
| Alexis Mac Allister | 1 | 1 | 2 |
| Nahuel Molina | 1 | 1 | 2 |

#### Analytical observations
- Messi scored 46.67% of Argentina's goals.
- Messi and Alvarez accounted for 73.33% of the team's goals.
- Forwards scored 80% of all goals.
- Di Maria recorded the highest dribbling rate at 6.83 per 90 minutes.

### 03 - Defensive Intelligence

<img width="1439" height="809" alt="defensive-intelligence" src="https://github.com/user-attachments/assets/411d43ba-c976-4740-9534-f549dd53b3a7" />

| Performance metric | Player | Result |
|---|---|---:|
| Tackles per 90 | Leandro Paredes | 4.02 |
| Interceptions per 90 | Exequiel Palacios | 3.83 |
| Duels won per 90 | Leandro Paredes | 9.24 |

#### Analytical commentary
Leandro Paredes recorded the highest tackling and duel-winning rates in the dataset, highlighting the defensive contribution of Argentina's midfield. Exequiel Palacios recorded the highest interception rate, although his three appearances warrant caution when interpreting the result.

### 04 - Squad Analytics

<img width="1441" height="809" alt="squad-analytics" src="https://github.com/user-attachments/assets/97458574-f0bb-4a6c-8cd2-da88b1af75bd" />

| Position | Players | Squad share |
|---|---:|---:|
| Defenders | 9 | 34.62% |
| Midfielders | 7 | 26.92% |
| Forwards | 7 | 26.92% |
| Goalkeepers | 3 | 11.54% |

#### Analytical commentary
Argentina utilized 24 of its 26 registered players, representing a squad utilization rate of 92.31%. The squad contained players from 18 different clubs.

### 05 - Player Comparison

<img width="1440" height="809" alt="player-comparison" src="https://github.com/user-attachments/assets/bd608526-3e36-4b97-8733-04bdedaf133e" />

| Metric | Lionel Messi | Julian Alvarez |
|---|---:|---:|
| Appearances | 7 | 7 |
| Goals | 7 | 4 |
| Assists | 3 | 0 |
| Goal contributions | 10 | 4 |
| Dribbles per 90 | 3.78 | 0.58 |
| Tackles per 90 | 0.65 | 0.77 |
| Interceptions per 90 | 0.00 | 0.00 |
| Duels won per 90 | 6.39 | 1.93 |

| Comparison | Analytical purpose |
|---|---|
| Messi vs Di Maria | Attacking creativity and dribbling |
| Paredes vs Fernandez | Midfield defensive activity |
| Romero vs Otamendi | Central defensive performance |
| Acuna vs Tagliafico | Full-back performance |

### 06 - Player Profile

<img width="1439" height="809" alt="player-profile" src="https://github.com/user-attachments/assets/9b861600-702f-4c63-869c-8c8c28feea5c" />

The individual player profile provides a detailed performance assessment through Power BI drill-through functionality, allowing users to compare a selected player's statistics against positional averages.

### Power Query Editor

<img width="1916" height="987" alt="power-query-editor" src="https://github.com/user-attachments/assets/762a5115-75d4-411c-a67b-8de7ada784ad" />

### Semantic Model

<img width="1915" height="974" alt="semantic-model" src="https://github.com/user-attachments/assets/924dee49-5496-47ff-802a-f8472cf5aaa0" />

### DAX Calculations
#### Squad utilization
Utilisation =
DIVIDE(
    [Used],
    [Players]
)

#### Percentage of team goals
Goal share =
DIVIDE(
    [Goals scored],
    CALCULATE(
        [Goals scored],
        REMOVEFILTERS(Squad)
    )
)

#### Dynamic player selection
Name A =
SELECTEDVALUE(
    PickA[Player A],
    "Lionel Messi"
)

#### Personal benchmarking
Position mean =
VAR Pos =
    SELECTEDVALUE(Squad[Position])
RETURN
    CALCULATE(
        AVERAGEX(
            VALUES(Squad[Player]),
            [Output]
        ),
        REMOVEFILTERS(Squad),
        Squad[Position] = Pos,
        Squad[Apps] > 0
    )

### Case Study & Sample Data

[2022-FIFA-World-Cup-Performance-Sample-Data.xlsx](https://github.com/user-attachments/files/36799056/2022-FIFA-World-Cup-Performance-Sample-Data.xlsx)

[Albiceleste Case Study.pdf](https://github.com/user-attachments/files/36799045/Albiceleste.Case.Study.pdf)

### Connect with me!!

[LinkedIn](https://www.linkedin.com/in/andre-king-mfa-19b397104)

[GitHub](https://github.com/AKPPD2783)

[Email](mailto:dwayne10000@gmail.com)

---

If you found this project interesting, feel free to explore my other data analytics projects!
