# Olist E-commerce Dashboard - Power BI
![Overview](Overview.png)
![Sales & Revenue](Sales%20%26%20Revenue.png)
![Customers](customers.png)
![Products](products.png)


This is my second Power BI project. I didn't want to do another clean tutorial dataset, so I picked Olist from Brazil. It's real data, and it was messy.

The dataset has customers, orders, order items, payments, and reviews. I focused on the Customers page first because I wanted to understand where the revenue is actually coming from.

## What I did

I cleaned the customer table in Power Query first. There were duplicates and some city names were written in different ways.

Then I built the dashboard in Power BI:
- Total Customers card
- Total Revenue measure with DAX
- Donut for Top 5 States by Revenue
- Bar chart for Top 10 States
- Table for Revenue by State

## What I found

- Total Customers: 4,652
- Total Revenue (all states): ~11.59M
- Top 5 states only: 10.05M
- SP alone: ~4.4M, way bigger than the second state

So almost all the money is coming from one state. If I was working for this company, I would look more at SP, and also try to grow the other states because right now it's too concentrated.

## A mistake I made

My first version of the table was totally wrong. It showed 11 Billion in revenue.

The problem was I put `customer_state` + `customer_city` in the same table, so SP was repeated 3 times (Sao Paulo, Campinas, Guarulhos) and the revenue was counted multiple times.

I fixed it by removing `customer_city` and keeping only `customer_state`. After that the total became 11.59M which matches the other visuals.

That was the biggest thing I learned from this project. The charts were easy, the data model was the hard part.

## What I used

- Power BI Desktop
- Power Query for cleaning
- DAX for Total Revenue and counts
- Olist dataset from Kaggle

Still learning DAX. Some measures took me 2-3 tries to get right.

## Files in this repo

- `Olist_Dashboard.pbix` - the main Power BI file
- `Olist_Dashboard.pdf` - if you just want to see it quickly
- `screenshots/` - images of the pages

Feedback is welcome, especially on the DAX and the layout.
