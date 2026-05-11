-- Turn on the Oracle output screen (Crucial!)
SET SERVEROUTPUT ON;

-- ==========================================
-- STEP 1: SETUP DATABASE & TABLES
-- ==========================================
-- (Optional: Drop table first so you don't get the 'Already Exists' error if you run it twice)
BEGIN
   EXECUTE IMMEDIATE 'DROP TABLE Employee';
EXCEPTION
   WHEN OTHERS THEN NULL;
END;
/

-- Create the table using Oracle's Data Types (NUMBER and VARCHAR2)
CREATE TABLE Employee (
    Emp_ID NUMBER PRIMARY KEY,
    Emp_Name VARCHAR2(50),
    Salary NUMBER(10,2),
    Department VARCHAR2(50)
);

-- ==========================================
-- STEP 2: INSERT SAMPLE DATA
-- ==========================================
-- Oracle requires separate lines for every insert!
INSERT INTO Employee VALUES (1, 'Amit Sharma', 50000, 'IT');
INSERT INTO Employee VALUES (2, 'Neha Patil', 60000, 'HR');
INSERT INTO Employee VALUES (3, 'Rahul Verma', 55000, 'IT');
INSERT INTO Employee VALUES (4, 'Priya Desai', 70000, 'Finance');
COMMIT;

-- ==========================================
-- STEP 3: CREATE THE STORED PROCEDURE WITH CURSOR
-- ==========================================
CREATE OR REPLACE PROCEDURE Fetch_Emp_By_Dept (p_dept_name IN VARCHAR2)
IS
    -- 1. Declare variables to hold the fetched data
    v_id Employee.Emp_ID%TYPE;
    v_name Employee.Emp_Name%TYPE;
    v_salary Employee.Salary%TYPE;

    -- 2. Declare the Parameterized Cursor
    CURSOR emp_cursor (c_dept VARCHAR2) IS
        SELECT Emp_ID, Emp_Name, Salary FROM Employee WHERE Department = c_dept;

BEGIN
    -- 3. Open the cursor and pass the input parameter into it
    OPEN emp_cursor(p_dept_name);

    -- 4. Start the loop to read row-by-row
    LOOP
        FETCH emp_cursor INTO v_id, v_name, v_salary;

        -- 5. Oracle's built-in magic to stop the loop when empty
        EXIT WHEN emp_cursor%NOTFOUND;

        -- 6. Print directly to the screen (No dummy table needed!)
        DBMS_OUTPUT.PUT_LINE('Found Employee: ID ' || v_id || ' | Name: ' || v_name || ' | Salary: ₹' || v_salary);
    END LOOP;

    -- 7. Close the cursor
    CLOSE emp_cursor;
END;
/

-- ==========================================
-- STEP 4: EXECUTE AND VIEW RESULTS
-- ==========================================
-- Use EXECUTE in Oracle (instead of CALL)
EXECUTE Fetch_Emp_By_Dept('IT');

-- You can test it again with a different parameter!
-- EXECUTE Fetch_Emp_By_Dept('HR');







2

-- 1. Setup the Base Tables
CREATE TABLE Customer (Cust_ID INT PRIMARY KEY, Name VARCHAR(50), City VARCHAR(50));
CREATE TABLE Account (Acc_No INT PRIMARY KEY, Cust_ID INT, Balance DECIMAL(10, 2), FOREIGN KEY (Cust_ID) REFERENCES Customer(Cust_ID));
CREATE TABLE Transaction (Trans_ID INT PRIMARY KEY, Acc_No INT, Trans_Type VARCHAR(20), Amount DECIMAL(10, 2), FOREIGN KEY (Acc_No) REFERENCES Account(Acc_No));

-- 2. Insert Data
INSERT INTO Customer VALUES (1, 'Rahul', 'Pune'), (2, 'Priya', 'Mumbai');
INSERT INTO Account VALUES (101, 1, 50000.00), (102, 2, 75000.00);
INSERT INTO Transaction VALUES (1001, 101, 'Deposit', 10000.00);

-- 3. Create a Complex View (Joining tables)
CREATE VIEW Transaction_Summary AS
SELECT t.Trans_ID, c.Name, a.Acc_No, t.Trans_Type, t.Amount
FROM Transaction t
JOIN Account a ON t.Acc_No = a.Acc_No
JOIN Customer c ON a.Cust_ID = c.Cust_ID;

-- 4. Create a Filtered View (Security)
CREATE VIEW Pune_Customers AS
SELECT Cust_ID, Name FROM Customer WHERE City = 'Pune';

-- 5. Show results
SELECT * FROM Transaction_Summary;
SELECT * FROM Pune_Customers;



3





-- 1. Create the parent table
CREATE TABLE Department (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(50) UNIQUE NOT NULL
);

-- 2. Create the child table with constraints
CREATE TABLE Student (
    Stud_ID INT PRIMARY KEY,
    Stud_Name VARCHAR(50) NOT NULL,
    Age INT CHECK (Age >= 18),
    Email VARCHAR(100) UNIQUE,
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES Department(Dept_ID)
);

-- 3. Insert Data
INSERT INTO Department VALUES (1, 'Computer Engineering'), (2, 'Information Technology');
INSERT INTO Student VALUES (101, 'Amit Sharma', 20, 'amit@gmail.com', 1);

-- 4. DDL Modifications
ALTER TABLE Student ADD City VARCHAR(30);
RENAME TABLE Student TO Student_Details;

-- 5. Cleanup commands (Run these only at the very end!)
-- TRUNCATE TABLE Student_Details;
-- DROP TABLE Student_Details;




