# DAX FUNCTIONS

## Date/Time Functions
These functions in DAX are like date and time functions in Microsoft Excel. However, DAX functions are based on the datetime data types used by Microsoft SQL Server.

NOW(): The NOW function displays the current date and time on a worksheet or calculates a value based on the current date and time. It updates the value each time you open the worksheet.

*YEAR*(<date>): Returns the year of a date as a four-digit integer from the date column. You can add a column for a year from your date table.

*MONTH*(<date>): Returns the month of a date as a number (1 - 12).

# Logical Functions
These functions evaluate logical conditions and return true or false values.

*IF*(<logical_test>, <value_if_true>, <value_if_false>): Returns one value if a condition is true and another value if it is false.

*AND*(<logical1>, <logical2>): Returns TRUE if all its arguments are TRUE; returns FALSE if one or more argument is FALSE.

*OR*(<logical1>, <logical2>): Returns TRUE if any argument is TRUE; returns FALSE if all arguments are FALSE.

*NOT*(<logical>): Reverses the logic of its argument.

## Aggregation Functions
These functions perform aggregations. Commonly these functions create sums and averages and find minimum and maximum values. You can also filter a column in DAX based on related tables, before creating aggregations. Common aggregation functions are:

COUNT(<column>): Returns the count, or total, of all rows in a column.

SUM(<column>): Returns the sum of all values in a column.

AVERAGE(<column>): Returns the average of all values in a column.

MIN(<column>): Returns the smallest value in a column.

MAX(<column>): Returns the largest value in a column.

## Time Intelligence Functions
These functions create calculations using built-in knowledge of calendars and dates. You can build meaningful comparisons across comparable periods for sales, inventory, and so on using time and date ranges combined with aggregations or calculations.

**SAMEPERIODLASTYEAR**(<dates>): Returns a parallel period calculated against the dates provided.

**DATESYTD**(<dates>): Returns dates from the beginning of the year until the last date in the dates column provided.

**DATESMTD**(<dates>): Returns dates from the beginning of the month until the last date in the provided dates column.

**DATESQTD**(<dates>): Returns dates from the beginning of the quarter until the last date in the provided dates column.

**EDATE**(<start_date>, <months>): Returns the date that is a specified number of months before or after the start date.

## Statistical Functions
These functions calculate values related to statistical distributions and probability, such as standard deviation and number of permutations. Common statistical functions are:

**STDEV.P**(<ColumnName>): Returns the standard deviation of the entire population.

MEDIAN(<column>): Returns the median of numbers in a column.

**RANKX**(<table>, <expression>[, <value>[, <order>[, <ties>]]]): Returns the ranking of a number in a list of numbers for each row in the table argument.

## Relational Functions
These functions are for managing and utilizing relationships between tables. For example, you can specify a particular relationship to be used in a calculation.

**RELATED**(<column>): Returns a related value from another table.

**RELATEDTABLE**: Evaluates a table expression in a context modified by the given filters.

## Information Functions
These functions look at a table or column provided as an argument to another function and determine if the value matches the expected type.

**ISBLANK**(<expression>): Checks if a value is blank and returns TRUE or FALSE.

**CONTAINS**(<table>, <column>, <value>): Checks if the values in a column already exist in another column and returns a value of TRUE or FALSE.

## Points to remember:
DAX is not case-sensitive but distinguishes between blanks and zeros.

Use comments to explain your code. You can use // for a single-line comment and /* ... */ for a multi-line comment.

**Note** many DAX functions require an existing relationship between tables, so ensure your data model is set up correctly.

```Python
Sales YoY Growth %= VAR salesprior
```
## Create new Tables functions
```Python
Table Name = ADDCOLUMNS(<table>, <name>, <expression>[, <name>, <expression>]…)
```
```Python
NewTable =
ADDCOLUMNS(
    SELECTCOLUMNS(<<table>, <name>, <expression>[, <name>, <expression>]…),
    <name>, <expression>,
    "ColC1", RELATED(TableC[ColC1])
)
```

## step-by-step guide to extract numeric values from a column with mixed text and numbers in Power BI using Power Query:

In Power BI Desktop, go to the Home tab and click Transform Data to open Power Query Editor.

In Power Query Editor, select the column that contains mixed values (e.g., "ab230").

Go to the Add Column tab and click Custom Column.

**In the Custom Column dialog :-**

- Give the new column a name, like NumericOnly.
- Enter this formula:
- ```Python Text.Select([YourColumnName], {"0".."9"}) ```
- Replace [YourColumnName] with the actual column name.
- Click OK. This creates a new column with only the digits extracted.
- If needed, change the data type of the new column to a number:
- Select the new column.
- Go to the Transform tab.
- Click Data Type and choose Whole Number or Decimal Number.
- You can now remove the original column if you want, or keep both.
- Click Close & Apply to save changes and return to Power BI Desktop.


## The AVERAGE function

Related Functions:
1 Avg. Of Quantities Sold = AVERAGE (Sales [Quantity])

content = """# Power BI Statistical Functions Cheatsheet

Source: [Statistical functions cheatsheet | Coursera](https://www.coursera.org/learn/data-modeling-in-power-bi/supplement/kcUHz/statistical-functions-cheatsheet)

Below are all statistical DAX functions covered on the page (6 core functions and 10 related functions), along with a brief description and one DAX example per function.

## Summary Table

| Function | Category | Description |
| :--- | :--- | :--- |
| `AVERAGE` | Core | Calculates the arithmetic mean of all numbers in a dataset to find central tendency. |
| `AVERAGEX` | Related to `AVERAGE` | Calculates the arithmetic mean of a set of expressions evaluated over a table. |
| `AVERAGEA` | Related to `AVERAGE` | Returns the arithmetic mean of values in a column, handling text and non-numeric values (returns blank if no rows). |
| `MEDIAN` | Core | Returns the middle value of a sorted numeric column (average of the two middle values for an even count); less affected by outliers. |
| `COUNT` | Core | Counts the number of rows in a column (returns blank if no rows are found). |
| `COUNTA` | Related to `COUNT` | Counts non-empty cells in a column, including numbers, text, dates, and logical values. |
| `COUNTAX` | Related to `COUNT` | Counts non-blank results when evaluating an expression over the rows of a table. |
| `COUNTBLANK` | Related to `COUNT` | Counts the number of blank cells in a column (returns blank if none match). |
| `COUNTROWS` | Related to `COUNT` | Counts the number of rows in a specified table or a table defined by an expression. |
| `DISTINCTCOUNT` | Core | Counts the number of unique values in a column of any data type (returns blank if no rows are found). |
| `MIN` | Core | Returns the smallest value in a column or between two scalar expressions. |
| `MINA` | Related to `MIN` | Returns the smallest value in a column without ignoring text and logical values (`TRUE` = 1, `FALSE` = 0). |
| `MINX` | Related to `MIN` | Returns the smallest value resulting from evaluating an expression for each row of a table. |
| `MAX` | Core | Returns the largest value in a column or the larger value between two scalar expressions. |
| `MAXA` | Related to `MAX` | Returns the largest value in a column without ignoring text and logical values; supports date columns. |
| `MAXX` | Related to `MAX` | Evaluates an expression for each row of a table and returns the largest value. |

---

## Detailed Reference & DAX Examples

### 1. AVERAGE
Sums up all numbers in a dataset and divides by the total count of numbers (the mean). Useful for identifying central tendency.

```dax
Avg. Of Quantities Sold = AVERAGE (Sales [Quantity])