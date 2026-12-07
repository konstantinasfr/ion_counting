# ion_counting

K+ permeation counting, gate distances and cavity / SF occupancy for GIRK channels,
taken from GirkAnalyzer: `analysis/` holds the original modules unchanged, `main.py`
is GirkAnalyzer's `main.py` cut down to these analyses.

    python3 main.py --case noCLRnoWAT --run_number 1

`--case`: noCLRnoWAT, noCLRyesWAT, yesCLRnoWAT or yesCLRyesWAT (default noCLRnoWAT).

Reads `<output>/RUN<n>/com_4fs.prmtop` and `<output>/RUN<n>/protein.nc`
(`<output>` = `/home/exx/Solomon/GIRK2_Wat/cluster_submissions/4fs_<case>/output`) and writes
the results to `<output>/girk_analyser_results/RUN<n>/`.

Options: `--force_pkl_generation` (redo the trajectory pass instead of loading
`analyzer_state.pkl`), `--subunit_check_only`, `--skip_subunit_check`.

Needs: MDAnalysis, numpy, pandas, matplotlib, tqdm.
