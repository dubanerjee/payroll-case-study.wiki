Payroll Case Study

Specification:

* Some employees work by the hour. They are paid an hourly rate that is one of the fields in their hourly record. They submit daily time cards that record the date and number of hours worked. If they work more than 8 hours per day, they are paid 1.5 times their normal rate for those extra hours. They are paid every Friday.
* Some employees are paid a flat salary. They are paid on the last working day of the month. Their monthly salary is one of the fields in their employee record.
* Some of the salaried employees are paid a commission based on their sales. They submit sales receipts that record the date and amount of the sale. Their commission rate is a field in their employee record. They are paid every other Friday.
* Employees can select their method of payment. They may have their paychecks mailed to the postal address of their choice, have their paychecks held for pickup by the paymaster, or request that their paychecks be directly deposited into the bank account of their choice.
* Some employees belong to the union. Their employee record has a field for the weekly dues rate. Their dues must be deducted from their pay. Also, the union may assess service charges against individual union members from time to time. These service charges are submitted by the union on a weekly basis and must be deducted from the appropriate employee's next pay amount.
* The payroll application with run once each working day an dpay the appropriate employees on that day. The system will be told what date the employees are to be paid to, so it will generate payments for records from the last time the employee was paid up to the specified date.

Use cases:

1. Add a new employee
2. Delete an employee
3. Post a time card
4. Post a sales receipt
5. Post a union service charge
6. Change employee details (e.g., hourly rate, dues rate, etc.)
7. Run the payroll for today.

# Add a new employee

**Mime-type**: application/vnd.org.dubanerjee.payroll.basic-employee.v1+json

**Sample: Add new hourly employee**

    {
        "employeeId": "1234",
        "name": "John Doe",
        "address": {
            "street": "123 Main St.",
            "city": "Houston",
            "state": "TX",
            "zip": "77407"
        },
        "payType": {
            "type": "Hourly",
            "hourlyRate": 15.00
        }
    }

**Sample: Add new salaried employee**

    {
        "employeeId": "1234",
        "name": "John Doe",
        "address": {
            "street": "123 Main St.",
            "city": "Houston",
            "state": "TX",
            "zip": "77407"
        },
        "payType": {
            "type": "Salary",
            "monthlySalary": 3000.00
        }
    }

**Sample: Add new commissioned employee**

    {
        "employeeId": "1234",
        "name": "John Doe",
        "address": {
            "street": "123 Main St.",
            "city": "Houston",
            "state": "TX",
            "zip": "77407"
        },
        "payType": {
            "type": "Commission",
            "monthlySalary": 3000.00,
            "commissionRate": 50.00
        }
    }

# Post Timecard

**Mime-type**: application/vnd.org.dubanerjee.payroll.time-card.v1+json

    {
        "employeeId": "1234",
        "date": "2017-07-23",
        "hours": 10.0
    }

# Post Sales Receipt

**Mime-type**: application/vnd.org.dubanerjee.payroll.sales-receipt.v1+json

    {
        "employeeId": "1234",
        "date": "2017-07-23",
        "amount": 150.00
    }

# Post Service Charge

**Mime-type**: application/vnd.org.dubanerjee.payroll.union-service-charge.v1+json

    {
        "memberId": "2345",
        "amount": 50.00
    }

# Change Employee Details

* Name: **Mime-type**: text/plain
* Address: **Mime-type**: application/vnd.org.dubanerjee.payroll.address.v1+json

    {
            "street": "123 Main St.",
            "city": "Houston",
            "state": "TX",
            "zip": "77407"
    }

* Pay type: application/vnd.org.dubanerjee.payroll.pay-type.v1+json

**Hourly:**

    {
        "type": "Hourly",
        "hourlyRate": 15.00
    }

**Salary:**

    {
        "type": "Salary",
        "monthlySalary": 3000.00
    }

**Commissioned:**

    {
        "type": "Commission",
        "monthlySalary": 3000.00,
        "commissionRate": 50.00
    }

* Pay method: application/vnd.org.dubanerjee.payroll.pay-method.v1+json

**Hold:**

    {
        "method": "Hold"
    }

**Direct Deposit:**

    {
        "method": "Direct",
        "bank": "1st Bank",
        "account": "12345"
    }

**Mail:**

    {
        "method": "Mail",
        "address": {
            "street": "123 Main St.",
            "city": "Houston",
            "state": "TX",
            "zip": "77407"
        }
    }

* Union Membership: application/vnd.org.dubanerjee.payroll.union-membership.v1+json

**Join:**

    {
        "membership": "Active",
        "memberId": "12345",
        "dues": 15.00
    }

**Withdraw:**

    {
        "membership": "None"
    }