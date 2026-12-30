# Filter functions in CALCULATE

**Source:** [Filter functions in CALCULATE | Coursera](https://www.coursera.org/learn/data-modeling-in-power-bi/supplement/3Wt81/filter-functions-in-calculate)

Filter functions are a central element of the data analysis process in DAX and Power BI. They allow analysts to manipulate data by applying filters to tables and columns, enabling more precise and granular data analysis. Filter functions are normally used within the `CALCULATE` function of DAX.

---

## Quick Reference Table

| Function | Category | Description |
| :--- | :--- | :--- |
| `CALCULATE` | Core Function | Evaluates an expression in a modified filter context using one or more filter arguments. |
| `FILTER` | Filter Expression | Applies Boolean or complex table filter conditions and returns a table of rows that evaluate to `TRUE`. |
| `REMOVEFILTERS` | Filter Modifier | Removes all filters or removes filters from one or more columns of a table or all columns of a single table. Does not return a table or column. |
| `KEEPFILTERS` | Filter Modifier | Adds a filter without removing existing filters on the same columns; merges the new filter with active filters. |
| `ALL` | Filter Modifier | Removes filters from one or more columns or an entire table (like `REMOVEFILTERS`), and returns the result as a table or column. Related functions: `ALLEXCEPT`, `ALLSELECTED`, `ALLNOBLANKROW`. |
| `CROSSFILTER` | Filter Modifier | Modifies the cross-filter direction between related tables (`Both` to `Single`, or `Single` to `Both`) or disables a relationship. |
| `USERELATIONSHIP` | Filter Modifier | Engages an inactive relationship between related columns for the current measure, making the default active relationship inactive for that calculation. |

---

## Syntax

The `CALCULATE` syntax begins with the `CALCULATE` keyword, followed by an expression and one or more filters inside parentheses:

```dax
CALCULATE(<expression>[, <filter1> [, <filter2>])
```

---

## Filter Expressions

### 1. Boolean Filter Expressions (`FILTER`)
A Boolean filter expression evaluates as either `TRUE` or `FALSE`. It must abide by these rules:
- Can reference columns from a single table.
- Cannot reference measures.
- Cannot use a nested `CALCULATE` function.
- Cannot use functions that scan or return a table, including aggregation functions.

**Example — Adventure Works high-end products (unit price >= $500):**
```dax
Sales of high-end products = CALCULATE (
    SUM ( Sales[Total Sales] ),
    FILTER ( Products, Products[Unit Price] >= 500 )
)
```

---

### 2. Table Filter Expressions (`FILTER`)
Table filter expressions implement a table as a filter. You can use the `FILTER` function to apply complex filter conditions, including those that a Boolean filter expression cannot define.

**Example — Adventure Works 2019 sales in Germany:**
```dax
2019 Sales in Germany = CALCULATE (
    SUM ( [Total Sales] ),
    FILTER ( Region[Country] = "Germany", Date[Year] = "2019" )
)
```

---

## Filter Modification Functions

Filter modifier functions provide additional control when modifying a filter context. Normally, adding a filter to `CALCULATE` overrides any existing filters on that column; filter modifier functions let you control whether existing filters are removed, preserved, or redirected.

### 3. `REMOVEFILTERS`
Removes all filters or removes filters from one or more columns of a table or all columns of a single table. Unlike `ALL`, `REMOVEFILTERS` does not return a table or column—it only removes filters.

**Example — Total sales without filters on `Product` and `Region`:**
```dax
Total Sales = CALCULATE (
    [Total Sales],
    REMOVEFILTERS ( Product ),
    REMOVEFILTERS ( Region )
)
```

---

### 4. `KEEPFILTERS`
Adds a filter without removing existing filters on the same columns. Instead of overriding an active filter on `Product[Color]`, it merges the new filter with the existing one.

**Example — Blue products sale while keeping existing color filters:**
```dax
Blue Products Sale = CALCULATE (
    [Total Sales],
    KEEPFILTERS ( Products[Color] = "Blue" )
)
```

---

### 5. `ALL` (Family: `ALLEXCEPT`, `ALLSELECTED`, `ALLNOBLANKROW`)
Removes filters from one or more columns or all columns of a single table, acting equivalently to `REMOVEFILTERS`. Unlike `REMOVEFILTERS`, `ALL` returns the required results as a table or column that can be used in other DAX functions.

**Example — Total sales for every region:**
```dax
Total Sales = CALCULATE (
    [Total Sales],
    ALL ( Product ),
    ALL ( Region )
)
```

---

### 6. `CROSSFILTER`
Modifies the filter direction (`Both` to `Single`, or `Single` to `Both`). It can also be used to disable a relationship between tables without changing the default cross-filter direction in the data model.

**Example — Distinct count of products by year using `BOTH` direction:**
```dax
Product by Year =
CALCULATE (
    DISTINCTCOUNT ( Products[ProductKey] ),
    CROSSFILTER (
        Sales[ProductKey],
        Products[ProductKey],
        BOTH
    )
)
```

---

### 7. `USERELATIONSHIP`
Engages an inactive relationship between related columns, temporarily making the active relationship inactive for that measure. Typically used to handle inactive relationships within role-playing dimensions.

**Example — Total sales by inactive Shipping Date relationship:**
```dax
Sales by Shipping date = CALCULATE (
    SUM ( Sales[SalesAmount] ),
    USERELATIONSHIP ( Sales[ShippingDate], Date[Date] )
)
```

---

## Points to Remember

- **Logical operators:** Multiple filters in `CALCULATE` can be combined using `AND` (`&&`, all conditions must be true) or `OR` (`||`, either condition can be true).
- **`ALL` filter modification functions:** Work both as filter modifiers and as functions that return a table object.
- **`CALCULATE` filter results:** Filter arguments in `CALCULATE` always return a virtual table with one or more columns, dynamically reducing the number of rows based on the filter conditions.
