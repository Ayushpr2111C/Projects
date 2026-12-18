# 📊 Sales Analysis Dashboard

An interactive, multi-page data dashboard built with **Streamlit** and **Plotly** that turns raw sales data into clear, actionable insights. Explore performance by region, state, product category, shipping method and time, with KPI cards, interactive charts and a written executive summary on every page.

🔗 **Live demo:** [sales-analysis-dashboard-ayush.streamlit.app](https://sales-analysis-dashboard-ayush.streamlit.app/)

![Dashboard preview](Sales.png)

---

## ✨ Features

- **7 analysis pages**, each with KPI cards, an interactive Plotly chart and an executive summary
- **Interactive charts:** hover, zoom, filter and export straight from the browser
- **Dark-themed UI** with consistent navigation (header menu, Previous / Next buttons)
- **Insight-first design:** every page ends with plain-language findings and recommendations

## 🗂️ Pages

| Page | What it shows | Chart |
|------|---------------|-------|
| Region vs Sales | Revenue by region and the gap between top and bottom markets | Bar chart |
| Region vs Category | Which product categories sell best in each region | Heatmap |
| Time vs Sales | Monthly sales trend and seasonality over two years | Line chart |
| Category vs Sales | Revenue share of each product category | Pie chart |
| Ship Mode vs Category | Shipping preferences across categories | Heatmap |
| Region vs Ship Mode | Region → Category sales breakdown and shipping usage | Sunburst |
| State vs Sales | Top and bottom performing states | Bar chart |

## 🔍 Key Insights

- **Technology** is the top category in every region, generating about ₹37.7 lakh (~61% of category revenue).
- **Central** is the best region (₹14.04 lakh); **East** is the weakest (₹9.16 lakh, about 35% lower).
- **Office Supplies** is the weakest category across all regions.
- **Standard Class** is the most used shipping mode; Same Day is the least used.
- Sales tend to rise between **April and August** and dip toward year end.

## 🛠️ Tech Stack

- **Python 3.10+**
- **Streamlit:** app framework and multi-page navigation
- **Plotly Express:** interactive visualizations
- **Pandas / NumPy:** data processing and aggregation

## 📁 Project Structure

```
Projects/
├── home.py              # Landing page and navigation
├── pages/
│   ├── region_vs_sales.py
│   ├── region_vs_category.py
│   ├── time_vs_Sales.py
│   ├── category_vs_sales.py
│   ├── age_vs_category.py       # Ship Mode vs Category
│   ├── region_vs_shipmode.py
│   ├── state_vs_sales.py
│   └── thankyou.py
├── sales_data.csv       # Dataset (3,000 orders)
├── Sales.png            # Home page image
├── requirements.txt
└── README.md
```

## 📦 Dataset

`sales_data.csv` contains **3,000 orders** with 17 columns:

`Order_ID`, `Order_Date`, `Customer_ID`, `Customer_Name`, `Segment`, `Region`, `State`, `Category`, `Sub_Category`, `Quantity`, `Unit_Price`, `Discount`, `Sales`, `Profit`, `Ship_Mode`, `Customer_Age`, `Customer_Gender`

## 🚀 Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Ayushpr2111C/Projects.git
cd Projects

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the app
streamlit run home.py
```

The app opens at `http://localhost:8501`.

## ☁️ Deployment

Deployed on **Streamlit Community Cloud**:

1. Push this repo to GitHub.
2. Sign in at [share.streamlit.io](https://share.streamlit.io) with GitHub.
3. Click **Create app**, choose this repo and the `main` branch.
4. Set the main file path to `home.py` and click **Deploy**.

## 🔮 Future Improvements

- Sidebar filters (date range, region, category)
- Profit and discount analysis pages
- Customer segment and demographic insights
- Downloadable reports

## 👤 Author

**Ayush Pratap**

- GitHub: [@Ayushpr2111C](https://github.com/Ayushpr2111C)
- LinkedIn: [add your profile link](https://www.linkedin.com/in/your-profile)

---

⭐ If you found this project useful, consider giving it a star!
