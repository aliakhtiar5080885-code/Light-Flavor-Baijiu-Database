# Light-Flavor Baijiu Compound Database (LFBC-DB)

Data and figures for the manuscript:
*"Construction of a literature-mined compound database for light-flavor baijiu and its application in re-annotating public LC-MS/MS data."*

## Contents

| File | Description |
|---|---|
| `Master_Baijiu_Database.xlsx` | Compiled database of light-flavor baijiu compounds with exact masses, molecular formulas, and SMILES |
| `LightFlavor_Baijiu_DB.csv` | The same database in CSV format |
| `Figure_1_Database_Composition.png` | Composition of the database |
| `Figure_2_Validation_Results.png` | Results of the mass-matching validation against public LC-MS/MS data |

## Data provenance

No new wet-lab experiments were performed. The database was built from open-access literature, and compound data (exact masses, formulas, SMILES) were retrieved from the PubChem PUG REST API. The public LC-MS/MS datasets used for validation are cited in the manuscript.

## Software

Python 3.10 with `pandas` and `pubchempy`.

## Citation

If you use this resource, please cite the manuscript (DOI to be added after publication).

## License

Data and figures: CC BY 4.0.

## Contact

Ali Akhtiar, aliakhtiar5080885@gmail.com
