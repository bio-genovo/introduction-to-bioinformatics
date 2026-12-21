# Introduction to Bioinformatics for Beginners

> A free, self-paced 8-hour course for absolute beginners—from FASTA files and BLAST searches to 3D protein structures and a capstone workflow.

| Detail | Summary |
| :--- | :--- |
| **Level** | Absolute Beginner |
| **Duration** | 8 Hours (4 Modules, 2 Hours Each) |
| **Format** | Free / Self-Paced |
| **Prerequisites** | None (basic web browser skills) |

## What You Will Build & Learn

- Read and download biological sequence and structure files (`FASTA`, `PDB`).
- Navigate public databases ([NCBI](https://www.ncbi.nlm.nih.gov/) and [UniProt](https://www.uniprot.org/)).
- Interpret sequence alignments and [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/) outputs (E-value, percent identity, query coverage).
- Explore genes visually in the [UCSC Genome Browser](https://genome.ucsc.edu/) and inspect 3D proteins in [RCSB PDB](https://www.rcsb.org/).
- Complete an end-to-end mini-project connecting a disease gene, orthologs, and a 3D structure.

## Course Syllabus

### Module 1: What is Bioinformatics & Biological Data? (2 Hours)

- **Part 1: The Core Idea (1 Hr)**
  - What is bioinformatics and how computing solves biological problems.
  - Central Dogma in digital form: DNA, RNA, and protein representations in text files.
  - Common file formats: reading FASTA (sequences) and PDB (3D structures) files.
- **Part 2: Navigating Public Databases (1 Hr)**
  - NCBI overview: finding genes, accession numbers, and reference genomes.
  - UniProt: searching for protein sequences and functions.
  - **Hands-on Task:** Search and download your first gene sequence (e.g., Human Insulin) in FASTA format.

### Module 2: Comparing Biological Sequences (2 Hours)

- **Part 1: Understanding Sequence Alignment (1 Hr)**
  - Why align sequences: mutations, evolutionary relationships, and conserved regions.
  - Pairwise alignment concepts: matches, mismatches, and gaps explained intuitively.
- **Part 2: Using BLAST for Sequence Searching (1 Hr)**
  - Intro to NCBI BLAST: searching an unknown sequence against global databases.
  - Understanding BLAST outputs: E-values, identity percentages, and query coverage.
  - **Hands-on Task:** Run a `blastn` search to identify an "unknown" bacterial DNA sample.

### Module 3: Exploring Genomes & Protein Structures (2 Hours)

- **Part 1: Genome Browsers Made Easy (1 Hr)**
  - Visualizing genomes: intro to the UCSC Genome Browser.
  - Navigating tracks: locating exons, introns, and promoter regions visually.
- **Part 2: 3D Protein Structure Exploration (1 Hr)**
  - From sequence to 3D shape: why protein shape determines biological function.
  - Using RCSB PDB and browser molecular viewers to rotate 3D models.
  - **Hands-on Task:** Load a target protein in a web viewer and highlight active sites.

### Module 4: Integrated Mini-Project & Next Steps (2 Hours)

- **Part 1: End-to-End Guided Workflow (1.5 Hrs)**
  - Step 1: Retrieve a disease-related gene sequence from NCBI.
  - Step 2: Run a BLAST search to find orthologs in related species.
  - Step 3: View the corresponding protein structure in RCSB PDB.
  - Step 4: Summarize findings in a short digital report.
- **Part 2: Where to Go Next? (30 Mins)**
  - Roadmap for Python, the Linux CLI, and R for data science.

## Suggested Repository Layout

```text
bioinformatics-for-beginners/
├── README.md
├── modules/
│   ├── module-01-databases/
│   ├── module-02-sequence-alignment-blast/
│   ├── module-03-genomes-and-structures/
│   └── module-04-capstone-project/
└── templates/
    └── mini-project-report-template.md
