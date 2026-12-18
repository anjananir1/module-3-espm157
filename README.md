# Climate Change Recognition Under the Endangered Species Act

[![Notebook check](https://github.com/anjananir1/module-3-espm157/actions/workflows/main.yml/badge.svg)](https://github.com/anjananir1/module-3-espm157/actions/workflows/main.yml)

### ESPM 157 – Module 3: Text as Data

**Author:** Anjana Niranjanan  
**University:** University of California, Berkeley  
**Semester:** Fall 2026

## Project Overview

This project explores how the recognition of climate change as a threat to species has changed within listing decisions under the Endangered Species Act between 1996 and 2025.

Using documents published by the U.S. Fish and Wildlife Service and retrieved through the Federal Register API, I examine how frequently climate change is mentioned and whether it is explicitly identified as a threat to species being listed as endangered or threatened.

## Research Question

How has the recognition of climate change as a threat to species changed in U.S. Fish and Wildlife Service listing rules between 1996 and 2025?

## Data Sources

- [Federal Register API](https://www.federalregister.gov/developers/documentation/api/v1)
- [U.S. Fish and Wildlife Service](https://www.fws.gov/)
- [Endangered Species Act](https://www.fws.gov/law/endangered-species-act)
- [Delach et al. (2019) Research Data](https://osf.io/download/76ytr/)
- [Delach et al. (2019) Codebook](https://osf.io/download/4bm8u/)

## Methodology

### 1. Data Collection

I retrieved candidate regulatory documents from the Federal Register API published between January 1, 1996, and December 31, 2025.

To improve the completeness of my dataset and avoid duplicate documents, I retrieved documents one year at a time. This resulted in 947 unique candidate documents for further examination.

### 2. Document Filtering

I developed a preliminary classification approach using document titles and abstracts before examining the full text of the documents.

My analysis focuses on rules establishing new endangered or threatened species listings and excludes documents that only address delisting, reclassification, critical habitat designation, or procedural changes.

### 3. Text Classification

I developed regular expressions to identify climate-related terminology, threat-related language, and language indicating uncertainty or the absence of a threat.

Documents are classified into three categories:

- Climate change identified as a threat
- Climate change mentioned but not identified as a threat
- No climate change mentioned

### 4. Validation

The notebook includes a manual validation process that compares automated classifications with interpretations of the original regulatory documents.

Supporting excerpts are preserved to make the classification process more transparent and to identify potential false positives and false negatives.

### 5. Data Analysis and Visualization

The study period is divided into three time periods:

- 1996–2005
- 2006–2015
- 2016–2025

The analysis compares the percentage of listing rules within each climate change classification category across these time periods.

The notebook includes code for a stacked bar chart comparing the three time periods and a line graph examining annual changes in climate change recognition.

## Key Findings

- Retrieving documents one year at a time increased the number of unique candidate documents from 876 to 947.
- Approximately 70.5% of candidate documents were initially classified as uncertain when examining only their titles and abstracts.
- These preliminary findings demonstrated the importance of examining full-text documents rather than relying entirely on document metadata.

Final climate change recognition statistics and trends will be added following completion of document classification and validation.

## Limitations

Regular expressions do not always capture the context in which climate change and threats are discussed. Additionally, terminology associated with climate change may have changed throughout the study period.

This analysis also uses listing rules rather than individual species as its unit of analysis. A single listing rule may address multiple species, which limits direct comparisons with species-level research.

The dataset is limited to rules published by the U.S. Fish and Wildlife Service and therefore does not represent every listing decision under the Endangered Species Act.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Requests
- Regular Expressions
- Federal Register API
- Visual Studio Code
- Kilo Code
- Git and GitHub

## Repository Structure

- `esa.ipynb` — Main research notebook containing the methodology, code, analysis, visualizations, and discussion.
- `README.md` — Project overview, methodology, findings, and documentation.
- `prompts.md` — Documentation of AI prompts and interactions used throughout the development, debugging, and analysis process.
- `federal_register_texts/` — Local cache of retrieved Federal Register regulatory documents.
- `.github/workflows/main.yml` — GitHub Actions notebook validation workflow.
- `.gitignore` — Specifies local files and directories excluded from version control.

## Reproducing the Analysis

Clone the repository:

    git clone https://github.com/anjananir1/module-3-espm157.git

Navigate to the project directory:

    cd module-3-espm157

Install the required Python packages:

    pip install pandas numpy matplotlib requests jupyter

Launch Jupyter Notebook:

    jupyter notebook

Open `esa.ipynb` and execute the cells in order.

The initial full-text download process may take a significant amount of time. Successfully downloaded documents are cached locally to reduce repeated API requests.

Manual validation decisions must also be completed and preserved to reproduce the final analysis.

## Development Process and Reflection

Kilo Code was used to assist with code development, debugging, and notebook formatting. 

One of the biggest challenges throughout this project was retrieving a complete set of documents from the Federal Register API. My initial approach returned duplicate documents, which led me to change my data collection process to retrieve documents one year at a time.

I also encountered issues when downloading the full text because of the format in which the API returned the documents. Addressing these issues helped me better understand the importance of checking my outputs throughout the data collection process rather than immediately moving on to the analysis.

I chose to use regular expressions because I wanted a more transparent and reproducible approach to classifying documents. This allows me to examine the specific terminology and supporting excerpts responsible for each classification and identify areas where my methodology could be improved.

## Prompt Documentation

The `prompts.md` file is intended to document the prompts and interactions used throughout the development of this project, including:

- Research question and methodology development
- Federal Register API data retrieval
- Duplicate document identification and debugging
- Full-text document retrieval
- Regular expression development
- Document classification and validation
- Statistical analysis and visualization
- Debugging and revisions to generated code

This documentation provides additional transparency into the development process and the decisions made throughout the project.

## Acknowledgments

This project was developed independently by me, Anjana Niranjanan, for ESPM 157 at the University of California, Berkeley, using the course-provided Text as Data repository template.

[Original Course Repository](https://github.com/espm-157/text-template)
