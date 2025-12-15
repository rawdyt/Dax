# Dax

### Dashboard Link : https://app.powerbi.com/groups/me/reports/2dfc8ca6-15ec-4841-9c98-18d91263f1e3/72d0cdc6c7ac68acedce?experience=power-bi

I have practice the below DAX queries and created simple Dashboard. This project is more focused on the DAX functions due to that I have created a simple Dashboard.

### DAX queries used

1)     Total Orders = COUNTROWS(Sales)
       Total Customers = DISTINCTCOUNT(Sales[CustomerID])

2)     Clean Quantity =
       IF(Sales[Quantity] > 0,
       VALUE(Sales[Quantity]),
       BLANK())

3)     Total Revenue =
       SUMX(Sales,[Clean Quantity] * [Clean Price]) 

4)     AOV =
       DIVIDE([Total_Revenue], [Total Orders])

5)     Completed Revenue =
       CALCULATE(
       [Total_Revenue],
       Sales[OrderStatus] IN {"Completed","completed"})

6)     High Value Revenue =
       CALCULATE(
       [Total_Revenue],
       FILTER(Sales, [Clean Price] > 150))

7)     Sales YTD =
       CALCULATE(
       [Total_Revenue], DATESYTD(Calendar[Date]))

8)     Sales Last Month =
       CALCULATE([Total Revenue],
       DATEADD(Calendar[Date], -1, MONTH))

9)     Product Rank = 
       RANKX(ALL(Sales[Product]),
       [Total Revenue], , DESC)

10)     Revenue % =
        DIVIDE(
        [Total Revenue],
        CALCULATE([Total Revenue], ALL(Sales)))

11)     Return Rate =
        DIVIDE(
        CALCULATE(COUNTROWS(Sales), Sales[OrderStatus] =     
        "Returned"), [Total Orders])


### Simple Dashboard Image

![Sales Dashboard 1](https://raw.githubusercontent.com/rawdyt/Dax/main/Screenshot%202025-12-16%20002043.png)
