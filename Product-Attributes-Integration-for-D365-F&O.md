<html>
<body>

<h1>Product Attributes Integration for D365 F&amp;O (SQL + X++)</h1>
<p>This project demonstrates how to fetch and work with product attribute data in Microsoft Dynamics 365 Finance &amp; Operations (D365 F&amp;O) using two methods:</p>
<ul>
<li>
<p><strong>SQL Server Stored Procedure:</strong> Quickly retrieves attribute name/value pairs by product number from EcoRes tables.</p>
</li>
<li>
<p><strong>X++ Integration:</strong> Uses X++ to call the SQL stored procedure and map the results into a temp table for use in D365 F&amp;O customizations, reporting, or integrations.</p>
</li>
</ul>
<hr>
<h2>📋 <strong>Contents</strong></h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#project-overview">Project Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#solution-architecture">Solution Architecture</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#sql-stored-procedure-usage">SQL Stored Procedure Usage</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#x-integration">X++ Integration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#sample-temp-table-design">Sample Temp Table Design</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#best-practices">Best Practices</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#faq">FAQ</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#references">References</a></p>
</li>
</ul>
<hr>
<h2>📝 <strong>Project Overview</strong></h2>
<p>Managing product attributes in D365 F&amp;O is essential for advanced reporting, integrations, and flexible business logic. This project provides:</p>
<ul>
<li>
<p>A robust SQL stored procedure for extracting all attribute name/value pairs by product number.</p>
</li>
<li>
<p>X++ code to call this procedure and fill a temp table, ready for further business logic or export.</p>
</li>
</ul>
<hr>
<h2>🏗️ <strong>Solution Architecture</strong></h2>
<pre><code>+--------------------+     SQL Call      +----------------------+
|   X++ Code (Job)   | ---------------&gt;  | SQL Stored Procedure |
| (Temp Table Fill)  | &lt;---------------  |  Attribute Data      |
+--------------------+   ResultSet       +----------------------+
</code></pre>
<ol>
<li>
<p>User triggers X++ logic (job/class/integration).</p>
</li>
<li>
<p>X++ prepares the product number, then calls the SQL SP via direct connection.</p>
</li>
<li>
<p>SQL SP fetches all attribute name/value pairs for the given product.</p>
</li>
<li>
<p>X++ maps each attribute to the corresponding field in the temp table and inserts the row.</p>
</li>
</ol>
<hr>
<h2>🛠️ <strong>SQL Stored Procedure Usage</strong></h2>
<p><strong>File:</strong> <code inline="">sql/GetProductAttributes.sql</code></p>
<pre><code class="language-sql">CREATE PROCEDURE OL_SP_GetProductAttributesByNumber
    @ProductNumber NVARCHAR(50)
AS
BEGIN
    SELECT
        p.DisplayProductNumber      AS ProductNumber,
        a.Name                     AS AttributeName,
        COALESCE(
            CAST(ev.TextValue AS NVARCHAR(255)),
            CAST(ev.FloatValue AS NVARCHAR(255)),
            CAST(ev.IntValue AS NVARCHAR(255)),
            CAST(ev.CurrencyValue AS NVARCHAR(255)),
            CAST(ev.BooleanValue AS NVARCHAR(255)),
            CAST(ev.DateTimeValue AS NVARCHAR(255))
        ) AS AttributeValue
    FROM
        EcoResProductAttributeValue v
        JOIN EcoResAttribute a ON v.Attribute = a.RecId
        JOIN EcoResProduct p ON v.Product = p.RecId
        LEFT JOIN EcoResValue ev ON v.Value = ev.RecId
        LEFT JOIN EcoResAttributeType atype ON a.AttributeType = atype.RECID
    WHERE
        p.DisplayProductNumber = @ProductNumber
    ORDER BY
        a.Name
END
</code></pre>
<p><strong>How to use:</strong></p>
<pre><code class="language-sql">EXEC OL_SP_GetProductAttributesByNumber @ProductNumber = 'P-000016702';
</code></pre>
<hr>
<h2>💻 <strong>X++ Integration</strong></h2>
<p><strong>File:</strong> <code inline="">xpp/GetProductAttributes.xpp</code></p>
<ul>
<li>
<p>Clears and fills a temp table with core data (customer name, batch, qty, etc.)</p>
</li>
<li>
<p>Calls the SQL stored procedure for dynamic product attributes.</p>
</li>
<li>
<p>Maps each attribute to a temp table field by name, then inserts the row.</p>
</li>
</ul>
<p><strong>Sample Code:</strong></p>
<pre><code class="language-xpp">// 1. Clear temp table
tempTable.clear();

// 2. Set fixed fields
tempTable.Customer_Name = salesTable.DeliveryName;
tempTable.P_Code        = inventTable.ItemId;
// ... (other fields) ...

// 3. Prepare and call SQL SP
str productNumber = 'P-000016702';
Connection connection = new Connection();
Statement statement   = connection.createStatement();
str sql = strFmt("EXEC OL_SP_GetProductAttributesByNumber @ProductNumber = '%1'", productNumber);
ResultSet resultSet   = statement.executeQuery(sql);

// 4. Map attribute results to temp table fields
while (resultSet.next())
{
    str attributeName  = resultSet.getString(2); // AttributeName
    str attributeValue = resultSet.getString(3); // AttributeValue

    switch (attributeName)
    {
        case 'Across gap':
            tempTable.Across_Gap = attributeValue;
            break;
        // Add cases for other attributes
    }
}
tempTable.insert();
</code></pre>
<hr>
<h2>🗃️ <strong>Sample Temp Table Design</strong></h2>

Field Name | Data Type | Notes
-- | -- | --
Customer_Name | string | Customer Name from SalesTable
P_Code | string | Product Code
Job_Order_date | date | From ProdRouteJob
Batch_No | string | From InventDim
Product_Name | string | SalesLine.Name
Quantity | decimal | SalesLine.SalesQty
Across_Gap | string | Attribute, mapped from SQL
... | ... | Extend for all attribute fields


<hr>
<h2>⚡ <strong>Best Practices</strong></h2>
<ul>
<li>
<p><strong>Secure your SQL calls</strong>: Ensure the AX user has permission for the SP only.</p>
</li>
<li>
<p><strong>Dynamic mapping</strong>: Use a map for unknown/future attributes, or update the switch statement regularly.</p>
</li>
<li>
<p><strong>Error handling</strong>: Add try/catch logic around SQL calls.</p>
</li>
<li>
<p><strong>Performance</strong>: For mass processing, consider batching SQL calls or using views.</p>
</li>
</ul>
<hr>
<h2>❓ <strong>FAQ</strong></h2>
<p><strong>Q: Can I handle unknown attributes dynamically in X++?</strong><br>
A: Yes, use a <code inline="">Map</code> or extra “AttributeName/Value” fields for flexible reporting.</p>
<p><strong>Q: Is direct SQL connection safe in production?</strong><br>
A: Limit SQL access, use parameterized queries, and avoid in UI/business logic where possible.</p>
<p><strong>Q: What D365 F&amp;O versions does this work with?</strong><br>
A: Any version using EcoRes tables and supporting standard SQL/X++ integration patterns.</p>
<hr>
<h2>🔗 <strong>References</strong></h2>
<ul>
<li>
<p><a href="https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/">D365 F&amp;O Docs - EcoRes Data Model</a></p>
</li>
<li>
<p><a href="https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/dev-ref/xpp-language-reference">X++ Data Access Patterns</a></p>
</li>
</ul>
<hr>
<h1>🚀 Start Here!</h1>
<ul>
<li>
<p><a href="https://chatgpt.com/blob/main/docs/SQL-Product-Attributes.md">SQL Product Attributes Page</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/blob/main/docs/XPP-Product-Attributes.md">X++ Product Attributes Page</a></p>
</li>
</ul>
<hr>
<h2>🖊️ <strong>How to Organize Further</strong></h2>
<p><strong>Recommended Wiki Pages:</strong></p>
<ol>
<li>
<p>Home (overview, architecture)</p>
</li>
<li>
<p>SQL-Stored-Procedure (detailed SP explanation)</p>
</li>
<li>
<p>Xpp-Integration (detailed job/class, error handling tips)</p>
</li>
<li>
<p>Temp-Table-Design (field mapping, dynamic fields, extensions)</p>
</li>
<li>
<p>Troubleshooting &amp; FAQ</p>
</li>
</ol>
<hr>
<p><strong>Copy, edit, and split as needed for your Wiki!</strong><br>
If you want each page separately written, just say the word!<br>
Let me know if you need formatting for GitHub's wiki Markdown or have extra sections you want to add.</p></body></html><!--EndFragment-->
</body>
</html>Absolutely, Sandy! Here’s a detailed **GitHub Wiki page structure and sample content** for your project—focused on the dual approach (SQL and X++ integration for D365 F\&O product attributes).

This sample can be **directly used as a GitHub Wiki Home page** (or split into multiple pages, see suggestions at the end):

---

## 🏠 **Home (Wiki Main Page)**

---

# Product Attributes Integration for D365 F\&O (SQL + X++)

This project demonstrates how to fetch and work with product attribute data in Microsoft Dynamics 365 Finance & Operations (D365 F\&O) using two methods:

* **SQL Server Stored Procedure:** Quickly retrieves attribute name/value pairs by product number from EcoRes tables.
* **X++ Integration:** Uses X++ to call the SQL stored procedure and map the results into a temp table for use in D365 F\&O customizations, reporting, or integrations.

---

## 📋 **Contents**

* [[Project Overview](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#project-overview)](#project-overview)
* [[Solution Architecture](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#solution-architecture)](#solution-architecture)
* [[SQL Stored Procedure Usage](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#sql-stored-procedure-usage)](#sql-stored-procedure-usage)
* [[X++ Integration](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#x-integration)](#x-integration)
* [[Sample Temp Table Design](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#sample-temp-table-design)](#sample-temp-table-design)
* [[Best Practices](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#best-practices)](#best-practices)
* [[FAQ](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#faq)](#faq)
* [[References](https://chatgpt.com/c/68805787-abb0-800e-9efc-60e5bf660b9a#references)](#references)

---

## 📝 **Project Overview**

Managing product attributes in D365 F\&O is essential for advanced reporting, integrations, and flexible business logic. This project provides:

* A robust SQL stored procedure for extracting all attribute name/value pairs by product number.
* X++ code to call this procedure and fill a temp table, ready for further business logic or export.

---

## 🏗️ **Solution Architecture**

```
+--------------------+     SQL Call      +----------------------+
|   X++ Code (Job)   | --------------->  | SQL Stored Procedure |
| (Temp Table Fill)  | <---------------  |  Attribute Data      |
+--------------------+   ResultSet       +----------------------+
```

1. User triggers X++ logic (job/class/integration).
2. X++ prepares the product number, then calls the SQL SP via direct connection.
3. SQL SP fetches all attribute name/value pairs for the given product.
4. X++ maps each attribute to the corresponding field in the temp table and inserts the row.

---

## 🛠️ **SQL Stored Procedure Usage**

**File:** `sql/GetProductAttributes.sql`

```sql
CREATE PROCEDURE OL_SP_GetProductAttributesByNumber
    @ProductNumber NVARCHAR(50)
AS
BEGIN
    SELECT
        p.DisplayProductNumber      AS ProductNumber,
        a.Name                     AS AttributeName,
        COALESCE(
            CAST(ev.TextValue AS NVARCHAR(255)),
            CAST(ev.FloatValue AS NVARCHAR(255)),
            CAST(ev.IntValue AS NVARCHAR(255)),
            CAST(ev.CurrencyValue AS NVARCHAR(255)),
            CAST(ev.BooleanValue AS NVARCHAR(255)),
            CAST(ev.DateTimeValue AS NVARCHAR(255))
        ) AS AttributeValue
    FROM
        EcoResProductAttributeValue v
        JOIN EcoResAttribute a ON v.Attribute = a.RecId
        JOIN EcoResProduct p ON v.Product = p.RecId
        LEFT JOIN EcoResValue ev ON v.Value = ev.RecId
        LEFT JOIN EcoResAttributeType atype ON a.AttributeType = atype.RECID
    WHERE
        p.DisplayProductNumber = @ProductNumber
    ORDER BY
        a.Name
END
```

**How to use:**

```sql
EXEC OL_SP_GetProductAttributesByNumber @ProductNumber = 'P-000016702';
```

---

## 💻 **X++ Integration**

**File:** `xpp/GetProductAttributes.xpp`

* Clears and fills a temp table with core data (customer name, batch, qty, etc.)
* Calls the SQL stored procedure for dynamic product attributes.
* Maps each attribute to a temp table field by name, then inserts the row.

**Sample Code:**

```xpp
// 1. Clear temp table
tempTable.clear();

// 2. Set fixed fields
tempTable.Customer_Name = salesTable.DeliveryName;
tempTable.P_Code        = inventTable.ItemId;
// ... (other fields) ...

// 3. Prepare and call SQL SP
str productNumber = 'P-000016702';
Connection connection = new Connection();
Statement statement   = connection.createStatement();
str sql = strFmt("EXEC OL_SP_GetProductAttributesByNumber @ProductNumber = '%1'", productNumber);
ResultSet resultSet   = statement.executeQuery(sql);

// 4. Map attribute results to temp table fields
while (resultSet.next())
{
    str attributeName  = resultSet.getString(2); // AttributeName
    str attributeValue = resultSet.getString(3); // AttributeValue

    switch (attributeName)
    {
        case 'Across gap':
            tempTable.Across_Gap = attributeValue;
            break;
        // Add cases for other attributes
    }
}
tempTable.insert();
```

---

## 🗃️ **Sample Temp Table Design**

| Field Name       | Data Type | Notes                           |
| ---------------- | --------- | ------------------------------- |
| Customer\_Name   | string    | Customer Name from SalesTable   |
| P\_Code          | string    | Product Code                    |
| Job\_Order\_date | date      | From ProdRouteJob               |
| Batch\_No        | string    | From InventDim                  |
| Product\_Name    | string    | SalesLine.Name                  |
| Quantity         | decimal   | SalesLine.SalesQty              |
| Across\_Gap      | string    | Attribute, mapped from SQL      |
| ...              | ...       | Extend for all attribute fields |

---

## ⚡ **Best Practices**

* **Secure your SQL calls**: Ensure the AX user has permission for the SP only.
* **Dynamic mapping**: Use a map for unknown/future attributes, or update the switch statement regularly.
* **Error handling**: Add try/catch logic around SQL calls.
* **Performance**: For mass processing, consider batching SQL calls or using views.

---

## ❓ **FAQ**

**Q: Can I handle unknown attributes dynamically in X++?**
A: Yes, use a `Map` or extra “AttributeName/Value” fields for flexible reporting.

**Q: Is direct SQL connection safe in production?**
A: Limit SQL access, use parameterized queries, and avoid in UI/business logic where possible.

**Q: What D365 F\&O versions does this work with?**
A: Any version using EcoRes tables and supporting standard SQL/X++ integration patterns.

---

## 🔗 **References**

* [D365 F\&O Docs - EcoRes Data Model](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/)
* [[X++ Data Access Patterns](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/dev-ref/xpp-language-reference)](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/dev-ref/xpp-language-reference)

---

# 🚀 Start Here!

* [[SQL Product Attributes Page](https://chatgpt.com/blob/main/docs/SQL-Product-Attributes.md)](../blob/main/docs/SQL-Product-Attributes.md)
* [[X++ Product Attributes Page](https://chatgpt.com/blob/main/docs/XPP-Product-Attributes.md)](../blob/main/docs/XPP-Product-Attributes.md)

---

## 🖊️ **How to Organize Further**

**Recommended Wiki Pages:**

1. Home (overview, architecture)
2. SQL-Stored-Procedure (detailed SP explanation)
3. Xpp-Integration (detailed job/class, error handling tips)
4. Temp-Table-Design (field mapping, dynamic fields, extensions)
5. Troubleshooting & FAQ

---

