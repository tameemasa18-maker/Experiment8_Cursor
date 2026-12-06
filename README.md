# Experiment 8: PL/SQL Cursor Programs

## AIM
To write and execute PL/SQL programs using cursors and exception handling to manage runtime errors effectively and display appropriate messages.

## THEORY

A cursor is a pointer used to process query results row by row in PL/SQL.

### Types of Cursors

1. **Implicit Cursor:** Automatically created by Oracle for SQL statements.
2. **Explicit Cursor:** Declared and controlled by the programmer to process multiple rows.

### Types of Explicit Cursors

- **Simple Cursor:** Fetches multiple rows one by one.
- **Parameterized Cursor:** Accepts parameters to filter records.
- **Cursor FOR Loop:** Automatically opens, fetches, and closes the cursor.
- **%ROWTYPE Cursor:** Stores an entire row in a record variable.
- **Cursor with FOR UPDATE:** Locks selected rows for updating.

### Exception Handling

Exception handling is used to manage runtime errors in PL/SQL.

- **NO_DATA_FOUND:** Raised when a query returns no rows in a single-row fetch context.
- **OTHERS:** Handles other unexpected errors.

**Note:** Explicit cursor loops do not automatically raise `NO_DATA_FOUND` when they return zero rows. In the following programs, we use a counter and explicitly raise `NO_DATA_FOUND` when no records are processed.

---

## TABLE CREATION AND SAMPLE DATA

Run this setup code only once before executing Questions 1–5.

```sql
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30),
    salary NUMBER,
    dept_no NUMBER
);

INSERT ALL
    INTO employees VALUES (101, 'Arun', 'Manager', 50000, 10)
    INTO employees VALUES (102, 'Priya', 'Developer', 35000, 20)
    INTO employees VALUES (103, 'Rahul', 'Analyst', 30000, 10)
    INTO employees VALUES (104, 'Ayesha', 'Designer', 40000, 30)
    INTO employees VALUES (105, 'Kumar', 'Developer', 45000, 20)
SELECT * FROM DUAL;

COMMIT;
```

---

## Question 1: Simple Cursor with Exception Handling

**Write a PL/SQL program using a simple cursor to fetch employee names and designations from the employees table. Implement exception handling using NO_DATA_FOUND and OTHERS.**

### Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR emp_cursor IS
        SELECT emp_name, designation
        FROM employees;

    v_name employees.emp_name%TYPE;
    v_designation employees.designation%TYPE;
    v_count NUMBER := 0;

BEGIN
    OPEN emp_cursor;

    LOOP
        FETCH emp_cursor INTO v_name, v_designation;
        EXIT WHEN emp_cursor%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            'Name: ' || v_name ||
            ', Designation: ' || v_designation
        );

        v_count := v_count + 1;
    END LOOP;

    CLOSE emp_cursor;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;
        DBMS_OUTPUT.PUT_LINE('No employee records found.');

    WHEN OTHERS THEN
        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

### Output

```text
Name: Arun, Designation: Manager
Name: Priya, Designation: Developer
Name: Rahul, Designation: Analyst
Name: Ayesha, Designation: Designer
Name: Kumar, Designation: Developer
```

![Output1](output1.png)

---

## Question 2: Parameterized Cursor with Exception Handling

**Write a PL/SQL program using a parameterized cursor to retrieve employees whose salaries are within a given range.**

### Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR emp_cursor(low_sal NUMBER, high_sal NUMBER) IS
        SELECT emp_id, emp_name, salary
        FROM employees
        WHERE salary BETWEEN low_sal AND high_sal;

    v_count NUMBER := 0;

BEGIN
    FOR emp IN emp_cursor(30000, 40000) LOOP

        DBMS_OUTPUT.PUT_LINE(
            'ID: ' || emp.emp_id ||
            ', Name: ' || emp.emp_name ||
            ', Salary: ' || emp.salary
        );

        v_count := v_count + 1;
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'No employees found in the given salary range.'
        );

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

### Output

```text
ID: 102, Name: Priya, Salary: 35000
ID: 103, Name: Rahul, Salary: 30000
ID: 104, Name: Ayesha, Salary: 40000
```

![Output2](output2.png)

---

## Question 3: Cursor FOR Loop with Exception Handling

**Write a PL/SQL program using a cursor FOR loop to retrieve and display employee names and their department numbers.**

### Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR emp_cursor IS
        SELECT emp_name, dept_no
        FROM employees;

    v_count NUMBER := 0;

BEGIN
    FOR emp IN emp_cursor LOOP

        DBMS_OUTPUT.PUT_LINE(
            'Employee Name: ' || emp.emp_name ||
            ', Department Number: ' || emp.dept_no
        );

        v_count := v_count + 1;
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee records found.');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

### Output

```text
Employee Name: Arun, Department Number: 10
Employee Name: Priya, Department Number: 20
Employee Name: Rahul, Department Number: 10
Employee Name: Ayesha, Department Number: 30
Employee Name: Kumar, Department Number: 20
```

![Output3](output3.png)

---

## Question 4: Cursor with %ROWTYPE and Exception Handling

**Write a PL/SQL program using %ROWTYPE to fetch and display complete employee records.**

### Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR emp_cursor IS
        SELECT emp_id, emp_name, designation, salary
        FROM employees;

    v_emp emp_cursor%ROWTYPE;
    v_count NUMBER := 0;

BEGIN
    OPEN emp_cursor;

    LOOP
        FETCH emp_cursor INTO v_emp;
        EXIT WHEN emp_cursor%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            'ID: ' || v_emp.emp_id ||
            ', Name: ' || v_emp.emp_name ||
            ', Designation: ' || v_emp.designation ||
            ', Salary: ' || v_emp.salary
        );

        v_count := v_count + 1;
    END LOOP;

    CLOSE emp_cursor;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;
        DBMS_OUTPUT.PUT_LINE('No employee records found.');

    WHEN OTHERS THEN
        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

### Output

```text
ID: 101, Name: Arun, Designation: Manager, Salary: 50000
ID: 102, Name: Priya, Designation: Developer, Salary: 35000
ID: 103, Name: Rahul, Designation: Analyst, Salary: 30000
ID: 104, Name: Ayesha, Designation: Designer, Salary: 40000
ID: 105, Name: Kumar, Designation: Developer, Salary: 45000
```

![Output4](output4.png)

---

## Question 5: Cursor with FOR UPDATE Clause and Exception Handling

**Write a PL/SQL program using a cursor with FOR UPDATE to increase the salary of employees in department number 10 by 10%.**

### Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR emp_cursor IS
        SELECT emp_id, emp_name, salary
        FROM employees
        WHERE dept_no = 10
        FOR UPDATE OF salary;

    v_count NUMBER := 0;

BEGIN
    FOR emp IN emp_cursor LOOP

        UPDATE employees
        SET salary = salary * 1.10
        WHERE CURRENT OF emp_cursor;

        DBMS_OUTPUT.PUT_LINE(
            'Employee: ' || emp.emp_name ||
            ', Old Salary: ' || emp.salary ||
            ', New Salary: ' || (emp.salary * 1.10)
        );

        v_count := v_count + 1;
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('Salary updated successfully.');

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE(
            'No employees found in the specified department.'
        );

    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

### Output

```text
Employee: Arun, Old Salary: 50000, New Salary: 55000
Employee: Rahul, Old Salary: 30000, New Salary: 33000
Salary updated successfully.
```

![Output5](output5.png)

---

## RESULT

Thus, the PL/SQL programs using simple cursors, parameterized cursors, cursor FOR loops, %ROWTYPE, FOR UPDATE, and exception handling were executed successfully.
