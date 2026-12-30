# Power BI Statistical Functions Cheatsheet

**Source:** [Statistical functions cheatsheet | Coursera](https://www.coursera.org/learn/data-modeling-in-power-bi/supplement/kcUHz/statistical-functions-cheatsheet)

A complete reference of all **16 statistical DAX functions** covered on the page (6 core functions and 10 related functions), with brief descriptions and the DAX examples provided on the page.

## Quick Reference Table

| Function | Category | Description |
| :--- | :--- | :--- |
| `AVERAGE` | Core | Calculates the arithmetic mean of all numbers in a dataset to find central tendency. |
| `AVERAGEX` | Related to `AVERAGE` | Calculates the arithmetic mean of a set of expressions evaluated over a table. |
| `AVERAGEA` | Related to `AVERAGE` | Returns the arithmetic mean of values in a column, handling text and non-numeric values (returns blank if no rows). |
| `MEDIAN` | Core | Returns the middle value of a sorted numeric column (average of the two middle values for an even count); less affected by outliers. |
| `COUNT` | Core | Counts the number of rows in a column or table (returns blank if no rows are found). |
| `COUNTA` | Related to `COUNT` | Counts non-empty cells in a column, including numbers, text, dates, and logical values. |
| `COUNTAX` | Related to `COUNT` | Iterates through a table and counts non-blank results from evaluating an expression. |
| `COUNTBLANK` | Related to `COUNT` | Counts the number of blank cells in a column (returns blank if none match). |
| `COUNTROWS` | Related to `COUNT` | Counts the number of rows in a specified table or a table defined by an expression. |
| `DISTINCTCOUNT` | Core | Counts the number of unique values in a column of any data type (returns `BLANK` if no rows are found). |
| `MIN` | Core | Returns the smallest value in a column or between two scalar expressions. |
| `MINA` | Related to `MIN` | Returns the smallest value in a column without ignoring text and logical values (`TRUE` = 1, `FALSE` = 0). |
| `MINX` | Related to `MIN` | Returns the smallest value resulting from evaluating an expression for each row of a table. |
| `MAX` | Core | Returns the largest value in a column or the larger value between two scalar expressions. |
| `MAXA` | Related to `MAX` | Returns the largest value in a column without ignoring text and logical values; supports date columns. |
| `MAXX` | Related to `MAX` | Evaluates an expression for each row of a table and returns the largest value. |

---

## Functions & DAX Examples

### 1. AVERAGE
Also known as the mean, sums up all the numbers in a dataset and divides by the total count of numbers. Frequently used to identify a central tendency in a dataset.

```dax
Avg. Of Quantities Sold = AVERAGE (Sales [Quantity])
```

#### Related Functions

* **AVERAGEX** — Calculates the average (arithmetic mean) of a set of expressions evaluated over a table.
  ```dax
  = AVERAGEX (Sales, Sales [Quantity] * Sales [Price])
  ```

* **AVERAGEA** — Returns the average (arithmetic mean) of values in a column, handling text and non-numeric values. Returns a blank when there are no rows to aggregate.
  ```dax
  = AVERAGEA([Amount])
  ```

---

### 2. MEDIAN
Calculates the middle value in a set of numbers sorted in ascending order (or the average of the two middle numbers for an even count). Less affected by outliers and extreme values than `AVERAGE`. Only supports numeric data types (dates, logical values, and text are not supported).

```dax
Median Customer Age = MEDIAN(Customers [Age])
```

---

### 3. COUNT
Counts the number of rows in a column or table. The only argument is the column; returns a blank if no rows are found.

```dax
Number of Customers = COUNT([CustomerID])
```

#### Related Functions

* **COUNTA** — Counts the number of non-empty cells in a column, including numeric values, text, dates, and logical values.
  ```dax
  = COUNTA ('Reseller' [Phone])
  ```

* **COUNTAX** — Iterates through the rows in a table and counts rows where the specified expression results in a non-blank value.
  ```dax
  COUNTAX(<table>, <expression>) = COUNTAX (FILTER (Reseller, [Status] = "Active"), [Phone])
  ```

* **COUNTBLANK** — Counts the number of blank cells in a column. Returns blanks if no rows meet the condition.
  ```dax
  = COUNTBLANK (Reseller [BankName])
  ```

* **COUNTROWS** — Counts the number of rows in the specified table or a table defined by an expression.
  ```dax
  = COUNTROWS(['Orders'])
  ```
  ```dax
  = COUNTROWS(RELATEDTABLE(ResellerSales))
  ```

---

### 4. DISTINCTCOUNT
Counts the number of unique values in a column of any data type. Returns `BLANK` when no rows are found.

```dax
Number of distinct Customers = DISTINCTCOUNT([CustomerID])
```

---

### 5. MIN
Identifies the smallest value in a column or between two scalar expressions, providing an overview of the range of your data.

```dax
Minimum Reseller Margin = MIN([Reseller Margin])
```

#### Related Functions

* **MINA** — Returns the smallest value in a column without ignoring logical values and text. Considers `TRUE` as `1` and `FALSE` as `0`.
  ```dax
  = MINA (Sales [Freight])
  ```

* **MINX** — Returns the smallest value resulting from evaluating an expression for each row of a table or table expression.
  ```dax
  = MINX (FILTER (Sales, [SalesTerritoryKey] = 5), [Freight])
  ```

---

### 6. MAX
Identifies the largest value in a column or the larger value between two scalar expressions.

```dax
Max Sales Amount = MAX (Sales [Sales Amount])
```

#### Related Functions

* **MAXA** — Returns the largest value in a column without ignoring logical values and text; can also be used in a date column.
  ```dax
  = MAXA([Margin])
  ```
  *(Note: the source page omits the closing parenthesis: `= MAXA([Margin]`.)*

* **MAXX** — Evaluates an expression for each table row and returns the largest value.
  ```dax
  = MAXX (Sales, Sales [TaxAmt] + Sales [Freight])
  ```
