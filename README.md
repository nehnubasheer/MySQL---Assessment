# MySQL---Assessment

# Data Cleaning:

## Handling Missing Values and Outliers:

### Impute the mean (rounded) for four columns:

SET @avg_wh   = (SELECT ROUND(AVG(WarehouseToHome))             FROM customer_churn);
SET @avg_hr   = (SELECT ROUND(AVG(HourSpendOnApp))              FROM customer_churn);
SET @avg_hike = (SELECT ROUND(AVG(OrderAmountHikeFromlastYear)) FROM customer_churn);
SET @avg_day  = (SELECT ROUND(AVG(DaySinceLastOrder))           FROM customer_churn);
UPDATE customer_churn SET WarehouseToHome             = @avg_wh   WHERE WarehouseToHome             IS NULL;
UPDATE customer_churn SET HourSpendOnApp              = @avg_hr   WHERE HourSpendOnApp              IS NULL;
UPDATE customer_churn SET OrderAmountHikeFromlastYear = @avg_hike WHERE OrderAmountHikeFromlastYear IS NULL;
UPDATE customer_churn SET DaySinceLastOrder           = @avg_day  WHERE DaySinceLastOrder           IS NULL;

### Impute the mode for Tenure, CouponUsed and OrderCount:

SET @mode_tenure = (SELECT Tenure FROM customer_churn
                    WHERE Tenure IS NOT NULL
                    GROUP BY Tenure ORDER BY COUNT(*) DESC LIMIT 1);

SET @mode_coupon = (SELECT CouponUsed FROM customer_churn
                    WHERE CouponUsed IS NOT NULL
                    GROUP BY CouponUsed ORDER BY COUNT(*) DESC LIMIT 1);

SET @mode_order  = (SELECT OrderCount FROM customer_churn
                    WHERE OrderCount IS NOT NULL
                    GROUP BY OrderCount ORDER BY COUNT(*) DESC LIMIT 1);

UPDATE customer_churn SET Tenure     = @mode_tenure WHERE Tenure     IS NULL;

UPDATE customer_churn SET CouponUsed = @mode_coupon WHERE CouponUsed IS NULL;

UPDATE customer_churn SET OrderCount = @mode_order  WHERE OrderCount IS NULL;

### Remove outliers in WarehouseToHome:

DELETE FROM customer_churn WHERE WarehouseToHome > 100;

## Dealing with Inconsistencies:

### Fix inconsistent labels:

UPDATE customer_churn SET PreferredLoginDevice = 'Mobile Phone'
WHERE PreferredLoginDevice = 'Phone';

UPDATE customer_churn SET PreferedOrderCat = 'Mobile Phone'
WHERE PreferedOrderCat = 'Mobile';

### Standardize payment modes:

UPDATE customer_churn SET PreferredPaymentMode = 'Cash on Delivery' WHERE PreferredPaymentMode = 'COD';
UPDATE customer_churn SET PreferredPaymentMode = 'Credit Card'      WHERE PreferredPaymentMode = 'CC';

## Data Transformation:

### Column Renaming:

ALTER TABLE customer_churn CHANGE COLUMN PreferedOrderCat PreferredOrderCat VARCHAR(20);
ALTER TABLE customer_churn CHANGE COLUMN HourSpendOnApp   HoursSpentOnApp   INT;

### Create the new columns:

ALTER TABLE customer_churn
  ADD COLUMN ComplaintReceived VARCHAR(3),
  ADD COLUMN ChurnStatus       VARCHAR(10);
UPDATE customer_churn
SET ComplaintReceived = IF(Complain = 1, 'Yes', 'No'),
    ChurnStatus       = IF(Churn    = 1, 'Churned', 'Active');

### Column Dropping:

ALTER TABLE customer_churn DROP COLUMN Churn, DROP COLUMN Complain;

## Data Exploration and Analysis:

### Count of churned and active customers:

SELECT ChurnStatus, COUNT(*) AS CustomerCount
FROM customer_churn
GROUP BY ChurnStatus;

### Average tenure and total cashback of churned customers:

SELECT ROUND(AVG(Tenure), 2) AS AvgTenure, SUM(CashbackAmount) AS TotalCashback
FROM customer_churn
WHERE ChurnStatus = 'Churned';

### Percentage of churned customers who complained:

SELECT ROUND(100 * SUM(ComplaintReceived = 'Yes') / COUNT(*), 2) AS PctChurnedComplained
FROM customer_churn
WHERE ChurnStatus = 'Churned';

### City tier with the most churned Laptop & Accessory customers:

SELECT CityTier, COUNT(*) AS ChurnedCustomers
FROM customer_churn
WHERE ChurnStatus = 'Churned' AND PreferredOrderCat = 'Laptop & Accessory'
GROUP BY CityTier
ORDER BY ChurnedCustomers DESC
LIMIT 1;

### Most preferred payment mode among active customers:

SELECT PreferredPaymentMode, COUNT(*) AS CustomerCount
FROM customer_churn
WHERE ChurnStatus = 'Active'
GROUP BY PreferredPaymentMode
ORDER BY CustomerCount DESC
LIMIT 1;

### Total order amount hike for single customers who prefer mobile phones:

SELECT SUM(OrderAmountHikeFromlastYear) AS TotalOrderAmountHike
FROM customer_churn
WHERE MaritalStatus = 'Single' AND PreferredOrderCat = 'Mobile Phone';

### Average devices registered for UPI customers:

SELECT ROUND(AVG(NumberOfDeviceRegistered), 2) AS AvgDevices
FROM customer_churn
WHERE PreferredPaymentMode = 'UPI';

### City tier with the most customers:

SELECT CityTier, COUNT(*) AS CustomerCount
FROM customer_churn
GROUP BY CityTier
ORDER BY CustomerCount DESC
LIMIT 1;

### Gender that used the most coupons:

SELECT Gender, SUM(CouponUsed) AS TotalCoupons
FROM customer_churn
GROUP BY Gender
ORDER BY TotalCoupons DESC
LIMIT 1;

### Customers and maximum hours on app per category:

SELECT PreferredOrderCat, COUNT(*) AS CustomerCount, MAX(HoursSpentOnApp) AS MaxHours
FROM customer_churn
GROUP BY PreferredOrderCat;

### Total order count for credit card customers with the maximum satisfaction score:

SELECT SUM(OrderCount) AS TotalOrderCount
FROM customer_churn
WHERE PreferredPaymentMode = 'Credit Card'
  AND SatisfactionScore = (SELECT MAX(SatisfactionScore) FROM customer_churn);

### Average satisfaction score of customers who complained:

SELECT ROUND(AVG(SatisfactionScore), 2) AS AvgSatisfaction
FROM customer_churn
WHERE ComplaintReceived = 'Yes';

### Preferred order categories among customers who used more than 5 coupons:

SELECT DISTINCT PreferredOrderCat
FROM customer_churn
WHERE CouponUsed > 5;

### Top 3 categories by average cashback:

SELECT PreferredOrderCat, ROUND(AVG(CashbackAmount), 2) AS AvgCashback
FROM customer_churn
GROUP BY PreferredOrderCat
ORDER BY AvgCashback DESC
LIMIT 3;

### Payment modes with average tenure of 10 months and more than 500 orders:

SELECT PreferredPaymentMode, ROUND(AVG(Tenure), 2) AS AvgTenure, SUM(OrderCount) AS TotalOrders
FROM customer_churn
GROUP BY PreferredPaymentMode
HAVING ROUND(AVG(Tenure)) = 10 AND SUM(OrderCount) > 500;

### Distance categories and churn status breakdown:

SELECT CASE
         WHEN WarehouseToHome <= 5  THEN 'Very Close Distance'
         WHEN WarehouseToHome <= 10 THEN 'Close Distance'
         WHEN WarehouseToHome <= 15 THEN 'Moderate Distance'
         ELSE 'Far Distance'
       END AS DistanceCategory,
       ChurnStatus,
       COUNT(*) AS CustomerCount
FROM customer_churn
GROUP BY DistanceCategory, ChurnStatus
ORDER BY FIELD(DistanceCategory, 'Very Close Distance','Close Distance','Moderate Distance','Far Distance'),
         ChurnStatus;

### Married, Tier 1 customers with above-average order count:

SELECT *
FROM customer_churn
WHERE MaritalStatus = 'Married'
  AND CityTier = 1
  AND OrderCount > (SELECT AVG(OrderCount) FROM customer_churn);

### Create customer_returns and insert the data:

CREATE TABLE customer_returns (
    ReturnID     INT PRIMARY KEY,
    CustomerID   INT,
    ReturnDate   DATE,
    RefundAmount INT
);
INSERT INTO customer_returns (ReturnID, CustomerID, ReturnDate, RefundAmount) VALUES
 (1001, 50022, '2023-01-01', 2130),
 (1002, 50316, '2023-01-23', 2000),
 (1003, 51099, '2023-02-14', 2290),
 (1004, 52321, '2023-03-08', 2510),
 (1005, 52928, '2023-03-20', 3000),
 (1006, 53749, '2023-04-17', 1740),
 (1007, 54206, '2023-04-21', 3250),
 (1008, 54838, '2023-04-30', 1990);

### Return details for churned customers who complained:

SELECT r.ReturnID, r.ReturnDate, r.RefundAmount, c.*
FROM customer_returns r
JOIN customer_churn c ON c.CustomerID = r.CustomerID
WHERE c.ChurnStatus = 'Churned' AND c.ComplaintReceived = 'Yes';

