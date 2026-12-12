# The-final-project
# ⚡ London Household Energy Analytics

End-to-end data project: **Python → SQL Server Data Warehouse → SQL Views → Power BI**, built on **46M+ hourly smart-meter records** from London households.

## 📌 Project Idea

Electricity demand is a growing concern worldwide, including in Egypt. This project analyses how London households consume electricity, to understand **what is associated with high consumption**: time of day, day type, weather, tariff and socio-economic group (ACORN).

The goal is a repeatable analytical approach that could later be applied to other markets such as Egypt. The findings themselves describe London households only; conclusions about Egypt would require Egyptian data.

## 🗂️ Data

- **Source:** [Smart Meters in London](https://www.kaggle.com/datasets/jeanmidev/smart-meters-in-london) (Low Carbon London project)
- **Content:** half-hourly meter readings, household ACORN groups, weather and holidays
- **Scale:** 46M+ records after hourly aggregation
- 
## 🐍 Data Preparation (Python)

1. Loaded the files with a reusable import function with logging and error handling.
2. Converted data types to reduce memory use.
3. Aggregated half-hourly readings to hourly consumption per household.
4. created `day_key` and `hour_key`.
5. Cleaned weather data and interpolated missing pressure values.
6. Engineered features: precipitation flag, temperature bracket and heating degrees.
7. Built `dim_day` by merging weather with holidays.
8. Loaded dimensions first, then the fact table, in batches of 20,000 rows.

<img width="691" height="919" alt="photo_5832549649804366539_y" src="https://github.com/user-attachments/assets/1ebf9b6c-a1fe-44f9-a5fb-3f67ea5ecc0f" />
<img width="993" height="914" alt="photo_5832549649804366555_y" src="https://github.com/user-attachments/assets/2f4bb93f-6e87-4af6-82db-25324a52434a" />
<img width="793" height="827" alt="photo_5832549649804366517_y" src="https://github.com/user-attachments/assets/9212eff5-0589-4ce8-9420-9c752072f9b3" />

## 🏗️ Data Warehouse Schema

A star schema with one snowflake branch: ACORN attributes are stored in `dim_acorn` instead of being repeated for every household.

<img width="1257" height="533" alt="photo_5832549649804366549_y (1)" src="https://github.com/user-attachments/assets/d3362f72-5fb7-403a-88d6-18c4166188ba" />

## 🧮 SQL Views

Views in the `pbi` schema prepare the data for reporting, including household data coverage checks and a calendar with daily weather.

<img width="806" height="854" alt="photo_5832549649804366561_y" src="https://github.com/user-attachments/assets/c17fdd71-d9c6-4af4-99d7-3d9b0430f770" />
<img width="953" height="828" alt="photo_5832549649804366560_y" src="https://github.com/user-attachments/assets/0683d4be-1b73-43d5-8d71-bc8e97dd545e" />

## 🔗 Power BI Semantic Model

The hourly data is too large to load in full, so it is pre-aggregated into two fact tables:

| Fact table | Grain | Used for |
|---|---|---|
| `EnergyHouseDay` | household × day | household and daily analysis |
| `EnergySegmentHour` | segment × hour | hourly and peak analysis |

<img width="1271" height="539" alt="photo_5832549649804366550_y (1)" src="https://github.com/user-attachments/assets/0861927c-c34b-448f-9954-0da4c0074113" />

## 📊 Dashboard
<img width="1458" height="816" alt="photo_5828046410954248931_w" src="https://github.com/user-attachments/assets/786df817-9256-476f-aa69-cac4aa21c1dd" />
<img width="1452" height="853" alt="photo_5828046410954248934_w" src="https://github.com/user-attachments/assets/2d46ddfa-0fff-4a63-906a-d255577698ba" />
<img width="1460" height="856" alt="photo_5828046410954248935_w" src="https://github.com/user-attachments/assets/8a4cb1c0-0374-40dc-a8d2-c6ae615594e2" />
<img width="1455" height="858" alt="photo_5828046410954248938_w" src="https://github.com/user-attachments/assets/0dcdbcfe-7c1c-49ea-bef0-2aa8ed35ee59" />
<img width="1458" height="820" alt="photo_5828046410954248939_w" src="https://github.com/user-attachments/assets/7e7c000b-e886-4650-afff-03112ffaf45a" />
<img width="1454" height="824" alt="photo_5828046410954248940_w" src="https://github.com/user-attachments/assets/5d3b573e-5b61-4b59-bfb6-a0fa7b276a7d" />



<img width="1456" height="819" alt="photo_5828046410954248941_w" src="https://github.com/user-attachments/assets/2dce75c6-f7a8-4322-bf5b-1958522cb72b" />

## 💡 Key Insights


- **Weather matters:** daily consumption moves strongly against temperature (correlation −0.91).
- **Seasonality:** households use roughly 1.5× more electricity per day in winter than in summer.
- **Evening peak:** demand peaks at 19:00, about 2.8× the lowest hour.
- **Socio-economic group:** Affluent households use about 4.0K kWh a year, compared with 3.0K for Adversity households.
- **Tariff:** Time-of-Use households used less than Standard households (an observed difference, not proof that the tariff caused it).

## 🛠️ Tools

Python (Pandas, NumPy, SQLAlchemy) · SQL Server (T-SQL) · Power BI

## 📁 Repository Structure

```
├── python/     # notebooks
├── sql/        # schema and views
├── powerbi/    # report file
└── images/     # screenshots
```
