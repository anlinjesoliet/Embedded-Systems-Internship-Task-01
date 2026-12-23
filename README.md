# Virtual Sensor Interface Specification and Validation

**Embedded Systems Internship | Task 01 – Define Interfaces**

## Project Overview

This project defines and validates a virtual interface for a simulated sensor monitoring system using a supplied synthetic dataset.

The project uses 24 sample records containing six fields: sample ID, timestamp, sensor type, sensor value, threshold, and status.

## Objectives

- Define the virtual sensor data interface.
- Specify field names, data types, and validation rules.
- Record assumptions and limitations.
- Validate normal input, missing input, and constraint violations.
- Document expected and observed test results.

## Tools Used

- Microsoft Excel
- Power Query
- Microsoft Word
- Snipping Tool

## Dataset and Interface

The primary input is `practice-data.csv`.

The interface contains the following fields:

| Field | Data type | Description |
|---|---|---|
| sample_id | Text | Synthetic sample identifier |
| timestamp | ISO 8601 text | UTC date and time |
| sensor | Text | Sensor category |
| value | Number | Fictional sensor reading |
| threshold | Number | Fictional threshold value |
| status | Text | Sample status |

The data dictionary does not specify measurement units. V, A, and °C are documented as proposed units for voltage, current, and temperature respectively, not verified hardware measurements.

## Workflow

1. Reviewed the supplied practice dataset and data dictionary.
2. Imported the CSV data into Excel.
3. Organised the six interface fields.
4. Defined data types and validation rules.
5. Recorded assumptions and limitations.
6. Executed three validation test cases.
7. Prepared the processed workbook and validation evidence.

## Validation Results

| Test ID | Test case | Expected result | Observed result |
|---|---|---|---|
| T01 | Normal input | ACCEPTED | ACCEPTED |
| T02 | Missing or empty input | REJECTED | REJECTED |
| T03 | Constraint violation | REJECTED | REJECTED |

All three test cases passed according to the documented validation rules. The constraint-violation test uses an unsupported sensor category as a project-level validation assumption.

## Assumptions and Limitations

- The dataset contains fictional practice values.
- Sample IDs are treated as text.
- Timestamps are expected in ISO 8601 UTC format.
- The observed sensor categories are voltage, current, and temperature.
- The observed status values are open, pending, and closed.
- No physical sensors or live hardware were connected.
- Proposed measurement units have not been verified against hardware.
- Validation was performed using a limited set of three test cases.

## Project Files

- `Task_01_Define_Interfaces.xlsx` – Main workbook containing interface specification, input data, validation, assumptions, and summary.
- `Processed_Sensor_Data.xlsx` – Processed sensor dataset.
- `README_Task01.docx` – Project report.
- `Evidence/` – Validation screenshot evidence.
- `Input/` – Original input files, where included.

## Conclusion

The task demonstrates the definition of a virtual sensor data interface, documentation of assumptions, and validation of simulated input data using Microsoft Excel.
