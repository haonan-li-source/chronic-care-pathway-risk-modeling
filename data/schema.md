# Competition Data Schema

This schema was read from the original 2026 ASA DataFest package. It is included to document the analytical inputs without redistributing patient-level records. Sizes are uncompressed byte counts from the supplied archive.

| Table | Uncompressed size | Fields |
|---|---:|---|
| `providers.csv` | 30,024,180 bytes | `DurableKey`, `ClinicianTitle`, `OfficeAddress`, `OfficeCity`, `OfficePostalCode`, `PrimaryDepartment`, `PrimarySpecialty`, `Type` |
| `tigercensuscodes.csv` | 99,499 bytes | `GEOID`, `PopulationValue`, `CENTLAT`, `CENTLON` |
| `departments.csv` | 1,111,217 bytes | `DepartmentKey`, `Address`, `City`, `County`, `DepartmentName`, `DepartmentSpecialty`, `DepartmentType`, `PostalCode`, `CensusTract` |
| `social_determinants.csv` | 345,610,654 bytes | `DisplayName`, `AnswerText`, `EncounterKey`, `PatientDurableKey`, `Domain` |
| `encounters.csv` | 1,471,088,251 bytes | `Date`, admission and discharge time components, `EncounterKey`, `PatientDurableKey`, encounter and visit types, provider keys, `DepartmentKey`, `PrimaryDiagnosisKey`, and encounter-type indicators |
| `patients.csv` | 137,521,512 bytes | `CensusBlockGroupFipsCode`, `DurableKey`, race, ethnicity, sex, marital status, smoking status, vital status, patient-portal status, sexual orientation, and `PatientBirthYearBin` |
| `diagnosis.csv` | 280,074,802 bytes | `DiagnosisKey`, `GroupName`, `GroupCode`, `DiagnosisName`, `DiagnosisValue` |

The encounter table contains the detailed admission, discharge, provider, department, diagnosis, and visit-type fields used to reconstruct longitudinal pathways. The public documentation intentionally summarizes its related time-component and binary indicator columns rather than reproducing patient-level examples.
