# LEGO Price Dashboard | دليل أسعار ليغو

A Power BI dashboard that answers one question: **how much does a LEGO set cost for a child's age?**

لوحة Power BI تجاوب على سؤال واحد: **كم يكلّف ليغو مناسب لعمر طفلك؟**

![Dashboard](images/dashboard.png)

## Key findings | أهم النتائج

Median US retail price by recommended minimum age, across 4,290 sets released 1992–2022:

| Age group | Median price (USD) |
|---|---|
| 1–3 | $24.99 |
| 4–5 | $14.99 |
| 6–8 | $24.99 |
| 9–12 | $69.99 |
| 13+ | $169.99 |

- Sets for ages 1–3 have a higher median price than sets for ages 4–5.
- 46.5% of the sets cost less than $20.
- The mean price ($45.34) is well above the median ($24.99), because a small number of expensive sets pull it up. That is why the dashboard leads with the median.

<div dir="rtl">

- ليغو عمر 1–3 أغلى من ليغو عمر 4–5.
- 46.5% من المجموعات سعرها أقل من 20 دولار.
- المتوسط (45.34$) أعلى بكثير من الوسيط (24.99$) بسبب مجموعات قليلة غالية، وعشان كذا اعتمدت اللوحة على الوسيط.

</div>

![Median price by age group](images/price-by-age.png)

## Data and method | البيانات والطريقة

- **Source:** [LEGO Sets, Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/lego-sets) (collected from Brickset).
- The original file has 18,457 rows. Price is missing in about 62% of them and minimum age in about 63%.
- Kept only sets in the `Normal` category that have both a US retail price and a minimum age: 4,290 sets.
- Grouped sets by their recommended *minimum* age.

## Main measures | أهم المعادلات

`AgeChoice` is the table behind the age filter. Each measure includes every set whose minimum age is at or below the selected age.

```dax
MedianUSD =
VAR AgeLimit = MAX ( 'AgeChoice'[Age] )
RETURN
    CALCULATE ( MEDIAN ( 'Sets'[Price] ), KEEPFILTERS ( 'Sets'[MinAge] <= AgeLimit ) )

Eligible =
VAR AgeLimit = MAX ( 'AgeChoice'[Age] )
RETURN
    CALCULATE ( COUNTROWS ( 'Sets' ), KEEPFILTERS ( 'Sets'[MinAge] <= AgeLimit ) )

Under20 =
DIVIDE (
    COALESCE ( CALCULATE ( [Eligible], KEEPFILTERS ( 'Sets'[Price] < 20 ) ), 0 ),
    [Eligible]
)
```

## How to open | طريقة الفتح

1. Download `lego-price-dashboard.pbix`.
2. Open it in Power BI Desktop (free, Windows).
3. Choose an age, price band, theme or year from the filters.

## Limitations | حدود المشروع

- Prices are historical US prices at release, not adjusted for inflation, and may differ from today's prices.
- Sets with no recorded price or age are excluded, so the results do not cover every LEGO set.
- Pictures in the dashboard are illustrative.

## Tools | الأدوات

Google Sheets · Power BI

---

This is an independent learning project. LEGO® is a trademark of the LEGO Group, which does not sponsor, authorize or endorse it.
