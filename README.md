# Sales data analysis

A Python program that turns a year of sales records into an annual report. This was the final project for CMPSC 131 at Penn State.

## What it reports

- Each salesperson's sales by quarter, with a yearly total
- Company totals by quarter and for the year
- The highest quarterly sales by one salesperson
- The best quarter overall

## Input

The program asks for the names of two text files:

| File | Format |
|---|---|
| Sales IDs | Salesperson IDs, separated by spaces or new lines |
| Sales data | One sale per line: `SalespersonID month salesAmount` |

Sales can be in any order. The report lists people in the order of the ID file. The course's sample files are not in this repo.

## Run it

```bash
python3 "Final Project.py"
```

## Code

| Function | Job |
|---|---|
| `getIDs` | Reads the IDs and sets up empty quarterly totals |
| `process_sales_data` | Adds each sale to the right person and quarter |
| `print_report` | Prints the table, totals and maximums |
