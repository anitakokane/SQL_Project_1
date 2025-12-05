1. ##### Customer Table

   **CustomerID**

   **Name**

   **Email**

   **Address**

   CREATE TABLE Customers(

       Customer\_id INT,

       Customer\_Name VARCHAR(50),

       Email VARCHAR(30),

       Address VARCHAR(100)

   );

   

* **INSERT at least 5 Customers into the Customer table**

  INSERT INTO Customers (Customer\_id, Customer\_Name, Email, Address)

  VALUES

  (1, 'Alice', 'alice@gmail.com', '123 Park Street'),

  (2, 'Bob', 'bob@gmail.com', '56 Green Avenue'),

  (3, 'Charlie', 'charlie@gmail.com', '78 Lake View'),

  (4, 'Alice', 'alice.west@gmail.com', '90 Hill Road'),

  (5, 'David', 'david@gmail.com', '12 Sunset Colony');

  

  

* **Retrieve all Customers Details**

  SELECT \* FROM Customers;

  

  

* **Update a Customers Address**

  UPDATE Customers

  SET Address = '999 New Lake Road'

  WHERE Customer\_id = 3;

  

  

* **Delete a Customer using their CustomerID**

  DELETE FROM Customers WHERE Customer\_id=2;

  

* **Display all Customers Whose name is 'Alice'**

  SELECT \* FROM Customers WHERE Customer\_Name='Alice';

  

  

  

  ##### **2.Order Table**

  CREATE TABLE Orders(

  OrderID INT PRIMARY KEY,

      customer\_id INT,

      OrderDate DATE,

      TotalAmount DECIMAL(10,2),

      FOREIGN KEY (customer\_id) REFERENCES Customers(Customer\_id)

  );

  

  

  

* **INSERT at least 5 sample Orders into the Orders table**

  INSERT INTO Orders (OrderID, customer\_id, OrderDate, TotalAmount)

  VALUES

  (101, 1, '2025-01-10', 1200.50),

  (102, 3, '2025-01-15', 850.00),

  (103, 1, '2025-02-01', 430.75),

  (104, 3, '2025-02-10', 999.00),

  (105, 4, '2025-02-20', 1500.25);

  

  

* **Retrieve all Orders made by a specific Customer**

  SELECT \* FROM Orders

  WHERE customer\_id=1;

  

  

* **Update an Order's total Amount**

  UPDATE Orders

  SET TotalAmount = 500.00

  WHERE OrderID = 103;

  

  

* **Delete an Order using it's OrderID**

  DELETE FROM Orders where OrderID=4;

  

  

* **Retrieve orders placed in the last 30 days.**

  SELECT \*

  FROM Orders

  WHERE OrderDate >= DATE\_SUB(CURDATE(), INTERVAL 30 DAY);

  

  



* **Retrieve the highest, lowest, and average order amount using aggregate functions.**

  SELECT

      MAX(TotalAmount) AS HighestOrder,

      MIN(TotalAmount) AS LowestOrder,

      AVG(TotalAmount) AS AverageOrder

  FROM Orders;

  

  

  

  

  ##### 3.Product Table

  

  

  CREATE TABLE Products(

  ProductID  INT PRIMARY KEY,

  ProductName VARCHAR(50),

  Price DECIMAL(10,2),

  Stock INT

  );

  

  

* **Insert at least 5 sample products into the Products table.**

  INSERT INTO Products (ProductID, ProductName, Price, Stock)

  VALUES

  (1, 'Wireless Mouse', 750, 25),

  (2, 'Keyboard', 1200, 15),

  (3, 'USB Cable', 250, 0),

  (4, 'Bluetooth Speaker', 1800, 10),

  (5, 'Laptop Stand', 950, 20);

  

  

* **Retrieve all products sorted by price in descending order.**

  select \* from Products;

  

  

* **Retrieve all products sorted by price in descending order.**

  select \* from Products ORDER BY Price DESC;

  

  

* **Update the price of a specific product.**

  Update Products set Price=2000 WHERE ProductID=2;

  

  

* **Delete a product if it's out of stock.**

  DELETE FROM Products WHERE Stock = 0;

  

  

* **Retrieve products whose price is between 2500 and ₹2000.**

  SELECT \*

  FROM Products

  WHERE Price BETWEEN 500 AND 2000;

  

  

* **Retrieve the most expensive and cheapest product using MAX() and MIN().**

  SELECT MAX(Price) ,MIN(Price) FROM Products;

  

  

  

  ##### 4.OrderDetails Table

  

  

  CREATE TABLE OrderDetails(

  OrderdetailID INT primary key auto\_increment,

  OrderID INT ,

  ProductID INT,

  Quantity INT,

  Sub\_Total INT,

  foreign key(OrderID) references orders(OrderID),

  foreign key(ProductID) references products(ProductID)

  );

  

  

* **Insert at least 5 sample records into the OrderDetails table.**

  INSERT INTO OrderDetails ( OrderID, ProductID, Quantity, Sub\_Total)

  VALUES

  ( 101, 1, 2, 1500),     

  ( 101, 2, 1, 250),        

  ( 102, 2, 1, 1200),      

  ( 103, 5, 2, 1900),       

  ( 104, 4, 1, 1800);  

  

  

  

* **Retrieve all order details for a specific order.**

  SELECT \*

  FROM OrderDetails

  WHERE OrderID = 101;

  

  

* **Calculate the total revenue generated from all orders using SUM().**

  SELECT SUM(Sub\_Total) AS TotalRevenue

  FROM OrderDetails;

  

  

* **Retrieve the top 3 most ordered products.**

  SELECT ProductID, SUM(Quantity) AS TotalSold

  FROM OrderDetails

  GROUP BY ProductID

  ORDER BY TotalSold DESC

  LIMIT 3;

  

  

* **Count how many times a specific product has been sold using COUNT().**

  SELECT COUNT(\*) AS TimesSold

  FROM OrderDetails

  WHERE ProductID = 1;

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

