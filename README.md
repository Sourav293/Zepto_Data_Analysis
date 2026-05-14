# Zepto_Data_Analysis

## 🛠️ Tools Used

- **PostgreSQL** — Database management
- **pgAdmin** — Query execution and database interface

---

## 📊 Project Workflow

### 1. Data Exploration
- Counted total number of records in the dataset
- Previewed sample data
- Checked for NULL values across all columns
- Identified distinct product categories
- Analyzed stock vs out of stock product count
- Found products with multiple SKU variants

### 2. Data Cleaning
- Identified and removed products where MRP = 0
- Converted price columns from **paise to rupees** by dividing by 100.0

### 3. Business Analysis (8 Questions Solved)

| # | Question |
|---|---|
| Q1 | Top 10 best-value products based on discount percentage |
| Q2 | High MRP products that are currently out of stock |
| Q3 | Estimated revenue calculation per category |
| Q4 | Products with MRP > ₹500 and discount less than 10% |
| Q5 | Top 5 categories with highest average discount |
| Q6 | Price per gram for products above 100g |
| Q7 | Product weight segmentation — Low, Medium, Bulk |
| Q8 | Total inventory weight per category |

---

## 💡 Key Insights

- Several high MRP products (above ₹300) are currently **out of stock**, representing lost revenue opportunities
- Some categories offer significantly **higher average discounts** than others
- **Price per gram analysis** reveals which products offer the best value for money
- Inventory weight distribution varies greatly across categories

---

## 📝 Sample Queries

**Products with High MRP but Out of Stock:**
```sql
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE AND mrp > 300
ORDER BY mrp DESC;
```

**Price Per Gram Analysis:**
```sql
SELECT DISTINCT name, weightInGms, discountedSellingPrice,
ROUND(discountedSellingPrice / weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;
```

**Estimated Revenue Per Category:**
```sql
SELECT category,
SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue DESC;
```

---

## 🚀 How to Run

1. Clone this repository
2. Open **pgAdmin** and create a new database called `zepto`
3. Import the dataset from `dataset/zepto.csv`
4. Open and run `zepto_analysis.sql` query by query

---

## 👤 Author

**Sourav**
- 📧 souravsingh1608@gmail.com
- 🔗 [LinkedIn](www.linkedin.com/in/sourav-singh-b70a22214)
- 🐙 [GitHub](https://github.com/Sourav293)
