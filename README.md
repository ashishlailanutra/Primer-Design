# Primer-Design
.pynb code for Primer Design
# primer-design

Design **qPCR** or **PCR** primers for any gene with [Primer3](https://github.com/libnano/primer3-py) and
NCBI RefSeq. Give a gene symbol, a RefSeq accession, or your own sequence, and get ranked primer pairs with
length, Tm, GC%, self-complementarity and product size for the forward and reverse primers.

- Two presets (`qPCR`, `PCR`) with sensible defaults you can override
- qPCR: ranks pairs that have an exon-exon junction inside the amplicon first (helps avoid amplifying genomic DNA)
- Works as a command-line tool, a Python module, or a notebook
- Optional independent Tm / hairpin / dimer check and a rough BLAST specificity check

> **Always confirm final primers in [NCBI Primer-BLAST](https://www.ncbi.nlm.nih.gov/tools/primer-blast/)
> and validate them in the lab.** Everything here is computational.

## Install

```bash
git clone https://github.com/<your-username>/primer-design.git
cd primer-design
pip install -r requirements.txt
```

Requires Python 3.9+. Minimum versions: `primer3-py>=2.0`, `biopython>=1.80`, `pandas>=1.5`.

NCBI asks every user to identify themselves with a real email address. Set it once:

```bash
export NCBI_EMAIL=you@yourlab.org          # Windows PowerShell: $env:NCBI_EMAIL="you@yourlab.org"
```

(or pass `--email`). An optional NCBI API key (`NCBI_API_KEY` or `--api-key`) raises the request limit.

## Usage

```bash
# qPCR primers for a gene symbol (best RefSeq mRNA is chosen automatically)
python primer_design.py --gene BAX --mode qPCR

# a specific transcript, regular PCR with a custom product size
python primer_design.py --accession NM_004324.4 --mode PCR --product 300 800

# your own sequence (no internet needed)
python primer_design.py --fasta my_gene.fasta --mode qPCR
python primer_design.py --sequence ATGGAC... --mode PCR

# restrict primers to a region, override the Tm window, BLAST the best pair
python primer_design.py --gene NFE2L2 --target-region 200 900 --tm 58 60 62 --blast
```

Run `python primer_design.py --help` for all options. Results are printed and the full table is written to
`output/<gene>_<mode>_primers.csv`.

### As a Python module

```python
from primer_design import design

result = design(accession="NM_004324.4", mode="qPCR", email="you@yourlab.org")
result.table          # pandas DataFrame, best pair first
result.best           # best pair
result.warnings       # e.g. relaxed limits, missing exon annotation
```

### Notebook

Open `primer_design.ipynb`, edit the settings cell, and run all cells.

## Presets

| Setting | qPCR | PCR |
|---|---|---|
| Primer length (min / opt / max) | 18 / 20 / 21 | 18 / 22 / 30 |
| Tm, deg C (min / opt / max) | 59 / 60 / 61 | 55 / 60 / 65 |
| GC % | 50-60 | 40-60 |
| Product size (bp) | 70-200 | 300-1000 |
| Max Tm difference F vs R | 1 | 3 |
| Max run of one base | 3 | 4 |
| Max G/C in last 5 bases | 3 | 4 |
| Exon-junction ranking | yes | no |

If no pair meets a preset, the limits are relaxed **once** (and a warning is shown). Use `--no-relax` to disable this.
Override any value with `--size`, `--tm`, `--gc`, `--product`, `--tm-diff` (or `overrides={...}` in Python).

## Output columns

`Fwd/Rev seq`, `len`, `start`, `stop` (1-based transcript positions), `Tm`, `GC%`, self-complementarity and
3' self-complementarity (Primer3 thermodynamic scores, lower is better), `Pair dimer (3')`, `Product (bp)`,
`Penalty` (Primer3 pair penalty, lower is better). In qPCR mode two more columns appear:
`Primer spans junction` and `Exon junction in amplicon`.

Tm is calculated with 50 mM monovalent, 1.5 mM divalent cations, 0.6 mM dNTPs and 250 nM oligo
(change `build_global_args` if your buffer differs).

## Limitations

- Exon-junction ranking needs exon annotation on the GenBank record (present for RefSeq `NM_` records, not for
  pasted sequences). An intron-spanning amplicon *suggests* genomic DNA will not amplify; it does not guarantee it.
- The BLAST option is a rough check against RefSeq RNA and is slow. Use NCBI Primer-BLAST for real specificity checking.
- Primers are designed on one transcript. Check that they suit the isoforms you want to measure (or avoid).
- Presets are common starting points, not universal rules; adjust them for your polymerase, master mix and cycler.

## Tests

```bash
pip install pytest
pytest -q
```

Most tests run offline with a stand-in for Primer3. One test runs real Primer3 on a short pasted sequence and is
skipped if `primer3-py` is not installed. GitHub Actions runs the tests on Python 3.9-3.12 (`.github/workflows/tests.yml`).

## Examples

`examples/` contains the Primer-BLAST result for human GAPDH (NM_002046.7) for comparison, and instructions to
generate this tool's own output for the same transcript.

## Credits and responsible use

Built on [Primer3](https://primer3.org/) (via `primer3-py`), [Biopython](https://biopython.org/) and
[NCBI Entrez](https://www.ncbi.nlm.nih.gov/books/NBK25497/). Please follow NCBI's usage guidelines: provide a real
email and keep to no more than 3 requests per second (10 with an API key).

## License

MIT, see [LICENSE](LICENSE). Replace `YOUR NAME` in the license file with your name or organisation.
