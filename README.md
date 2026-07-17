# Housing Market EDA Report

This report summarizes the exploratory data analysis conducted on residential property listings for Delhi, Mumbai, and Pune. The analysis is based on three datasets containing property-level information such as house type, size, location, price, furnishing status, number of bathrooms, number of balconies, and other listing attributes.

## 1. Objective

The goal of this analysis was to understand the structure of the housing market across three major Indian cities and identify the main patterns in pricing, property type, and furnishing trends.

## 2. Dataset Overview

The analysis covered:
- Delhi: 5,000 listings
- Mumbai: 5,000 listings
- Pune: 3,910 listings

Across these datasets, the key variables included property price, house type, location, city, bathroom count, balcony count, and furnishing status.

## 3. Key Findings

### 3.1 Price Distribution

The price patterns show clear differences between the three cities:
- Delhi had the highest average price at approximately ₹222,174, with a very wide spread in values.
- Mumbai showed a lower average price than Delhi, around ₹62,394, but still reflected a significant premium segment.
- Pune had the lowest average price, around ₹22,086, indicating a more affordable housing market overall.

The maximum price in the Delhi dataset was much higher than the other two cities, suggesting that Delhi includes a stronger share of premium and luxury listings. Pune, in contrast, appears to be more budget-oriented and accessible for lower- to mid-income buyers.

### 3.2 Property Type Trends

The most common property types differ noticeably by city:
- Delhi was dominated by larger family-oriented homes such as 3 BHK and 4 BHK independent floors and villas.
- Mumbai was mainly driven by apartment listings, especially 1 BHK, 2 BHK, and 3 BHK apartments.
- Pune also showed a strong preference for apartments, especially 1 BHK and 2 BHK units.

This suggests that Delhi has a more varied and premium housing mix, while Mumbai and Pune are more concentrated around apartment-based living.

### 3.3 Furnishing and Occupancy Patterns

The furnishing status also highlights differences in buyer preferences:
- Delhi had a large number of unfurnished listings, followed by semi-furnished properties.
- Mumbai had more semi-furnished listings than any other category, indicating a balanced mix of ready-to-move and partially furnished options.
- Pune showed a stronger concentration of unfurnished properties, similar to Delhi.

These patterns suggest that buyers in Delhi and Pune may be more interested in bare-shell or minimally furnished units, while Mumbai appears to have a stronger demand for partially furnished homes.

### 3.4 Bathroom and Balcony Characteristics

The number of bathrooms and balconies also varied by city:
- Delhi had the highest average bathroom count, at about 2.92 bathrooms per listing.
- Mumbai had a lower average bathroom count, around 2.03, but slightly higher balcony averages than the other cities.
- Pune had the lowest average bathroom count and balcony count, reflecting smaller and more compact properties.

This supports the broader interpretation that Delhi listings are generally larger and more premium, while Pune listings tend to be smaller and more affordable.

## 4. Data Quality Notes

The datasets were largely complete for the main fields such as price, house type, location, and city. However, some missing values were observed in:
- number of bathrooms
- number of balconies
- negotiation status
- description field
- price per square foot

The price per square foot column was empty across all records in the datasets, which limits the ability to perform deeper pricing-per-area analysis.

## 5. Conclusion

Overall, the analysis shows that the residential real estate market differs significantly among Delhi, Mumbai, and Pune. Delhi appears to be the most premium and diverse market, with larger homes and higher price levels. Mumbai shows a strong apartment-led market with a balanced furnishing mix, while Pune stands out as the most affordable and compact market.

These findings can be useful for understanding city-specific housing trends, comparing property segments, and informing pricing or investment decisions. A future analysis could focus on cleaning the missing values, deriving additional features, and exploring the relationship between price, location, property type, and furnishing status in more depth.
