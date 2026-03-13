# Google Play Store Insights & Analysis 📱📊

## Project Overview
This repository contains an in-depth analytical study of the **Google Play Store** ecosystem. By examining a dataset of over 10,000 mobile applications, this project aims to identify the underlying patterns that drive app success, user engagement, and market saturation. The analysis transitions from raw data exploration to advanced visualization, providing actionable insights into the competitive landscape of the Android app market.

## Dataset Specification
The analysis is based on a comprehensive dataset (originally sourced from Kaggle) that captures a snapshot of the Google Play Store. The following table outlines the primary features utilized in this study:

| Feature Name | Description | Data Type |
| :--- | :--- | :--- |
| **App** | The name of the application. | String |
| **Category** | The primary category (e.g., Games, Finance). | Category |
| **Rating** | The average user rating on a 1.0–5.0 scale. | Float |
| **Reviews** | The total number of user-submitted reviews. | Integer |
| **Size** | The storage space required for installation. | Float (KB) |
| **Installs** | The approximate number of user downloads. | Integer |
| **Type** | Classification of the app as 'Free' or 'Paid'. | Category |
| **Price** | The cost of the app in USD. | Float |
| **Content Rating** | The target age group for the application. | Category |

## Analytical Workflow
The project follows a structured data science methodology to ensure the integrity and accuracy of the final results.

### Data Preprocessing & Cleaning
The initial phase involved rigorous data cleaning to handle inconsistencies inherent in web-scraped data. This included the removal of duplicate entries and the imputation of missing values for the `Rating` and `Size` columns. Furthermore, complex string fields like `Installs` and `Price` were stripped of non-numeric characters and cast into appropriate numerical formats to facilitate mathematical operations.

### Feature Engineering
To enhance the depth of the analysis, new features were derived from existing data. A dedicated **'Type'** column was engineered to provide a binary classification of apps, allowing for a comparative study between monetization models. Additionally, temporal data was normalized to enable a chronological perspective on app releases and updates.

### Exploratory Data Analysis (EDA)
The core of the project focuses on answering critical business questions through statistical modeling and high-fidelity visualizations. The analysis explores the correlation between app size and user adoption, the distribution of ratings across various categories, and the impact of the number of reviews on an app's visibility and install count.

## Strategic Insights
The findings of this research highlight several key trends in the mobile application market:
- **Market Satiation**: Categories such as 'Family', 'Games', and 'Tools' exhibit the highest levels of competition, suggesting that new entrants in these fields require a unique value proposition to succeed.
- **User Sentiment**: A significant majority of apps maintain a rating above 4.0. This indicates a high baseline for user expectations and suggests that low-performing apps are quickly phased out of the market.
- **Monetization Trends**: Free-to-download apps dominate the store in terms of volume and total installs, reinforcing the prevalence of the freemium and ad-supported business models.

## Technical Implementation
The analysis was conducted using the **Python** ecosystem, leveraging the following libraries for data processing and visualization:
- **Pandas & NumPy**: For efficient data manipulation and numerical computation.
- **Matplotlib & Seaborn**: For creating professional, publication-quality visualizations.
- **Jupyter Notebook**: For documenting the interactive analysis process.

## Getting Started
To replicate this analysis or explore the findings further, follow these steps:
1. Clone the repository to your local machine.
2. Ensure you have a Python environment installed (v3.8+ recommended).
3. Install the necessary dependencies using `pip install -r requirements.txt` (or manually install pandas, seaborn, and matplotlib).
4. Launch the `googleplay-store-insights.ipynb` notebook in a Jupyter environment.

---
*Developed by Yasmin Yaser | Data Analysis Project*


