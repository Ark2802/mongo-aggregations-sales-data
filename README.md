# MongoDB Aggregations Sales Data Analysis

This project contains MongoDB aggregation queries for analyzing sales data.

## Dataset
The dataset contains 9 sales transactions with the following fields:
- saleId: Unique identifier for each sale
- product: Product name
- category: Product category (Electronics, Fashion)
- amount: Sale amount in dollars
- date: Sale date (YYYY-MM-DD format)
- region: Geographic region (North, South, East, West)

## Files
- `dataset.json`: The raw sales data in JSON format
- `insert_data.js`: MongoDB script to insert the dataset into a collection
- `query.txt`: All 10 aggregation queries with expected results

## Setup Instructions
1. Start MongoDB server
2. Connect to MongoDB using mongo shell or MongoDB Compass
3. Run the insertion script: `mongo insert_data.js`
4. Execute the queries from `query.txt` to analyze the data

## Queries Solved
1. Total sales amount per product category
2. Month-wise total sales amount
3. Highest-selling product by revenue
4. Average sale amount across all transactions
5. Number of sales per month
6. Total sales per region
7. Top 3 highest revenue-generating products
8. Number of sales transactions per category
9. Average sales amount per region
10. Total sales for Electronics and Fashion categories

## Expected Results Summary
- Total sales: $4,100
- Categories: Electronics ($3,300), Fashion ($800)
- Regions: West ($1,850), North ($1,300), South ($900), East ($50)
- Top product: Laptop ($1,650 total revenue)
- Average transaction: $455.56