# Capturing human expertise for AI-assisted molecular structure annotation

Scripts and input tables for the figures of the manuscript **"Capturing human expertise for AI-assisted molecular structure annotation"**.

The code of the tools themselves is in separate repositories:

- Bile acid MS/MS annotation skill: https://github.com/wilhan-nunes/bile-acid-msms-annotation
- Handwritten notebook transcription skill: https://github.com/janting21/bile-acid-notebook-decoder

---

## Repository contents

Each folder in `Figures` holds the figure as it appears in the manuscript, the Jupyter notebooks (`Code`), the input tables (`Source_data`) and the plots (`Panels`). Plots were assembled and cosmetically edited (fonts, sizes, colors, labels) in Adobe Illustrator.

| Manuscript item | Notebook | Input |
|---|---|---|
| Fig. 1a, 1b | no code (illustration and notebook pages) | |
| Fig. 1c, transcription error | `Figures/Figure_1/Code/Figure_1c.ipynb` | `Figure1c_source_data.tsv` |
| Fig. 1d, confusion matrix | `Figures/Figure_1/Code/Figure_1d.ipynb` | `Figure1d_e_source_data.tsv` |
| Fig. 1e, initial test by ion form | `Figures/Figure_1/Code/Figure_1e.ipynb` | `Figure1d_e_source_data.tsv` |
| Fig. 1f, BILELIB19 by ion form | `Figures/Figure_1/Code/Figure_1f.ipynb` | `Figure1f_g_SuppFigure2_source_data.tsv` |
| Fig. 1g, consistency between replicates | `Figures/Figure_1/Code/Figure_1g.ipynb` | `Figure1f_g_SuppFigure2_source_data.tsv` |
| Fig. 2, deoxycholic acid–gabapentin | `Figures/Figure_2/Code/Figure_2_DCA_gabapentin.ipynb` | MassIVE MSV000103990 |
| Fig. 2, 12-keto lithocholic acid–oleic acid | `Figures/Figure_2/Code/Figure_2_12ketoLCA_oleic_acid.ipynb` | MassIVE MSV000103990 |
| Fig. 2, deoxycholic acid–lamivudine | `Figures/Figure_2/Code/Figure_2_DCA_lamivudine.ipynb` | MassIVE MSV000103990 |
| Fig. 2, deoxycholic acid–emtricitabine | `Figures/Figure_2/Code/Figure_2_DCA_emtricitabine.ipynb` | MassIVE MSV000103990 |
| Supplementary Fig. 1 | no code (workflow scheme) | |
| Supplementary Fig. 2, calls per spectrum | `Figures/Supplementary_Figure_2/Code/Supplementary_Figure_2.ipynb` | `Figures/Figure_1/Source_data/Figure1f_g_SuppFigure2_source_data.tsv` |

---

## Running the notebooks

Install the packages in `requirements.txt` (Python 3.10) and run each notebook from its own `Code` folder.

For Figure 2, download the mzML files listed at the top of each notebook from MassIVE and place them in `Figures/Figure_2/Raw_data/`.

---

## Data availability

- HNRC fecal metabolomics data: MassIVE MSV000092833
- Retention time and MS/MS matching data: MassIVE MSV000103990
- Annotation reports (BILELIB19 benchmark and use cases): Zenodo, https://doi.org/10.5281/zenodo.23934605
- HNRC Everything Bagel analysis: https://gnps2.org/status?task=78d08e8bc3fe463a950c3976402acb4b
- HNRC search against MassQL bile acid libraries: https://gnps2.org/status?task=23f842011b3d4a62b9b6251a1b7c98bb
- AWI-Gen 2 Everything Bagel analysis: https://gnps2.org/status?task=9b80f45bebfc466a8ff172404300b51d
- MS/MS spectra of the synthetic standards (GNPS2 library): `GNPS2LIB0000000EXFV` (lamivudine), `GNPS2LIB0000000EXFW` (gabapentin), `GNPS2LIB0000000EXFX` (oleic acid), `GNPS2LIB0000000EXFY` (emtricitabine)

---

## Citation

Gonçalves Nunes WD\*, Ting J\*, Patan A, Agongo J, Wang CX, Gouda H, Deleray V, Arman MS, Baijnath S, Mohanty I, Barnes S, Hagey LR, Wang M, Mannochio-Russo H, Dorrestein PC. Capturing human expertise for AI-assisted molecular structure annotation. DOI: to be added.

---

## Contact

For questions about these scripts, please contact hmannochiorusso@health.ucsd.edu or Wilhan (wdnunes@health.ucsd.edu)
