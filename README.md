# Python Project: Impact of international company layoffs from March 2020 to July 2025

![Combo chart of company stage and numeric variables of layoffs](images/8_combo_chart_stage_numeric_variables_layoffs.png)

## Introduction

After performing data cleaning for [my SQL project](https://github.com/jantohidalca/SQL_Project-Company_layoffs_Apr_2025), I decided to dive deeper into the dataset using Python for analysis. This project particularly focuses on global tech layoffs, examining trends, causes, and impacts across companies worldwide.

### Crucial questions to analyze

To understand the housing prices in Mumbai, I had to ask to myself the following questions:

1. What is the largest number of layoffs in a single day for a company?

2. Which companies laid off the largest number of employees in 2020-2025?

3. Which companies laid off the largest number of employees every year?

4. What companies had the most critical layoff situation?

5. When did the largest number of layoffs take place?

6. Which were the most affected industries by layoffs?

7. Which were the most affected countries?

8. What kind of correlations with company stage are there?

### Python Tools Used

To analyze and visualize the tech layoffs dataset, I leveraged the following Python libraries and tools:

- **Pandas:** For data manipulation (dataframes and series) and exploratory analysis.

- **Matplotlib:** To create insightful charts and graphs that highlight trends in layoffs.

- **Jupyter Notebooks:** An interactive environment for running and documenting the analysis step-by-step.

I also used Visual Code Studio as the code editor because of its ease to work with git simultaneously.

### Dashboard files

You can feel free to use the same files as me here below:

- Jupyter Notebook file: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)
- Cleaned CSV Dataset: [layoffs_cleaned.csv](layoffs_cleaned.csv)

### Cleaned Layoffs Dataset

On the one hand, the dataset used for this project contains real-world company layoffs around the globe from 11 March 2020 to 22 July 2025 and is covered by the [MIT License](LICENSE). On the other hand, its original version comes from [Kaggle](https://www.kaggle.com/datasets/swaptr/layoffs-2022) and is covered by the [ODC Open Database License](https://opendatacommons.org/licenses/odbl/odbl-10.txt).

Overall, it includes detailed information of a huge number of layoffs:

- **Data from the company** (name, location, country, industry and stage)
- **Data of the layoff in question** (number and percentage of affected employees, date and funds raised in dollars)
- **Technical data:** web source and date added into the data set
For more information for each attribute, feel free to consult [here](https://www.kaggle.com/datasets/swaptr/layoffs-2022).

# Import and standarize the dataset

In order to work with the (cleaned) dataset, I imported **pandas** and **matplotlib** libraries, loaded the dataset and standarized the columns with dates.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

```python
# Importing libraries
import pandas as pd
import matplotlib.pyplot as plt

# Read the csv file by using pandas
df = pd.read_csv('layoffs_cleaned.csv', encoding='latin1')

# Standarize date and date_added columns
df['date'] = pd.to_datetime(df['date'])
df['date_added'] = pd.to_datetime(df['date_added'])
```

# Analysis
Due to a matter of space, I will limit myself to explain the basics of the Python code utilized throughtout this README. If you are interested in the details, feel free to check my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

The method followed throughout almost all the following questions is to display the code for the visualizing the data, its result and the insights.

## **#1**. What is the largest number of layoffs in a single day for a company?

Once the dataframe was configured, I use `Dataframe.describe()` function to obtain basic insights for the numeric columns. 

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Get basic description of numeric columns
df.describe()[['total_laid_off', 'percentage_laid_off', 'funds_raised_dollars']]
```

### Results

|                   | **total_laid_off** | **percentage_laid_off** | **funds_raised_dollars** (in millions) |
|----------------------------|----------------|---------------------|-----------------------------------|
| count                 | 2,249          | 2,216               | 3,109                             |
| mean                  | 283.73         | 0.296 (29.6%)       | 764.62                            |
| min                    | 3              | 0.000 (0%)          | 0                                 |
| 25%       | 40             | 0.100 (10%)         | 51                                |
| 50%          | 85             | 0.180 (18%)         | 165                               |
| 75%         | 200            | 0.330 (33%)         | 462                               |
| max                    | 22,000         | 1.000 (100%)        | 121,900                           |
| standard deviation     | 999.81         | 0.304               | 4,729.33  

### Insights

- The most relevant information provided by this table is that the maximum amount of layoffs in a day between March 2020 and July 2025 was 22000, while the funds raised can reach the  121 billions of dollars.

- By running ```df[df['total_laid_off'] == df['total_laid_off'].max()]```, we can know the company responsible of that amount of layoffs was Intel on the April 23th of 2025.

- Additionally, every day almost 300 employees are expected to be laid off by their companies around the world.

# **#2.** Which companies laid off the largest number of employees in 2020-2025?

To display the series in a horizontal bar plot, I used the `pyplot.barh()` function from matplot library. I also utilized the index of the series (company names) as the y-axis and its values (layoffs) as the x-axis. Additionally, in order to have more control of the plot, I called `pyplot.subplots()`.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Create horizontal bar plot
fig, ax = plt.subplots()

barh = plt.barh(df_company_top.index, df_company_top.values, height=0.65)
ax.bar_label(barh, padding=5, fontsize=9)
ax.set_xlim(right=45000)
ax.invert_yaxis()

# Set title and axis labels
fig.suptitle(f'Top {threshold} companies with the highest amount of layoffs 2020-2025', x=0.45)
fig.supxlabel('Layoffs', y=-0.01, fontsize=12)
fig.supylabel('Companies', x=-0.05, fontsize=12)

# Set grid
ax.grid(alpha=0.5)
ax.set_axisbelow(True)
```

### Results

![Top 20 companies with the highest amount of layoffs 2020-2025](images/2_barh_top_20_companies_highest_layoffs.png)

### Insights

- Multinationals are the ones that lay off the largest number of their employees.

- Companies which operate in the industry sector tend to lay off more workers than in other markets or niches.

- Intel, Microsoft, Amazon and Meta together laid off almost half of the employees that make up the whole ranking.

## **#3.** Which companies laid off the largest number of employees every year?

As I needed six different horizontal bar plots (one for every year from 2020 to 2025), I applied `pyplot.subplots()` in 3 rows and 2 columns.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Create the subplots
rows = 3
cols = 2
fig, axs = plt.subplots(rows, cols, figsize=(7, 6))

for i in range(rows * cols):
    axs[i//cols, i%cols].barh(
        s_year_company_top.xs(2020+i).index, 
        s_year_company_top.xs(2020+i).values,
        height=0.65
    )

    axs[i//cols, i%cols].invert_yaxis()

    axs[i//cols, i%cols].set_title(
        str(2020+i), 
        fontdict={
            'fontsize': 10,
            'fontweight': 'bold'
        }
    )

    # Set grids
    axs[i//cols, i%cols].grid(alpha=0.5)
    axs[i//cols, i%cols].set_axisbelow(True)

# Create unique title and labels
fig.suptitle('Top 5 companies with the highest amount of layoffs per year', x=0.4)
fig.supxlabel('Layoffs', y=-0.01, fontsize=12, fontweight='bold')
fig.supylabel('Companies', x=-0.05, fontsize=12, fontweight='bold')

# Adjust the subplots
plt.subplots_adjust(hspace=0.5, wspace=0.5)
```

### Results

![Top 5 companies with the highest amount of layoffs per year](images/3_barh_top_5_companies_highest_layoffs_per_year.png)

### Insights

- In 2020 and 2021 the layoffs per company did not surpass the 5000 employees, but from 2022 they increased from 10000 to more than 20000 per company currently.

- Although it seems to exist an upward trend for layoffs, it seems that currently is diminishing as in this half of 2025 the only two companies that have laid off more than 5000 employees are Intel and Microsoft.

- The year with the largest number of tech company layoffs was 2023 because of the names that are displayed.

## **#4.** What companies had the most critical layoff situation?

With "most critical situation" I meant companies that laid off all their workers (so `percentage_laid_off` = 1) and raised the largest amount of funds. I filtered `df` by these facts and counted the number of companies.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Filter those companies that laid off all their employees and spent the highest amount of money in funds
df[df['percentage_laid_off'] == 1].sort_values(by=['funds_raised_dollars'], ascending=False)[
    ['company', 'location', 'stage', 'date', 'funds_raised_dollars']
    ].head(15)

# Number of different companies that laid off all their work force
bankruptcy = df[df['percentage_laid_off'] == 1]['company'].nunique()

# Number of different companies within the dataset
companies = df['company'].nunique()

# Print results
print(
    'Bankrupt companies:', bankruptcy,'\n'
    'Total companies:', companies,'\n'
    'Proportion:', f'{bankruptcy/companies:.2%}'
)
```

### Results

| company            | location          | stage          | date       | funds_raised_dollars |
|--------------------|-------------------|----------------|------------|----------------------|
| Britishvolt        | London,Non-U.S.   | Unknown        | 2023-01-17 | 2400.0               |
| Quibi              | Los Angeles       | Private Equity | 2020-10-21 | 1800.0               |
| Fisker             | Los Angeles       | Post-IPO       | 2024-06-18 | 1700.0               |
| Katerra            | SF Bay Area       | Unknown        | 2021-06-01 | 1600.0               |
| Lilium             | Munich,Non-U.S.   | Post-IPO       | 2024-12-23 | 1400.0               |
| Lordstown Motors   | Detroit           | Post-IPO       | 2023-06-27 | 1100.0               |
| Convoy             | Seattle           | Series E       | 2023-10-19 | 1100.0               |
| BlockFi            | New York City     | Series E       | 2022-11-28 | 1000.0               |
| Cue Health         | San Diego         | Post-IPO       | 2024-05-22 | 899.0                |
| Olive              | Columbus          | Series H       | 2023-10-31 | 856.0                |
| SmileDirectClub    | Nashville         | Post-IPO       | 2023-12-09 | 694.0                |
| Appliarvest        | Lexington         | Post-IPO       | 2023-07-24 | 692.0                |
| Arrival            | London,Non-U.S.   | Post-IPO       | 2025-03-10 | 629.0                |
| Bowery Farming     | New York City     | Unknown        | 2024-11-01 | 626.0                |
| MediaMath          | New York City     | Private Equity | 2023-06-30 | 607.0                |

Bankrupt companies: 279 
Total companies: 2405 
Proportion: 11.60%

### Insights
- Post-IPO companies like Fisker, Lordstown Motors or SmileDirectClub account for 40% of the top entries, indicating that going public tends to increase the layoffs.

- The fact that 2023–2024 saw the most layoffs in this dataset supports the hypothesis that 2023 was the worst year between 2020-2025 for layoffs.

- 11.60% of the companies within the dataset were declared in bankrupt throughout 2020-2025.

## **#5.** When did the largest number of layoffs take place?

Similarly to a previous question, I not only had to group `df` by `company`, but also by the year and month of each `date`. This is the reason why I added the `year_month` column. In order to get a line plot, I just used the pandas `Series.plot` function and set the title, labels and grid analogously.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Plot the time series
ax = s_dates.plot(legend=False)

# Set grid
ax.grid(alpha=0.5)
ax.set_axisbelow(True)

# Set title and axis padding
ax.set_title('Company layoffs had their peak in 2023', pad=15)
ax.set_xlabel('Quarters')
ax.set_ylabel('Amount of layoffs', labelpad=10)
```

### Results

![Company layoffs had their peak in 2025](images/5_time_series_company_layoffs_2020_2025.png)

### Insights
- Despite the first years of COVID-19, companies managed to not expand layoffs in 2020 and 2021.

- The number of layoffs underwent a temporal increase thoughout the fourth quarter of 2022, which skyrocketed in the beginning of 2023.
- The decrease of layoffs lasted from the first to the fourth quarter of 2023, which went upward again. This implies that 2023 was the year with the largest number of plots definitely.

- From 2024 to the current days there is cyclic trend of incresings and decreasing of company layoffs.

## **#6.** Which were the most affected industries by layoffs?

I coded analogously to previous questions: grouping by `industry`, using `Series.plot()` and setting grids, title and labels.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Plot bar chart
ax = s_industry.plot(kind='barh')

# Set grid
ax.grid(alpha=0.5)
ax.set_axisbelow(True)

# Set title and axis padding
ax.set_title('Which industries were the most affected?', pad=15)
ax.set_xlabel('Amount of layoffs', labelpad=10)
ax.set_ylabel('Industries', labelpad=10)
```

### Results

![Bar chart of industries with the largest number of layoffs](images/6_barh_industries_layoffs.png)

### Insights

- Hardware and consumer-facing sectors bore the brunt, likely due to supply chain and demand volatility.

- Finance and Crypto layoffs mirror macroeconomic trends (interest rates, crypto crashes like Bitcoin).

- Industries tied to pandemic booms (Healthcare, Retail, Education) seem to be rebalancing.

## **#7.** Which were the most affected countries?

Knowing there were 63 countries in total, it was not worth to display all of them in a plot. Instead, I had to select those countries with the largest amount of layoffs and aggregate the remaining in a single category I named "Other". 

First of all, as almost always, I groupped `df` in this case by `country`, computed the sum of `total_laid_off` and sorted the new dataframe in descending order. Then, I created a new series which was the sum of `total_laid_off` of the countries below the 11th position of that order. 

Finally, I used `pandas.concat()` function to create a series which consisted of the top 11 countries with most company layoffs and the category "Other".

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Plot pie chart
ax = s_country_concat.plot(
    kind='pie', 
    labels=None,
    autopct='%.1f%%',
    fontsize=9,
    pctdistance=1.15,
    colors=['#5B9BD5', '#ED7D31', '#FFC001', '#8CCF5E'],
    counterclock=False,
    radius=0.95
)

ax.set_title(
    'United States is by far the country with the highest number of company layoffs',
    loc='left',
    pad=15
)

# Set and move the legend
ax.legend(
    labels=s_country_concat.index,
    title='Countries',
    loc='center right',
    bbox_to_anchor=(1.6,0.5)
)
```

### Results

![Pie plot of the countries with the largest number of layoffs](images/7_pie_country_layoffs.png)

### Insights

- Most than the half of all layoffs (67.90%) occurred in U.S.-based tech companies. This reflects both the concentration of tech giants/startups and aggressive hiring/firing cycles.

- India and Europe (specially Germany, the UK and the Netherlands) follow, reflecting their roles as secondary tech hubs.

- Emerging markets such as Brazil, Israel or Singapore show smaller but non-trivial impacts.

## **#8.** What kind of correlations with company stage are there?

The usual order of company stages is Seed → Series A → Series B → Series C → Series D/E/F and then they become a post-IPO, acquired or a subsidiary. They are also special categories such as Private Equity. I had to change the index order of the dataframe via `Dataframe.reindex()` to obtain the one I desired.

In this case, the best option was a combo chart that displayed `percentage_laid_off` as a line in a secondary axis and the remaining numerical variables as bars in a primary axis.

For more details of this process, visit my notebook: [Company_layoffs-Analysis.ipynb](Company_layoffs-Analysis.ipynb)

### Visualize data

```python
# Set the combo chart
ax = df_stage[['total_laid_off', 'funds_raised_dollars']].plot(kind='bar')
df_stage['percentage_laid_off'].plot(
    kind='line', 
    secondary_y=True, 
    marker='d', 
    rot=90, 
    color='red'
)

# Set the legend
h1, l1 = ax.get_legend_handles_labels()
h2, l2 = ax.right_ax.get_legend_handles_labels()
ax.legend(
    h1 + h2, ['number of layoffs', 'funds raised', '% of layoffs'], 
    loc='upper left', 
    bbox_to_anchor=(0.15, 0.98)
    )

# Set title and axis padding
ax.set_title('How does company stage affect each numeric variable?', pad=15)
ax.set_xlabel('Company stage')
ax.set_ylabel('Amount of layoffs and\n hundreds of thousands of dollars', labelpad=10)
ax.right_ax.set_ylabel('Percentage of layoffs', labelpad=10)

# Set grid
ax.grid(alpha=0.5)
ax.set_axisbelow(True)
```

### Results

![Combo chart of company stage and numeric variables of layoffs](images/8_combo_chart_stage_numeric_variables_layoffs.png)

### Insights

- From the beginning (seed) until a Series B company, the number of layoffs tends to increase slightly. Then they decrease until they pass the Series J phase. From there on, the number of layoffs tends to increase, particularly in Post-IPO's.

- The percentage of layoffs decreases notably until Series G. This is normal as in the first stages there is a lot of uncertainty whether companies will keep existing in the long term or not. Despite Series I, in the rest of stages companies are able to lay off even 40% of their work force.

- While companies grow and evolve, they tend to raise more funds. Perhaps this is due to the ease of liquidity.

# What I Learned  

**Python & Pandas Mastery**  
- **DataFrames vs. Series**: Deepened my understanding of their distinct roles—using `pd.Series` for single-column operations and `pd.DataFrame` for structured analysis.  
- **Key Functions**: Leveraged `groupby()`, `pivot_table()` and `agg()` to summarize layoff trends

**Matplotlib Visualization Skills**
- **Legends & Labels**: Mastered customizing legends using `handles` and `labels` to clarify complex plots.  
- **Figure-Axis Control**: Used `plt.subplots()` and `ax.set()` methods to create multi-plot layouts and fine-tune scales.

**Data-Driven Insights on Tech Layoffs:** I was able to understand better the situation of company layoffs after during and after covid-19 and the most critical aspects.

# Conclusion

As a data enthusiast passionate about labor markets and tech trends, I undertook this Python-based project to analyze the forces driving layoffs across the global tech industry. Using a dataset of layoffs from companies worldwide, I explored trends by industry, geography, funding, and timing—particularly around the COVID-19 pandemic’s aftermath.

By leveraging **Pandas** for data wrangling, **Matplotlib** for visualization, and **Jupyter Notebooks** for iterative analysis, I uncovered critical insights:

- The U.S. accounted for 67.9% of layoffs, with Hardware and Consumer sectors hit hardest.

- Post-IPO, tech and multinational companies were surprisingly vulnerable.

- The 2023–2024 surge reflected a broader market correction after pandemic-era overhiring.

- Companies in their initial stages tend to lay off even all their work force.

I hope this project serves as a reference for recruiters and policymakers to understand layoff risks and signals. For future work, I plan to integrate real-time data APIs and make an animation for layoffs throughout March 2020 until (at least) July 2025.