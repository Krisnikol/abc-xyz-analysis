# abc-xyz-analysis
ABC/XYZ inventory segmentation analysis using Excel
# ABC/XYZ Analysis – Product Segmentation (Excel)

This project applies **ABC and XYZ inventory classification** to segment products based on their **business value** and **demand stability**. This method is widely used in supply chain, inventory optimization, and retail analytics.

---

## 🎯 Objective
The goal of this analysis is to identify:
- Which products generate the highest revenue (**ABC analysis**)
- Which products have consistent or unstable demand (**XYZ analysis**)
- Which product groups should be prioritized in inventory management

---

## 🗂 Dataset
- Source: Kaggle (Product Sales Dataset)
- Format: CSV → imported into Excel
- Entities: Products, Sales quantity, Categories
- Time period: Monthly data

---

## 🔧 Tools Used
| Tool | Purpose |
|------|---------|
| Microsoft Excel | Main analysis |
| Pivot Tables | Grouping & aggregation |
| Sorting / Filtering | Ranking and segmentation |
| Variance & Coefficient of Variation | XYZ classification |
| Business analysis | Inventory optimization |

---

## 🧠 Methodology

### ✅ 1. ABC Classification (by revenue)
- Calculation based on **Pareto principle (80/20 rule)**
- Grouping logic:
  | Group | Description |
  |--------|------------|
  | A | Top 20% items generating ~80% revenue |
  | B | Next 30% items |
  | C | Remaining 50% items |

### ✅ 2. XYZ Classification (by demand stability)
- Using **Coefficient of Variation (CV)**  
  `CV = Standard Deviation / Mean`
  | Group | Demand Behavior |
  |--------|----------------|
  | X | Stable demand, low variation |
  | Y | Moderate variation |
  | Z | Highly unpredictable demand |

---

## 🔢 Example Table (Result Structure)

| Product | Revenue | ABC Class | CV | XYZ Class |
|----------|----------|-----------|-----|------------|
| Product 1 | €12,450 | A | 0.18 | X |
| Product 2 | €4,870 | B | 0.42 | Y |
| Product 3 | €950 | C | 0.89 | Z |

---

## 📊 Business Insights
- **AX products** → most important, must be always in stock  
- **BZ products** → lower value, unpredictable → careful stock planning  
- **CY products** → low priority but stable → considered for automation  

---

## 🚀 Key Learnings
- Real business segmentation logic
- Applying analytics to decision-making
- Inventory optimization through data
- Hands-on Excel data analysis

---

## 📌 Next Steps
- Create visualization dashboard in Excel or Power BI
- Extend to RFM customer segmentation
- Analyze seasonality impact on XYZ grouping

---

