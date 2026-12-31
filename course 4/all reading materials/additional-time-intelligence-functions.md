# Additional Time Intelligence Functions

**Source:** [Additional time intelligence functions | Coursera](https://www.coursera.org/learn/data-modeling-in-power-bi/supplement/OYlhx/additional-time-intelligence-functions)

Time intelligence functions are a crucial element of data analysis in DAX and Power BI. They are used to perform calculations over different periods and are particularly useful for trend analysis, forecasting, and performance comparison.

---

## Function Categories

1. **Time comparison functions:** Compare one date or time to another (e.g., comparing total revenue with revenue from the last quarter).
2. **Aggregate functions:** Show year-to-date, month-to-date, or similar running aggregations.
3. **Information functions:** Provide snapshots of information, like a month-opening or year-end balance (especially important in financial management).

---

## Quick Reference Table

| Function | Related Functions | Description |
| :--- | :--- | :--- |
| `PREVIOUSYEAR` | `PREVIOUSMONTH`, `PREVIOUSQUARTER`, `PREVIOUSDAY` | Returns all dates from the previous year; used for Y-o-Y (Year Over Year) comparisons and historical evaluation. |
| `NEXTYEAR` | `NEXTMONTH`, `NEXTQUARTER`, `NEXTDAY` | Forward-looking counterpart to `PREVIOUSYEAR`; returns a table of all dates in the next year based on the first date in the current context. |
| `TOTALYTD` | — | Aggregates values from the beginning of the year (e.g., January 1st) to the specified date. |
| `DATESBETWEEN` | — | Returns a table containing all dates between a specified start date and end date. |
| `PARALLELPERIOD` | — | Returns a set of dates separated from those in the specified column by a specific interval (year, quarter, or month). |
| `SAMEPERIODLASTYEAR` | — | Compares the value for the same period in the previous year; frequently used for YoY comparisons in retail and e-commerce. |
| `CLOSINGBALANCEYEAR` | — | Evaluates an expression at the last date of the year in the current context. |

---

## Functions, Syntax & Examples

### 1. `PREVIOUSYEAR`
Returns all dates from the previous year. Instrumental when making **Y-o-Y (Year Over Year)** comparisons and for historical evaluation of data. Other functions in this group include `PREVIOUSMONTH`, `PREVIOUSQUARTER`, and `PREVIOUSDAY`.

```dax
PREVIOUSYEAR(<dates>[,<year_end_date>])
```

- `<dates>`: A column containing dates.
- `<year_end_date>`: An optional parameter that defines the year-end date.

**Example:** Adventure Works can use the `PREVIOUSMONTH` function to compare this month's sales with those of the previous month to reveal short-term trends or the immediate impact of business strategy changes.

---

### 2. `NEXTYEAR`
The forward-looking counterpart to `PREVIOUSYEAR`. Other functions in this group include `NEXTMONTH`, `NEXTQUARTER`, and `NEXTDAY`. Used in projections and forecasts. Returns a table containing a column of all dates in the next year, based on the first date in the dates column in the current context.

```dax
NEXTYEAR(<dates>[,<year_end_date>])
```

- `<dates>`: A column containing dates.
- `<year_end_date>`: An optional parameter that defines the year-end date.

**Example:** If Adventure Works has monthly sales targets for its sales team, it could use `NEXTMONTH` to project whether the team is on track to meet those goals based on the current month's data.

---

### 3. `TOTALYTD`
Aggregates values from the beginning of the year (e.g., January 1st) to the specified date.

```dax
TOTALYTD(<expression>, <dates>, [, <filter>][, <year_end_date>])
```

- `<expression>`: Returns a scalar value.
- `<dates>`: The date column (in this lesson, Power BI's default `date` dimension).
- `<filter>` and `<year_end_date>`: Optional parameters.

**Example:** Adventure Works wants to evaluate its real-time sales performance and calculates `YTDSales` from the `Total sales` column of the `Sales` table using `TOTALYTD`.

---

### 4. `DATESBETWEEN`
Returns a table containing all dates between a specified start date and an end date.

```dax
DATESBETWEEN(<dates>, <start_date>, <end_date>)
```

- `<dates>`: The column containing the dates.
- `<start_date>`: The date expression at the start of the calculation.
- `<end_date>`: The date expression that contains the last date for the calculation.

**Example:** Adventure Works wants to evaluate its summer sales using `DATESBETWEEN` with June 1, 2018 as the start date and August 31, 2018 as the end date.

---

### 5. `PARALLELPERIOD`
Returns a set of dates separated from those in the specified column by specific intervals (days, months, quarters, or years). Often used to compare periods from previous years.

```dax
PARALLELPERIOD(<dates>, <number_of_intervals>, <interval>)
```

- `<dates>`: The column containing the dates.
- `<number_of_intervals>`: An integer value defining the number of intervals to add or subtract from the date.
- `<interval>`: The unit of time to shift the date (`year`, `quarter`, or `month`).

**Example:** Adventure Works can use `PARALLELPERIOD` to compare this year's sales with those from two years ago to identify successful strategies, customer growth, or stagnation.

---

### 6. `SAMEPERIODLASTYEAR`
Compares the value for the same period in the previous year. Frequently used in retail and e-commerce for year-over-year (YoY) comparisons.

```dax
SAMEPERIODLASTYEAR(<dates>)
```

**Example:** Adventure Works compares Q2 sales of this year with the same period last year to highlight seasonal trends, marketing campaign effectiveness, and overall business health.

---

### 7. `CLOSINGBALANCEYEAR`
Evaluates the expression at the last date of the year in the current context.

```dax
CLOSINGBALANCEYEAR(<expression>, <dates>[,<filter>][,<year_end_date>])
```

- `<expression>`: An expression that returns a scalar value.
- `<dates>`: A column containing dates.
- `<filter>`: An optional expression specifying a filter to apply to the current context.
- `<year_end_date>`: An optional parameter that defines the year-end date.

**Example:** Adventure Works uses `CLOSINGBALANCEYEAR` to compute the year-end inventory for each product in categories and subcategories to help plan its supply chain.
