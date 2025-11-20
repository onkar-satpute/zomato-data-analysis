# 🍔 Zomato Data Analysis Project

This project involves an exploratory data analysis (EDA) of Zomato restaurant data using Python and key libraries like **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**.

The goal of this analysis is to extract meaningful insights into restaurant trends, customer preferences, and key metrics like ratings, costs, and order types from the Zomato dataset.

-----

## 🚀 Project Overview

The analysis covers several key areas of the dataset to understand the local restaurant landscape:

1.  **Restaurant Type Distribution:** Analyzing the count of different restaurant types to identify the majority.
2.  **Votes vs. Restaurant Type:** Determining which restaurant categories receive the highest number of customer votes.
3.  **Rating Distribution:** Visualizing the frequency of different restaurant ratings.
4.  **Cost for Two People:** Identifying the most popular approximate cost for a meal for two people.
5.  **Online vs. Offline Orders:** Comparing the ratings and popularity of online and offline ordering across various restaurant types.

-----

## 📊 Key Findings

Based on the data analysis, the following conclusions were drawn:

  * **Restaurant Type:** The **majority of restaurants** in the dataset fall into the **'Dining'** category.
  * **Customer Engagement:** **'Dining'** restaurants have received the **maximum number of total votes**, suggesting they are the most reviewed category.
  * **Ratings:** The distribution of ratings is concentrated, with the **majority of restaurants receiving ratings from 3.5 to 4.0**.
  * **Cost Preference:** The most common preference among couples is restaurants with an **approximate cost of 300 rupees** for two people.
  * **Ordering Mode:** While **Dining** restaurants primarily accept **offline orders**, **Cafes** primarily receive **online orders**. This suggests a preference for in-person visits at full-service restaurants and online convenience for cafe-style establishments.

-----

## 🛠️ Technologies & Libraries

  * **Language:** Python
  * **Environment:** Jupyter Notebook / IPython
  * **Data Manipulation:**
      * `pandas` (for dataframes and series manipulation)
      * `numpy` (for numerical operations)
  * **Data Visualization:**
      * `matplotlib.pyplot` (for plotting and customization)
      * `seaborn` (for statistical graphics)

-----

## ⚙️ Setup and Installation

To run this project locally, you need a Python environment with the required libraries installed.

### Prerequisites

  * Python (3.x recommended)
  * Jupyter Notebook (or JupyterLab)

### Installation Steps

1.  **Clone the Repository:**

    ```bash
    git clone [https://github.com/onkar-satpute/zomato-data-analysis]
    cd [zomato-data-analysis]
    ```

2.  **Install Required Libraries:**
    It is recommended to use a virtual environment.

    ```bash
    pip install pandas numpy matplotlib seaborn
    ```

    *(You may also need to install `ipykernel` if you are not using a standard virtual environment with Jupyter.)*

3.  **Run the Notebook:**
    Open the Jupyter Notebook and run the cells sequentially to reproduce the analysis.

    ```bash
    jupyter notebook Zomato Project.ipynb
    ```

    **Note:** Ensure the data file (`Zomato data .csv`) is in the same directory as the notebook.

-----

## 📝 Code Highlights

The notebook demonstrates key data cleaning and visualization techniques:

  * **Data Cleaning (Rate Column):** A custom function `handleRate()` was used to convert the `rate` column from a string format (e.g., '4.1/5') to a clean float data type:

    ```python
    def handleRate(value):
        value=str(value).split('/')
        value=value[0]
        return float(value)
    dataframe['rate']=dataframe['rate'].apply(handleRate)
    ```

  * **Heatmap Visualization:** A pivot table and a heatmap were used to quickly compare order modes across restaurant types:

    ```python
    pivot_table = dataframe.pivot_table(index='listed_in(type)', columns='online_order', aggfunc='size', fill_value=0)
    sns.heatmap(pivot_table, annot=True, cmap="YlGnBu", fmt='d')
    ```
