# 📱 Smartphone Market Analysis Using Flipkart Web Scraping & EDA

## 📌 Project Overview

This project focuses on collecting, cleaning, analyzing, and visualizing smartphone product data from Flipkart using Python Web Scraping and Exploratory Data Analysis (EDA).

The objective is to understand smartphone market trends, pricing patterns, brand performance, customer ratings, discounts, and product specifications to generate meaningful business insights.

**Built as part of the Web Scraping & Data Analytics module at Innomatics Research Labs.**

## 🎯 Business Problem

Online marketplaces contain thousands of smartphone listings with different prices, brands, ratings, discounts, and specifications.

Analyzing this information manually is difficult.

This project helps answer important business questions:

- Which smartphone brands dominate the market?
- What is the most common smartphone price range?
- How do RAM and storage affect smartphone prices?
- Which brands offer the highest discounts?
- Which smartphones provide better value for money?

## 🎯 Project Objectives

1. Collect smartphone data from multiple Flipkart pages using Python.
2. Extract product details using Requests and BeautifulSoup.
3. Clean and preprocess the scraped data using Pandas and Regular Expressions.
4. Perform Exploratory Data Analysis (EDA).
5. Identify market trends and meaningful patterns.
6. Generate business recommendations based on the analysis.

## 🌐 Data Source

- **Website:** Flipkart
- **Data:** Smartphone product listings
- **Pages Scraped:** 10
- **Total Raw Listings:** 240
- **Final Cleaned Records:** 141 smartphones

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Requests | Sending HTTP requests |
| BeautifulSoup | HTML parsing and web scraping |
| Regular Expressions | Extracting numerical information |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |

## 🔄 Project Workflow

1. Send HTTP requests to Flipkart.
2. Parse HTML content using BeautifulSoup.
3. Extract smartphone product details.
4. Scrape data from 10 pages.
5. Store the raw dataset in CSV format.
6. Clean and preprocess the data.
7. Perform Exploratory Data Analysis.
8. Generate visualizations.
9. Identify business insights.
10. Provide actionable recommendations.

## 📊 Dataset Description

The dataset contains the following columns:

| Column | Description |
|---|---|
| Product_Name | Full smartphone product name |
| Brand | Smartphone brand |
| Price | Selling price in INR |
| Rating | Customer rating out of 5 |
| Reviews | Number of customer reviews |
| Discount | Discount percentage |
| RAM | RAM capacity in GB |
| Storage | Internal storage in GB |
| Battery | Battery capacity in mAh |
| Camera | Camera megapixels |

## 🧹 Data Cleaning & Preprocessing

The following preprocessing techniques were applied:

- Removed duplicate records.
- Extracted numerical values from price, reviews, and discount columns using Regular Expressions.
- Converted text-based values into numerical formats.
- Handled missing values.
- Extracted RAM, storage, battery, and camera specifications.
- Removed feature phones from the dataset.
- Created additional features for analysis.

**Data Cleaning Summary:**

| Process | Result |
|---|---|
| Raw dataset | 240 records |
| Duplicate records removed | 81 |
| Records after duplicate removal | 159 |
| Feature phones removed | 18 |
| Final smartphone dataset | 141 records |

### Feature Engineering

Created additional columns:

- `Price_Segment`
- `RAM_Group`
- `Price_per_GB`

### Smartphone Price Segments

| Segment | Price Range |
|---|---|
| Budget | Below ₹15,000 |
| Mid-Range | ₹15,000–₹30,000 |
| Premium | ₹30,000–₹60,000 |
| Flagship | ₹60,000 and above |

## 📈 Exploratory Data Analysis (EDA)

Performed different levels of analysis:

### 1. Univariate Analysis
- Smartphone price distribution.
- Brand-wise product listings.
- Price segment distribution.
- Customer rating distribution.

### 2. Bivariate Analysis
- Average price by brand.
- RAM vs. price.
- Price vs. customer ratings.
- Discount percentage by brand.

### 3. Multivariate Analysis
- Correlation heatmap.
- Price segment vs. RAM group.
- Battery capacity by price segment.

## 🔍 Key Findings & Insights

| Analysis | Key Finding |
|---|---|
| Average Price | ₹26,159 |
| Median Price | ₹20,499 |
| Most Listed Brand | Samsung (31 phones) |
| Most Expensive Brand | Google (approximately ₹89,999 average) |
| Largest Price Segment | Mid-Range (52%) |
| Common RAM | 4 GB |
| Common Storage | 128 GB |
| Highest Average Discount | Motorola (38.6%) |
| Most Reviewed Phone | Apple iPhone 15 (9,899 reviews) |

### Important Business Insights

1. **Affordable Smartphones:** Approximately 77% of smartphones are priced below ₹30,000.

2. **Brand Distribution:** Samsung, Ai+, Realme, and Motorola account for approximately 62% of the collected listings.

3. **RAM and Price Relationship:** RAM has a strong positive correlation with smartphone price (0.85).

4. **Storage and Price Relationship:** Storage also has a positive correlation with price (0.68).

5. **Customer Ratings:** Most smartphone ratings fall between 3.9 and 4.6, with an average rating of 4.24.

6. **Discount Analysis:** Motorola and Realme offer relatively higher average discounts, while flagship smartphones have lower average discounts.

## 💡 Business Recommendations

### For Buyers
- Consider mid-range smartphones with 6 GB to 8 GB RAM.
- Compare price per GB before purchasing.
- Consider battery capacity along with price and ratings.
- Monitor discounts offered by Motorola and Realme.

### For Sellers and Brands
- Focus on the ₹15,000–₹30,000 price segment.
- Highlight RAM and battery specifications in product listings.
- Use discounts strategically to attract customers.

### For Online Marketplaces
- Introduce filters based on RAM, battery, and price per GB.
- Display customer review counts alongside ratings.
- Improve product recommendations across different price segments.

## ⚠️ Challenges Faced

- Flipkart HTML and CSS class structures can change frequently.
- Handling missing product specifications.
- Extracting numerical values from text-based fields.
- Removing duplicate product listings.
- Managing feature phones appearing in smartphone search results.
- Handling unsuccessful HTTP requests and scraping limitations.

## 🚀 Future Improvements

- Collect data from additional e-commerce platforms such as Amazon and Croma.
- Include more smartphone specifications.
- Perform sentiment analysis on customer reviews.
- Track smartphone prices over time.
- Develop a machine learning model to predict smartphone prices.
- Create an interactive dashboard using Power BI or Streamlit.

## 📂 Repository Structure

```text
Smartphone-Market-Analysis/
│
├── Smartphone_Web_Scraping_Project.ipynb
├── smartphone_scraped_dataset.csv
├── smartphone_cleaned_dataset.csv
├── Smartphone_Web_Scraping_Project_PPT.pptx
└── README.md
```

## ⚙️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```

### Step 2: Navigate to the Project Folder

```bash
cd <your-repo-name>
```

### Step 3: Install Required Libraries

```bash
pip install requests beautifulsoup4 pandas numpy matplotlib seaborn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open `Smartphone_Web_Scraping_Project.ipynb` and execute all cells sequentially.

**Note:** Flipkart may change its website structure, which can affect scraping. The saved raw CSV can be used to continue the data cleaning and EDA process if scraping is unsuccessful.

## 👩‍💻 Author

**C. Divya Sri**

- **GitHub:** https://github.com/divyasri27k
- **LinkedIn:** https://www.linkedin.com/in/divya-sri27/
