# How to Manage Aggregations in Power BI: Step-by-Step Guide

> **Source:** Coursera — Microsoft *Data Modeling in Power BI*  
> **Lesson:** *How to manage aggregations step-by-step*  
> **Case Study:** Adventure Works (`Agg_Sales` → `FactInternetSales`)

---

## 1. Why Aggregations Are Necessary

In real-world data analytics, optimizing performance is critical when working with large datasets containing millions of rows. Generating reports and dashboards in real time directly against massive detail tables can be slow and resource-intensive.

**Aggregations** are pre-calculated summaries of data that allow Power BI to execute queries faster and render reports more smoothly. Instead of scanning every individual row of a large fact table for every visual, Power BI retrieves pre-computed results from a compact summary table.

### Why You Must Explicitly Manage Aggregations
In the **Adventure Works** case study, an aggregation table (`Agg_Sales`) has already been created and its storage mode configured. However, **Power BI is unaware that this table represents an aggregation of the underlying fact table (`FactInternetSales`)**.

Configuring **Manage aggregations** tells Power BI:
- Which columns are grouped dimensions (`Group by`)
- Which columns hold pre-computed metrics (`Sum`, `Count`)
- How every aggregated column maps back to the detailed fact table (`FactInternetSales`)

Without this configuration, Power BI cannot automatically redirect queries to the faster summary table.

---

## 2. Step-by-Step Guide: How to Manage Aggregations

### Step 1: Match the Data Type of Aggregate Columns to Source Columns

Before opening the *Manage aggregations* window—and after configuring the table's storage mode—return to **Power Query Editor** to verify that the data types of the aggregated columns match their source columns.

1. Open **Power Query Editor** and select the **`Agg_Sales`** table from the **Queries** pane on the left.

   ![Agg_Sales table](images/01_agg_sales_table.png)  
   *Figure 1: Selecting the `Agg_Sales` table in Power Query Editor.*

2. Select the **`OrderCount`** column and set its data type to **Whole number**.  
   - **Rule:** Any column that uses the **`Count`** function as an aggregation operation *must* have a **Whole number** data type.

   ![Agg_Sales table](images/02_agg_sales_ordercount_whole_number.png)  
   *Figure 2: Ensuring `OrderCount` is set to Whole number.*

3. Select the **`SumSalesAmount`** and **`SumUnitPrice`** columns and change their data type to **Fixed decimal number**.  
   - **Reason:** The corresponding source columns in `FactInternetSales` use **Fixed decimal number**, and Power BI requires aggregation column data types to match their source columns.

   ![Agg_Sales table](images/03_agg_sales_fixed_decimal.png)  
   *Figure 3: Setting `SumSalesAmount` and `SumUnitPrice` to Fixed decimal number.*

4. Verify that all data types are updated correctly, then **Close & Apply** to exit Power Query Editor and return to the Power BI Desktop interface.

   ![Agg_Sales table](images/04_agg_sales_verified.png)  
   *Figure 4: Verifying final data types in `Agg_Sales` before closing Power Query Editor.*

---

### Step 2: Configure the Manage Aggregations Dialog Box

Now that the data types match, configure the aggregation mappings inside **Model view**.

1. Switch to **Model view** in Power BI Desktop. Right-click the **`Agg_Sales`** table in the **Data** pane and select **Manage aggregations** from the drop-down menu.

   ![Manage aggregations option](images/05_manage_aggregations_option.png)  
   *Figure 5: Opening the Manage aggregations option from the Data pane in Model view.*

2. The **Manage aggregations** dialog box opens with four configuration sections:
   - **Aggregation columns**
   - **Summarization**
   - **Detail table**
   - **Detail column**

   ![Manage aggregations dialog box](images/06_manage_aggregations_dialog_overview.png)  
   *Figure 6: Overview of the four sections inside the Manage aggregations dialog box.*

3. In **Aggregation columns**, verify that the columns match the aggregated table created during the *Group by* step in Power Query Editor:
   - `CustomerKey`
   - `OrderDateKey`
   - `OrderCount`
   - `SumSalesAmount`
   - `SumUnitPrice`

   ![Manage aggregations dialog box](images/07_manage_aggregations_columns.png)  
   *Figure 7: Verifying the column names in the Aggregation columns section.*

4. In **Summarization**, mark the **`OrderDateKey`** and **`CustomerKey`** fields as **`Group by`**, since they are used to group data.

   ![Manage aggregations dialog box](images/08_manage_aggregations_group_by.png)  
   *Figure 8: Setting OrderDateKey and CustomerKey summarization to Group by.*

5. **`SumSalesAmount`** and **`SumUnitPrice`** are defined to aggregate values from the source table's *Total sales* and *Unit price* columns. Select the **`Sum`** function from the drop-down list to sum up the values.

   ![Manage aggregations dialog box](images/09_manage_aggregations_sum.png)  
   *Figure 9: Setting SumSalesAmount and SumUnitPrice summarization to Sum.*

6. Select the **`Count`** function for the **`OrderCount`** column from the drop-down list to define this column so that it counts the total number of orders.

   ![Manage aggregations dialog box](images/10_manage_aggregations_count.png)  
   *Figure 10: Setting OrderCount summarization to Count.*

7. In the **Detail table** section, select **`FactInternetSales`** for **all** columns.

   ![Manage aggregations dialog box](images/11_manage_aggregations_detail_table.png)  
   *Figure 11: Selecting FactInternetSales as the Detail table for all columns.*

8. Finally, in the **Detail column** section, map each aggregation column to its corresponding column in `FactInternetSales`:

   | Aggregation Column (`Agg_Sales`) | Required Data Type | Summarization | Detail Table | Detail Column (`FactInternetSales`) |
   |---|---|---|---|---|
   | `CustomerKey` | Whole number / Key | `Group by` | `FactInternetSales` | `CustomerKey` |
   | `OrderDateKey` | Whole number / Key | `Group by` | `FactInternetSales` | `OrderDateKey` |
   | `OrderCount` | **Whole number** | `Count` | `FactInternetSales` | `OrderDateKey` |
   | `SumSalesAmount` | **Fixed decimal number** | `Sum` | `FactInternetSales` | `SalesAmount` |
   | `SumUnitPrice` | **Fixed decimal number** | `Sum` | `FactInternetSales` | `UnitPrice` |

   ![Manage aggregations dialog box](images/12_manage_aggregations_detail_columns.png)  
   *Figure 12: Mapping each aggregation column to its corresponding Detail column in FactInternetSales.*

9. Click **Apply all**. The aggregation table is automatically hidden from the **Report view** in Power BI because end users cannot directly query aggregation tables (this prevents security concerns while allowing Power BI's engine to use them behind the scenes).

   ![Manage aggregations dialog box](images/13_manage_aggregations_apply_all.png)  
   *Figure 13: Clicking Apply all and confirming the aggregation table is hidden from Report view.*

---

## 3. Conclusion & Key Takeaways

- **Performance boost:** Pre-calculated aggregation tables prevent every visual from sending heavy queries to large fact tables like `FactInternetSales`.
- **Data type alignment is mandatory:** `Count` operations require **Whole number**, and `Sum` columns must match the source column type (**Fixed decimal number** for `SalesAmount` and `UnitPrice`).
- **Four-part mapping:** Always define *Aggregation columns*, *Summarization*, *Detail table*, and *Detail column* in **Manage aggregations**.
- **Automatic security hiding:** Applying aggregations hides the summary table from Report view automatically so users interact seamlessly with the detail table model while still benefiting from fast aggregated queries.
