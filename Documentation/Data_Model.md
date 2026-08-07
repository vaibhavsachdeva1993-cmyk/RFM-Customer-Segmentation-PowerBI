# Data Model – Power BI

## Model Overview

The Power BI project uses a customer-focused analytical data model to analyze purchasing behavior and create customer segments using RFM Analysis.

The model supports:

- Customer segmentation
- Customer value analysis
- Purchase behavior analysis
- Revenue analysis
- Customer retention analysis


---

# Data Structure

## Main Table: Sales

The analysis is based on transactional sales data containing customer purchase information.

The main table includes:

| Column | Description |
|---|---|
| Order ID | Unique identifier for each order |
| Order Date | Date when the customer placed an order |
| Customer ID | Unique customer identifier |
| Customer Name | Customer name |
| Product ID | Unique product identifier |
| Product Name | Name of the product |
| Category | Product category |
| Sub-Category | Product sub-category |
| Sales | Revenue generated from sales |
| Quantity | Number of products purchased |
| Discount | Applied discount percentage |
| Profit | Profit generated from transaction |


---

# Analytical Model

The data model supports customer-level analysis by using transactional sales data.

Main analytical areas:

- Customer purchase behavior
- Customer revenue contribution
- Purchase frequency
- Recency analysis
- RFM segmentation


---

# RFM Analysis Structure

Customer data is evaluated using three analytical dimensions:


## Recency

Measures how recently a customer made a purchase.


## Frequency

Measures how often a customer purchases.


## Monetary

Measures the total revenue contribution of a customer.


---

# Model Usage

The data model enables analysis of:

- Customer value segments
- High-value customer identification
- Customer purchasing patterns
- Marketing campaign targeting
- Retention opportunities


---

# Data Model Screenshot

The attached `Data_Model.png` represents the Power BI model view used for the analysis.

It provides an overview of:

- Table structure
- Available fields
- Relationships between tables (if applicable)
- Analytical foundation of the RFM dashboard