# ExomeQC
Generate comprehensive HTML quality control (QC) reports for whole-exome (WES) sequencing data.

ExomeQC parses standard bioinformatics outputs (Picard CollectHsMetrics, mosdepth, haplocheck, verifyBAMID, FastQC) and produces a single, easy-to-read HTML report with:

- **QC metrics overview**: mean/median coverage, % bases ≥ 20×, fold enrichment, off‑target rate, dropout in AT/GC‑rich regions, duplicate rate, mapping rate, and more.
- **Per‑chromosome coverage distribution** via mosdepth data.
- **Contamination estimates** from haplocheck and verifyBAMID.
- **FastQC integration** for per‑sample sequence quality.
- **Automated pass/borderline/fail classification** based on clinically relevant thresholds.

## Typical Workflow

1. Run standard QC tools on your BAM files:
   - `picard CollectHsMetrics` → for coverage and enrichment stats.
   - `mosdepth` → for per-chromosome coverage distribution.
   - `FastQC` → for raw sequence quality.
   - Contamination estimators (optional) → for sample purity checks.
2. Run `exomeqc` to generate the final report.
3. Review the HTML report to decide whether to proceed with downstream analysis.

## Installation

### Option 1: Install via pip (from local directory)

From the root of the repository:

```bash
pip install .
```

**Note**: Ensure you have Python ≥ 3.9 installed.
This registers the exomeqc CLI command in your current Python environment.

### Option 2: Run directly from the repository (no installation required)
If you prefer not to install the package, you can run the CLI module directly. This works as long as you’re in the repository root and the exomeqc/ package folder is on PYTHONPATH (which is true when running from the project directory):

```bash
python -m exomeqc \
  --picard sample.hs_metrics.txt \
  --mosdepth sample.mosdepth.regions.dist.txt \
  --fastqc-images ./fastqc_images \
  --output report.html
```

This approach is useful for quick testing, CI jobs, or when you don’t have permission to install packages in the environment.

## Usage
Basic usage to generate a report:

```bash
exomeqc \
  --picard sample.hs_metrics.txt \
  --mosdepth sample.mosdepth.regions.dist.txt \
  --fastqc-images ./fastqc_images \
  --output report.html
```

### Required Arguments
`--picard`: Path to the Picard CollectHsMetrics output (two-column TSV: `METRIC\tVALUE`).
`--mosdepth`: Path to the mosdepth regions.dist.txt file.
`--output`: Path for the generated HTML report.

### Optional Arguments
`--fastqc-images`: Directory containing FastQC images to embed in the report.
`--contamination`: Path to a contamination report (if available).
`--thresholds`: Custom JSON file with threshold values (overrides defaults).

### Input File Formats
To avoid errors, ensure your input files match these formats:

- **Picard**: Two-column TSV (METRIC tab VALUE). Only lines with recognized metrics are parsed.
- **mosdepth**: Standard regions.dist.txt output from mosdepth.
- **FastQC Images**: PNG files placed in a directory; filenames should correspond to sample IDs.

### Output Report
The generated `report.html` includes:

- **Summary Dashboard**: Quick view of PASS/BORDERLINE/FAIL status.
- **Coverage Metrics**: Mean/median coverage, % bases ≥ 20×, fold enrichment, off-target rate.
- **Chromosome Distribution**: Coverage depth per chromosome.
- **Contamination Check**: Estimated contamination levels (if provided).
- **FastQC Integration**: Embedded sequence quality plots.
- **Metric Explanations**: Tooltips and notes explaining each metric's significance.

### Custom Thresholds
You can override default thresholds by providing a JSON file:

```json
{
  "min_mean_coverage": 30,
  "min_pct_target_bases_20x": 90,
  "max_off_target_rate": 0.2,
  "max_duplicate_rate": 0.3
}
```
Usage:

```bash
exomeqc --picard ... --mosdepth ... --output report.html --thresholds custom_thresholds.json
```

## Contributing
Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

## License
This project is licensed under the MIT License — see the `LICENSE`  file for details.

## Acknowledgments
This tool builds upon widely used open-source bioinformatics utilities:

- Picard (Broad Institute)
- mosdepth (Benedict Paten Lab)
- FastQC (Andrew Martin, Babraham Bioinformatics)

*ExomeQC is intended for research use only and not for clinical diagnosis.*

## Contact
For questions or comments, please contact stacy.petukhova@gmail.com.
