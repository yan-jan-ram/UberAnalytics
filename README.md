![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Built with](https://img.shields.io/badge/Built%20with-Power%20BI-yellow)
![ETL](https://img.shields.io/badge/ETL-Power%20Query-blue)
![Measures](https://img.shields.io/badge/Measures-DAX-purple)
![Dataset](https://img.shields.io/badge/Dataset-150K%20Records-orange)

# Uber Ride Bookings Analysis — Operational, Revenue & Customer Insights

**Short summary:**  
Power BI project analysing ride booking patterns, vehicle performance, revenue distribution, cancellations, and customer and driver ratings using a dataset containing 150,000 ride booking records.

Power Query was used for data cleaning and transformation, while Power BI handled data modelling, DAX calculations, KPI development, and interactive dashboards.

---

## Business Objective

Help ride-hailing platforms and operations teams understand:

- Overall booking performance and booking status distribution.
- Vehicle category performance and ride distance patterns.
- Revenue distribution across different payment methods.
- Customer and driver cancellation behaviour.
- Customer and driver satisfaction across vehicle categories.

The analysis supports operational decision-making such as:

- Monitoring booking completion and cancellation rates.
- Identifying high-performing vehicle categories.
- Understanding revenue contribution by payment method.
- Identifying major reasons behind ride cancellations.
- Evaluating customer and driver satisfaction.

---

## Tech Stack

| Component | Usage |
|---|---|
| Power BI Desktop | Data modelling, dashboards and visualizations |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPIs and calculations |
| Kaggle | Dataset source |
| GitHub | Documentation and project hosting |

---

## Dataset Overview

The project uses a ride booking dataset containing 150,000 records covering the period January–December 2024.

**Dataset Table:**
```text
ncr_ride_bookings
```

**Key attributes include:**

| Category | Attributes |
|---|---|
| Booking Information | Booking ID, Booking Status, Date, Time |
| Customer Information | Customer ID, Customer Rating |
| Vehicle Information | Vehicle Type |
| Location Information | Pickup Location, Drop Location |
| Financial Information | Booking Value, Payment Method |
| Ride Metrics | Ride Distance, Avg VTAT, Avg CTAT |
| Cancellation Information | Customer Cancellation, Driver Cancellation, Cancellation Reasons |
| Ratings | Customer Rating, Driver Rating |

---

## Data Preparation & Modelling

### Data Cleaning

Power Query was used for initial data preparation and transformation.

The dataset was loaded into Power BI Desktop, where the data preparation process was performed before developing the analytical dashboards.

### Data Model

The project uses a **single-table data model**.

#### Primary table:

```text
ncr_ride_bookings
```

#### Model View

![Data Model](screenshots/DataModeling.png)

The model contains booking-level information, including customer details, vehicle categories, locations, payment methods, cancellation details, and ratings.

---

## Key Performance Indicators

The dashboard tracks the following KPIs:

| KPI | Description |
|---|---|
| Total Bookings | Total number of ride booking records |
| Successful Bookings | Number of completed bookings |
| Cancelled Bookings | Bookings cancelled by customers or drivers |
| Cancellation Rate | Percentage of bookings cancelled by customers or drivers |
| Total Booking Value | Overall booking value |
| Successful Booking Value | Booking value generated from successful rides |
| Average Distance Travelled | Average ride distance across vehicle categories |
| Total Distance Travelled | Total distance covered across vehicle categories |

---

## Key Insights & Findings

### 1. Overall Booking Performance

- The dashboard records approximately **148.77K total bookings**.
- Completed bookings represent the largest category in the booking status distribution.
- Booking volumes fluctuate throughout the year, with July showing the highest monthly ride volume in the displayed trend.
- February records the lowest monthly booking volume in the displayed trend.

---

### 2. Vehicle Type Performance

- Auto records the highest total booking value at approximately **12.88M**.
- eBike/Bike contributes approximately **11.46M** in booking value.
- Go Mini generates approximately **10.34M** in booking value.
- Auto also records the highest total distance travelled among the displayed vehicle categories.

---

### 3. Revenue Analysis

- UPI represents the largest booking value contribution among the displayed payment methods.
- Cash is the second-largest payment method by booking value.
- The dashboard includes a Top 5 Customers analysis based on booking value.
- Ride distance distribution is relatively consistent across the days of the month.

---

### 4. Cancellation Analysis

- The dashboard reports approximately **37.43K cancelled bookings**.
- The displayed cancellation rate is approximately **25%**.
- Customer and driver cancellations are analysed separately.
- Cancellation reasons are examined to identify recurring issues affecting ride completion.

---

### 5. Customer & Driver Ratings

- Customer ratings remain relatively consistent across vehicle categories, averaging approximately **4.40**.
- Driver ratings average approximately **4.23** across most vehicle categories.
- The dashboard enables comparison of customer and driver satisfaction across different vehicle types.

---

## DAX Measures

The project uses three DAX measures to calculate booking volume and cancellation metrics.

### 1. Total Bookings

Calculates the total number of booking records.

```DAX
TotalBooking =
COUNTROWS(ncr_ride_bookings)
```

### 2. Cancelled Bookings

Calculates the number of bookings cancelled by customers or drivers.

```DAX
CanceledBookings =
CALCULATE(
    COUNTROWS(ncr_ride_bookings),
    ncr_ride_bookings[Booking Status]
        IN {
            "Cancelled by Driver",
            "Cancelled by Customer"
        }
)
```

### 3. Cancellation Percentage

Calculates the percentage of bookings cancelled by customers or drivers relative to total bookings.

```DAX
CanceledPercentage =
DIVIDE(
    [CanceledBookings],
    [TotalBooking],
    0
) * 100
```

**Note:** The cancellation measure includes customer and driver cancellations. Bookings marked as "No Driver Found" are not included in this calculation.

---

## Key Dashboards / Screenshots

The Power BI report consists of five analytical pages.

### Dashboard
![Uber Analytics Dashboard](screenshots/Dashboard.gif)

### 1. Overall Dashboard

![Overall Dashboard](screenshots/Overall.png)

#### Shows platform-level KPIs and booking performance:

- Total Bookings
- Booking Status Breakdown
- Monthly Ride Volume
- Date Range Selection
- Booking Completion and Cancellation Distribution

### 2. Vehicle Type Analysis

![Vehicle Type Dashboard](screenshots/VehicleType.png)

#### Highlights:

- Total Booking Value by Vehicle Type
- Successful Booking Value
- Average Distance Travelled
- Total Distance Travelled
- Vehicle Category Comparison

### 3. Revenue Analysis

![Revenue Dashboard](screenshots/Revenue.png)

#### Focus areas:

- Ride Distance Distribution
- Revenue by Payment Method
- Top 5 Customers by Booking Value
- Date Range Selection
- Payment Method Contribution

### 4. Cancellation Analysis

![Cancellation Dashboard](screenshots/Cancellation.png)

#### Key analysis:

- Cancelled Rides by Customers
- Cancelled Rides by Drivers
- Customer Cancellation Reasons
- Driver Cancellation Reasons
- Total Bookings
- Successful Bookings
- Cancelled Bookings
- Cancellation Rate

### 5. Ratings Analysis

![Ratings Dashboard](screenshots/Ratings.png)

#### Insights:

- Customer Ratings by Vehicle Type
- Driver Ratings by Vehicle Type
- Customer Satisfaction Comparison
- Driver Satisfaction Comparison

---

## Project Structure

```text
Uber-Ride-Bookings-Analysis
│
├── README.md
│
├── data
│   └── ncr_ride_bookings.csv
│
├── powerbi
│   └── Uber-Ride-Bookings-Analysis.pbix
│
├── screenshots
│   ├── Overall.png
│   ├── VehicleType.png
│   ├── Revenue.png
│   ├── Cancellation.png
│   ├── Ratings.png
│   ├── DataModeling.png
│   └── Screenshot (684).png
│
└── docs
    └── project_notes.md
```

---

## Future Improvements

#### Possible extensions:

- Introduce a dedicated calendar table for advanced time-based analysis.
- Develop additional DAX measures for revenue and booking performance.
- Implement geographical analysis of pickup and drop locations.
- Analyse peak-hour demand and vehicle availability.
- Develop deeper customer segmentation and behavioural analysis.
- Explore booking completion trends across different vehicle categories.

---

#### Author

Janakiram Yandapalli

#### LinkedIn

www.linkedin.com/in/janaki-ram-yandapalli

#### GitHub

https://github.com/yan-jan-ram

