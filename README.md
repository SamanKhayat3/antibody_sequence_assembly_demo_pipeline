# Antibody Sequence Assembly Demo Pipeline

## Overview

This project is a **Python-based demo pipeline** inspired by proteomics and antibody discovery workflows.

It simulates how short peptide fragments (e.g. from LC-MS experiments) can be:

* validated
* filtered
* assembled into longer sequences
* scored and ranked

⚠️ Note: This is **not a production-grade antibody discovery tool**, but a simplified demonstration of **pipeline design, data handling, and sequence assembly logic**.

---

## Key Features

* Clean, modular pipeline architecture
* Input validation for biological sequences
* Overlap-based fragment assembly
* Candidate scoring and ranking
* JSON output for downstream use
* Designed to run in a **Jupyter Notebook environment**

---

## Project Structure

```
antibody_pipeline.py      # Main pipeline script
example_peptides.csv      # Example input dataset
candidate_sequences.json  # Output (generated after running)
```

---

## Requirements

* Python 3.8+
* Jupyter Notebook (Anaconda recommended)
* No external dependencies (standard library only)

---

## Input Format

The pipeline expects a CSV file with the following columns:

| column     | description                            |
| ---------- | -------------------------------------- |
| sequence   | peptide fragment (amino acid sequence) |
| confidence | confidence score (0.0 - 1.0)           |
| abundance  | relative abundance / intensity         |
| sample_id  | identifier of sample                   |

Example:

```
sequence,confidence,abundance,sample_id
QVQLVESGGGLVQPGGSLR,0.98,520000,sample_A
GGGLVQPGGSLRLSCAASG,0.95,430000,sample_A
```

---

## How It Works

### 1. Data Ingestion

* Reads peptide fragments from CSV
* Converts each row into a structured object

### 2. Validation

* Ensures valid amino acid sequences
* Checks confidence and abundance ranges

### 3. Filtering

* Removes low-confidence / low-quality fragments

### 4. Assembly

* Identifies overlapping fragments
* Merges them into longer sequences

### 5. Scoring

Each candidate sequence is scored based on:

* average confidence
* total abundance
* number of supporting fragments
* sequence length

### 6. Output

* Ranked candidate sequences
* JSON output with detailed metadata

---

## Running the Pipeline (Jupyter Notebook Only)

This version of the project is configured to run directly inside a **Jupyter Notebook environment** (e.g. Anaconda).

### Step 1: Place files

Make sure both files are in the same directory:

* `antibody_pipeline.py`
* `example_peptides.csv`

### Step 2: Run the script

Simply run the script in a notebook cell:

```python
%run antibody_pipeline.py
```

or execute the file contents directly in a cell.

The pipeline is already configured to run with:

```python
candidates = run_pipeline(
    input_csv=Path("example_peptides.csv"),
    output_json=Path("candidate_sequences.json"),
    min_confidence=0.8,
    min_abundance=0.0,
    min_overlap=5,
    max_candidates=10,
)

ResultWriter.print_summary(candidates)
```

No command-line arguments are required.

---

## Example Output

Console output:

```
Top candidate antibody-like assemblies
------------------------------------------------------------------------
[1] Score: 1.2345
    Length: 120 aa
    Support fragments: 6
    Sequence: QVQLVESGGGLVQPGGSLR...
```

JSON output:

```
{
  "n_candidates": 3,
  "candidates": [
    {
      "sequence": "...",
      "score": 1.23,
      "support_count": 5
    }
  ]
}
```

---

## Design Philosophy

This project focuses on:

* **Separation of concerns** (I/O, processing, scoring)
* **Readable and maintainable code**
* **Pipeline-oriented thinking**
* **Extensibility** for future improvements

---

## Possible Extensions

* Parallel processing / performance optimization
* Integration with real proteomics tools
* More advanced scoring models
* Visualization of sequence overlaps
* Cloud deployment (e.g. batch processing)

---

## Author Note

This project was developed as a **demonstration of scientific software engineering skills** in the context of bioinformatics and proteomics-inspired workflows.

It highlights:

* structured data pipelines
* algorithmic thinking
* clean Python implementation

---

## License

Free to use for demonstration and educational purposes.
