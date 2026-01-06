📊 COVID-19 Metadata Analysis
📌 Overview

This project explores the COVID-19 research metadata dataset (covid19_metadata.csv), focusing on publication trends, journals, and textual analysis of research paper titles.
The dataset is part of the CORD-19 (COVID-19 Open Research Dataset) and contains metadata for thousands of scientific papers related to COVID-19 and related coronaviruses.

The analysis is performed using Python, Pandas, Matplotlib, and Streamlit for interactive visualization.

📁 Dataset

File: covid19_metadata.csv

Key columns used

title – Title of the research paper

journal – Journal or source where the paper was published

publish_time – Publication date

publish_year – Extracted year from publish_time

⚠️ Some rows contain missing or invalid dates, which are handled during data cleaning.

🧹 Data Cleaning Steps

Converted publish_time to datetime format

Handled invalid or missing dates using NaT

Extracted publish_year for time-based analysis

Normalized text (lowercasing, trimming spaces) for journal and title analysis

📈 Analysis Performed

Publications over time (by year)

Top journals publishing COVID-19 research

Word frequency analysis of paper titles

Distribution of papers by source

Interactive filtering using year range selection
