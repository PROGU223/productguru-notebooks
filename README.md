# ProductGuru notebooks

Free, runnable Google Colab notebooks built on open product-safety data. No API key and no setup: open one in Colab and press *Runtime → Run all*.

| Notebook | What it does | Open |
|---|---|---|
| **Is my product recalled? Check by barcode** | Type an EAN/UPC barcode, or paste a list, and see any government recall notice that names it, with the issuing agency and a link to the official notice. Exports a CSV. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PROGU223/productguru-notebooks/blob/main/recall_check_by_barcode.ipynb) |
| **Product recalls by barcode: who, where, when** | Explores the open recalls-by-barcode dataset (44,000+ notices) by agency, year, category, country and risk level, with brand and barcode look-ups. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PROGU223/productguru-notebooks/blob/main/recall_trends_by_barcode.ipynb) |
| **Códigos OBD del carro (español)** | Explica carácter por carácter un código de diagnóstico OBD-II (P, B, C, U) y enlaza a explicaciones en [productoguru.com](https://productoguru.com/obd/). Fuentes: [obd_codigos_es_SOURCES.md](obd_codigos_es_SOURCES.md). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PROGU223/productguru-notebooks/blob/main/obd_codigos_es.ipynb) |

## Data
- Recall notices come from public government registers (EU Safety Gate, U.S. FDA and CPSC, Health Canada and the Government of Canada recall portal, RappelConso, UK OPSS and others). Every record names its agency and links the official notice, which is the authoritative source.
- Dataset and documentation: https://myproduct.guru/datasets/ (CC BY 4.0). Product API: https://myproduct.guru/developers
- Browse recalls: https://myproduct.guru/recalls/

## Notes
- Informational only. Not medical, legal, safety or repair advice. Follow the official notice, and for a car code consult a qualified mechanic.
- Please keep requests to the live API modest; the notebooks pause between calls.

## Licence
Notebook text and code: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "ProductGuru (myproduct.guru)". Data keeps the licence stated in each response or dataset.
