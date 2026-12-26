# Sensor Monitor Prototype Documentation

## 1. Introduction

This project documents a simulated sensor monitoring prototype as part of the Embedded Systems Internship Task 04.

The system uses fictional voltage, current and temperature sensor readings to demonstrate threshold monitoring.

## 2. Objective

- Document the virtual sensor monitoring system.
- Explain the virtual wiring connections.
- Compare sensor readings with their thresholds.
- Record validation results.
- Identify system limitations.

## 3. Input Data

The supplied practice dataset contains 24 records and six fields.

| Field | Description |
|---|---|
| sample_id | Unique sample identifier |
| timestamp | Date and time of reading |
| sensor | Sensor category |
| value | Fictional sensor reading |
| threshold | Comparison limit |
| status | Existing record status |

Refer to data-dictionary.csv for field meanings and units.

## 4. System Working Principle

1. Sensor readings are represented as simulated input data.
2. The input data is stored in CSV format.
3. Each sensor value is compared with its threshold.
4. Values greater than the threshold are marked ABOVE_THRESHOLD.
5. Other values are marked WITHIN_THRESHOLD.
6. The result is saved in working-output.csv.

## 5. Prototype Output

The output contains the original six fields and one additional field called threshold_result.

The original input data is preserved.

## 6. Validation

Three validation scenarios are documented:

- Normal input.
- Missing or empty input.
- Constraint violation.

Refer to validation/validation-results.csv for expected results, observed results and evidence references.

## 7. Assumptions

- All supplied records are fictional.
- Sensor readings are practice values.
- Threshold comparison uses value > threshold.
- No physical sensor hardware is connected.
- Missing values are not silently replaced.
- Additional invalid examples are synthetic.

## 8. Limitations

- No real-time sensor readings.
- No physical hardware implementation.
- No wireless communication testing.
- No actual alarm or notification system.
- No real-world environmental testing.
- Sensor units are not specified in the supplied data dictionary.

## 9. Conclusion

The project demonstrates the documentation of a virtual sensor monitoring prototype. It preserves the supplied input, creates a working output, documents virtual wiring and records validation scenarios.

The prototype is for learning and documentation purposes only.
