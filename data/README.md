# Data

## Provenance

The Terra Nova dataset was supplied as course material. Terra Nova Coffee is a real company; whether
these particular records are real or synthetic was not disclosed to students, and several markers in
the files — fabricated-looking office addresses and contact details, a `terranova.coffee` email
domain — suggest at minimum heavy synthesis.

Identifying fields arrived **pre-redacted** in the files as received. Six features are masked:
`FirstName`, `LastName`, `Email`, `SupervisorID`, `PayGrade`, and course `Instructor`. No
un-redaction was attempted or is possible from these files.

Worth confirming with the course instructor that this material carries no redistribution
restriction. Note that the same data is already embedded inside the packaged `.twbx` workbooks
published to Tableau Public, so if the answer comes back unfavorably, removing this directory would
not be sufficient on its own — the published vizzes would need to come down too.

## `raw/` — as supplied

| File | Rows | Grain |
|---|---|---|
| `tnla_employee_data_student.csv` | 6,000 | One row per employee |
| `tnla_enrollment_data.csv` | 5,789 | One row per enrollment instance |
| `tnla_course_data.csv` | 6 | One row per course |
| `tnla_regional_data.csv` | 6 | One row per office location |

**Employees** — `EmployeeID`, `LocationID`, `Country`, `JobRole`, `Tenure` (years, decimal), plus the
redacted fields listed above.

**Enrollments** — `EnrollmentID`, `EmployeeID`, `CourseID`, `CourseModality` (In-Person / Online Live
/ Async), `CourseStartDate`, `CourseEndDate`, `CompletionFlag`, `Intake_Proficiency`,
`Outcome_Proficiency` (0–100 scales), `Status`, `Sys`.

**Courses** — `CourseID`, `CourseName`, `DurationDays`, `Credits`, `AvailableModalities`.

**Locations** — `LocationID`, `OfficeName`, address fields, `Country`, `OpeningDate`, `TimeZone`,
`Latitude`, `Longitude`. Six offices: London, Toronto, New York City, Mexico City, Singapore, Warsaw.

## `interim/` — merged analysis table

`tnla_enroll_data_final.csv` — 9,877 rows, 29 features. This is the table both dashboards are built
on. Each row is an enrollment instance carrying the employee's attributes, the course's attributes,
the enrollment's own fields, and calculated columns derived from the two.

**The one thing to know before writing a measure against this table:** the merge runs outward from
the employee side, so all 6,000 employees appear whether or not they ever enrolled. 5,789 rows carry
a real `EnrollmentID`; the remaining 4,088 are non-enrolled employees with null enrollment fields and
`EnrollmentCount = 0`. Row count is therefore not an enrollment count.

`tnla_combined.xlsx` — the Excel-side intermediate from the same merge.

## Rebuilding the preparation script

The original Python is not recoverable (`combine.py` and `combine.ipynb` are present at zero bytes).
The merge is reproducible from `raw/`: join enrollments to employees on `EmployeeID`, left from the
employee side; join courses on `CourseID`; join location attributes on `LocationID`; then derive
`EnrollmentCount` and net proficiency gain (`Outcome_Proficiency − Intake_Proficiency`). Tenure
banding and job-role grouping were applied downstream in Tableau rather than in the source table.
