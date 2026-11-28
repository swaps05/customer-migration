# Customer Master Data Migration: LEGACY → SAP

Transformation layer for the customer master data migration. A Jupyter notebook reads the LEGACY customer extract, profiles it, checks and cleans the data, applies the transformation spec and writes a flat file for the SAP load.

## What it does
1. Reads `data/CustomerExtract.csv` (100 customers × 183 fields) and the spec `data/Spec.xlsx`
2. Profiles the data, including a check of **populated fields vs. the spec's "Field Utilized in LEGACY System" flag**
3. Runs data quality checks and shows the results in the notebook (before and after cleanup)
4. Cleans the data (quotes, extra spaces, leading zeros lost by Excel)
5. Applies the spec (keeps the 43 fields used in the NEW system, fixed values, system defaults, derived fields, length limits)
6. Writes `output/CustomerLoad.csv`

## Project structure
```
customer-migration/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── CustomerExtract.csv        input: LEGACY extract
│   └── Spec.xlsx                  input: transformation spec (sheet "CustomerSpec")
├── notebooks/
│   └── CustomerTransformation.ipynb   the transformation (saved with outputs)
└── output/
    └── CustomerLoad.csv           result: flat file for the SAP load
```

## Install and run
Requires Python 3.9 or newer.

```bash
# 1. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # Mac / Linux

# 2. Install the dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook notebooks/CustomerTransformation.ipynb
```
In Jupyter choose **Kernel → Restart & Run All**. The file `output/CustomerLoad.csv` is created (or overwritten).

Run without opening Jupyter:
```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/CustomerTransformation.ipynb
```

The notebook stops with an error if any validation fails (row count, layout, duplicates, leftover quotes, field lengths), so a successful run means the output passed its checks.

## Output file
* 100 rows, 43 columns, in the field order of the spec
* Comma-separated, text only, UTF-8 with BOM (accents display correctly in Excel; change `OUTPUT_ENCODING` in the notebook's setup cell if the loader needs plain UTF-8)
* Values containing a comma are wrapped in quotes. That is standard CSV escaping, not part of the data.

## Key decisions
| Topic | Decision |
|---|---|
| Fields loaded | Only fields flagged used in the NEW system (43). The other 144 extract columns are excluded. |
| Quotes and spaces | Literal `"` removed; repeated, leading and trailing spaces cleaned |
| Accented letters (Ñ, Ü, Ç) | Kept: they are valid and correct |
| `KUNNR`, `PSTLZ`, `REGIO` | Zero-padded to 10, 5 and 2 digits. Excel had dropped the leading zeros; the region matches the first two digits of the postal code in all 100 rows. |
| `BUKRS`, `VKORG`, `VTWEG`, `SPART`, `SPRAS` | Fixed values from the spec: G100, G100, 20, 10, EN |
| `ERDAT`, `ERNAM` | Left empty: the spec says "DEF by System" |
| `SORTL` | Rebuilt as the first 10 characters of the cleaned `NAME1` |

## Open items to confirm with the business
* `LIFNR` (Vendor): spec says pending a meeting; copied unchanged
* `KATR6`, `KDKG1`, `KDKG2`, `AUFSD`: populated although not flagged as used in LEGACY, but flagged for NEW; copied unchanged
* `RIC`, `LEGALNAT`: populated but not in the spec; not loaded
* `LAND1`, `SPRAS`: the extract holds the placeholder `ZZ` (anonymised data)

The full list, with reasoning, is in section 8 of the notebook.
