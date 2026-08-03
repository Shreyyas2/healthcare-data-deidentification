# Healthcare Data De-Identification Pipeline

A Python/Pandas project that takes a synthetic patient-level healthcare dataset and transforms it into a de-identified version — generalizing or removing fields that could identify a specific individual, while preserving the data's usefulness for analysis.

## Why this project

Healthcare data is highly sensitive and a common target for identity theft, insurance fraud, and blackmail — health records are known to sell for more on illegal markets than credit card numbers, largely because they combine enough personal detail (name, DOB, address, insurance ID) to enable sustained fraud.

A common misconception is that simply removing a name is enough. It isn't. A well-known re-identification study found that roughly 87% of Americans could be uniquely identified using just three non-name fields: ZIP code, birth date, and gender. This is why real de-identification (and laws like HIPAA in the US) require **generalizing** identifying fields — not just deleting the obvious ones — while keeping the data statistically useful.

This project applies that same logic, at small scale, to a synthetic dataset.

## Dataset

- **500 synthetic clinic visit records** (outpatient — General Medicine, Pediatrics, Dental, Gynecology, ENT, Dermatology), generated for this project. No real patient data was used anywhere in this project.
- `raw_clinic_visits.csv` — the original, pre-transformation dataset
- `deidentified_clinic_data.csv` — the final, de-identified output

**Note:** the raw file is included here only because the dataset is fully synthetic. In any real-world setting, raw patient data should never be committed to a public repository, de-identified or not.

## What was transformed, and how

| Original Column | Risk | Treatment | Result Column |
|---|---|---|---|
| `Patient_ID` | Direct identifier | SHA-256 hash (irreversible, but consistent per patient) | `Anonymized_ID` |
| `Location` (exact city) | Re-identifiable when combined with other fields | Generalized to US region | `Region` |
| `Age` (exact) | Identifying, especially for older ages in small datasets | Dropped — `Age_Group` (already present) retained instead | *(removed)* |
| `Admission_Date` / `Discharge_Date` (exact) | Exact dates aid re-identification | Generalized to month + year | `Admission_Month_Year`, `Discharge_Month_Year` |
| `Clinical_Notes` (free text) | Could restate identifying details in prose | Regex-scrubbed: condition names replaced with `[CONDITION]`, numeric age-like mentions replaced with `[AGE]` | `Clinical_Notes_Scrubbed` |

`Condition_Type` was intentionally **kept** — a condition alone doesn't identify an individual, and removing it would significantly reduce the dataset's analytical value for no real privacy gain. The identifying risk was in the free text repeating it alongside other details, which is what the scrubbing step addresses.

**Known limitation:** the `[AGE]` regex pattern (`\b\d{1,3}\b`) is included to demonstrate the technique as it would apply to real clinical notes, which often contain numeric age mentions. This particular synthetic dataset's note templates don't include any numbers, so that specific replacement doesn't trigger on this data — included anyway for completeness and to show the intended approach.

## Tech used

- Python 3, Pandas
- `hashlib` for one-way ID hashing
- `re` (regex) for text pattern scrubbing
- Built and run in a Kaggle Notebook

## How to run

1. Open the notebook in Kaggle (or Jupyter locally)
2. Ensure `raw_clinic_visits.csv` is available in the input path
3. Run all cells top to bottom
4. Output: `deidentified_clinic_data.csv`

## What I'd improve next

- Extend the text-scrubbing regex to catch a wider range of identifying patterns (names via capitalization heuristics, phone-number-like patterns, etc.)
- Add a configurable k-anonymity check to verify no combination of remaining fields uniquely identifies a single row
- Package the transformation steps into a reusable function/CLI tool instead of notebook cells
