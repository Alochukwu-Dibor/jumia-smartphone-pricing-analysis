# Smartphone pricing and discounts on Jumia Nigeria

I scraped 1,017 listings from Jumia Nigeria to find the biggest percentage discount and investigate whether more expensive phones generally received larger markdowns.

The **Infinix Hot 70 Pro** had the largest percentage markdown in my sample, at **72%**. Across the 616 listings with both prices, the relationship between reference price and percentage discount was weak and negative (**Pearson’s r = −0.15**).

[View the analysis notebook](./jumia_smartphones.ipynb)

## Data collection and scope

On 23 December 2026, I used the Instant Data Scraper browser extension to collect **1,017 listings** from Jumia Nigeria’s smartphone category. I captured the product title, current price, reference price, discount badge, customer rating and review count.

I excluded 401 listings that had no reference price because I couldn't calculate a discount for them. All findings below describe the remaining **616 listings**. Each row represents a listing, so the same phone model can appear more than once.

## Findings

### What did a typical listing cost?

| Price measure | Median | Mean |
| --- | ---: | ---: |
| Current advertised price | ₦322,499.50 | ₦641,803.92 |
| Advertised reference price | ₦400,000.00 | ₦749,609.42 |

The mean current price was almost twice the median. A small number of high-priced listings pulled the mean upwards, so I used the median to describe the middle of the sample. The ₦400,000 figure describes the reference prices displayed alongside the offers. The scrape does not establish what these phones usually sold for.

### Which listings had the largest percentage discounts?

| Listing | Reference price | Current price | Discount |
| --- | ---: | ---: | ---: |
| Infinix Hot 70 Pro | ₦1,500,000 | ₦420,988 | 72% |
| AGM Note N2 Pocket | ₦287,971 | ₦85,667 | 70% |
| Samsung Galaxy S24 Ultra | ₦3,515,431 | ₦1,087,900 | 69% |
| Itel City 200S | ₦500,000 | ₦173,999 | 65% |
| Oale 17 Pro Max | ₦288,000 | ₦107,639 | 63% |

The notebook calculates the percentage difference relative to each listing’s reference price and rounds it to the nearest whole percentage point.

### How did current prices differ across brands?

I compared brand labels with at least six listings. These three had the highest median current prices among the qualifying groups.

| Brand label | Listings | Median current price |
| --- | ---: | ---: |
| Apple | 110 | ₦1,320,000 |
| Google | 6 | ₦1,270,000 |
| Vivo | 15 | ₦474,999 |

Google’s median comes from just six listings, compared with 110 for Apple. The ranking reflects the mix of models in this sample. Differences in storage, condition and model generation could also contribute to the price gaps.

### Did more expensive phones receive larger percentage discounts?

I plotted reference prices against calculated percentage discounts and used Pearson’s correlation to measure the linear relationship. The slight downward trend (**r = −0.15**) suggests that higher-priced listings tended to have smaller percentage discounts. Discounts varied widely at similar prices, so knowing the reference price alone tells us little about the markdown on a particular offer.

## How I worked with the data

I used **Python and pandas** in **Google Colab** to clean naira amounts, convert review counts to numbers and extract phone names, brand labels and memory details from product titles. I used **Matplotlib and Seaborn** to plot the relationship between reference prices and discounts.

## Limitations

- The scrape captures one day of advertised offers. It cannot verify historical prices, transaction prices or how much buyers actually saved.
- Excluding listings without reference prices limits how well the price summaries represent the full category.
- Some titles describe tablets or contain ambiguous brand and memory details. Title-based extraction can misclassify them. The data also lacks listing IDs to distinguish repeated records from separate offers.

## Running the notebook

1. Open `jumia_smartphones.ipynb` in Google Colab. The saved outputs are also available in the notebook for readers who only want to inspect the analysis.
2. To rerun it, upload the original CSV with the columns `name`, `rv-avg`, `rv-cnt`, `prc`, `old` and `bdg 2`.
3. In the first code cell, change `path_1` from `/jumia.csv` to the uploaded file’s path, for example `/content/jumia.csv`.
4. Run all cells in order. A fresh scrape may produce different results.

## Author

Alochukwu Dibor-Alfred
