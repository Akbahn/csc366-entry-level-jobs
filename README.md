# What Do Entry-Level Software Jobs Actually Require?

**CSC 366: Principles of Data Science | Group 02**
**Group members:** Hyder Akbar, Faisal Aman, Andrew Chung, Maycol Medina, Damon Vickers


This project looks at real job postings to answer one question for computer science students looking for their first job:

> **What skills, experience, and pay do entry-level software jobs actually require?**

**Sub-questions:**
1. Which technical skills appear most often in entry-level postings?
2. Do "entry-level" postings really ask for 2 or more years of experience?
3. How does salary vary by location and remote status?
4. Are specific skills associated with higher pay?
   
---
## Table of Contents

1. [Data Sources](#data-sources)
2. [Repository Structure](#repository-structure)
3. [Process](#process)
4. [Key Findings](#key-findings)
5. [What This Means](#what-this-means)
6. [Limitations](#limitations)
7. [Problems We Ran Into](#problems-we-ran-into)
8. [How to Run](#how-to-run)
9. [AI Use](#ai-use)

---

## Data Sources

| Source | What it is | How it was collected | Size |
|---|---|---|---|
| **SerpAPI (Google Jobs)** | Job listings from Google Jobs | 8 entry-level job titles across 8 locations (New York, San Francisco, Seattle, Austin, Boston, Chicago, Denver, and Remote), collected on Oct 24, 2026 in 4 batches because of SerpAPI's search limits | 1,811 listings |
| **Hacker News "Who is hiring?"** | Monthly threads where companies (mostly startups) post jobs | 24 monthly threads (Nov 2024 to Oct 2026), collected through the Algolia Hacker News API | 7,627 posts |

SerpAPI is the **main source** for entry-level questions. Hacker News is used as a **comparison group**, since most of its posts come from startups hiring experienced engineers.

### Getting the data

The data files are too large to upload to GitHub through the website, so they are stored in Google Drive:

**[Project data folder (Google Drive)](https://drive.google.com/drive/folders/1HvIqlEDyIEtb_P6CljXlcfVkqqcCvZyX?usp=sharing)**

The Drive folder contains:
- `raw/`: the original JSON files from SerpAPI and Hacker News (never modified)
- `clean/`: `serp_clean.csv` and `hn_clean.csv`
- `final/`: `jobs_combined.csv` and `jobs_features.csv` (the final dataset used for analysis)

---

## Repository Structure

```
├── README.md                          ← you are here
├── notebooks/
│   ├── README.txt                     ← run order for the notebooks
│   ├── SerpAPI_Data_Cleaning.ipynb
│   ├── HN_Data_Cleaning.ipynb
│   ├── Combine_Data.ipynb
│   ├── Feature_Extraction.ipynb
│   └── Data_Visualization.ipynb
```

The data files are stored separately in [Google Drive](https://drive.google.com/drive/folders/1HvIqlEDyIEtb_P6CljXlcfVkqqcCvZyX?usp=sharing) (see **Getting the data** above).

Every notebook is fully annotated: each step has a short explanation of what was done and why, including notes on where AI was used.

---

## Process

### Step 1: Cleaning the SerpAPI data → [`SerpAPI_Data_Cleaning.ipynb`](notebooks/SerpAPI_Data_Cleaning.ipynb)

Google Jobs stores most of its useful information (salary, job type, remote status, posting age) as a list of tags. These tags were split into their own columns. Salary text such as "63.9K–97.8K a year" or "15–18 an hour" was converted into numbers and then into yearly pay. Locations were standardized to state, using each job's own location rather than the city that was searched, since Google returned about 30% of jobs from outside the searched city. Senior titles, duplicate listings, and salary outliers were flagged.

<details>
<summary><b>Show example</b></summary>

**Before:** Google's tags for one job, all in one list

["6 days ago", "105K–120K a year", "Full-time", ...]


**After:** each tag becomes its own column

| days_posted_ago | salary_text | salary_min_yearly | salary_max_yearly | job_type |
|---|---|---|---|---|
| 6 | 105K–120K a year | 105000 | 120000 | Full-time |

Hourly pay was converted to yearly pay (× 2,080 hours), so `"15–18 an hour"` became 31,200 to 37,440 per year.

</details>

### Step 2: Cleaning the Hacker News data → [`HN_Data_Cleaning.ipynb`](notebooks/HN_Data_Cleaning.ipynb)

Each Hacker News post is a single block of HTML text with no structured fields, so it needed more work. HTML was removed, the first line of each post was used to find the company, and keyword searches were used to find job type, remote status, seniority, and whether the job is in the US. Salaries were only taken from dollar ranges, so that funding amounts like "\$20M raised" were not mistaken for pay. Comments that were not job posts and monthly reposts of the same ad were flagged.

<details>
<summary><b>Show example</b></summary>

**Before:** the start of one post, with HTML codes still in the text: Sidekick Labs | Senior SWE, R&D Engineer, ...<p>...

**After:** The header line is split into columns, the HTML is cleaned up, and the post is flagged as senior

| company_name | header | is_senior |
|---|---|---|
| Sidekick Labs | Sidekick Labs \| Senior SWE, R&D Engineer, ... | True |

Comments that were not job posts were also flagged. For example, `"there used to be 800+ posts here :("` was marked `is_job_post = False`.

</details>

### Step 3: Combining the datasets → [`Combine_Data.ipynb`](notebooks/Combine_Data.ipynb)

Both cleaned files were built with the same column names, so they could be stacked into one table of 9,437 rows. A `keep_for_analysis` column marks the 6,866 unique, real job postings used in the analysis.

<details>
<summary><b>Show example</b></summary>

| File | Rows | `source` column | Kept for analysis |
|---|---|---|---|
| `serp_clean.csv` | 1,811 | serpapi | 1,232 |
| `hn_clean.csv` | 7,626 | hackernews | 5,634 |
| **`jobs_combined.csv`** | **9,437** | both | **6,866** |

A row is kept for analysis if it is not a duplicate and is a real job post.

</details>

### Step 4: Extracting skills and requirements → [`Feature_Extraction.ipynb`](notebooks/Feature_Extraction.ipynb)

Each job description was searched for 38 skills (Python, Java, SQL, AWS, and so on), years of experience required, degree requirements (required, preferred, or not mentioned), and seniority (entry, senior, mixed, or unspecified). Additional salaries written in the job descriptions were also found. The final dataset is `jobs_features.csv`.

<details>
<summary><b>Show example</b></summary>

**Before:** a line from a job description

Experience with Python, C/C++, and AWS. Series C startup.


**After:** the skills found, each with its own True/False column

| skills | has_python | has_cpp | has_aws | has_c |
|---|---|---|---|---|
| Python, C++, AWS, C | True | True | True | True |

"C" was only counted when it appeared next to other languages (like "C/C++"), so "Series C" was not counted as the C language.

Years of experience and degree status were found the same way:

| Text in description | New column |
|---|---|
| "3-5 years of professional experience" | `years_required = 3` (the lowest number in the range) |
| "Bachelor's degree required" | `degree_status = Required` |

</details>

### Step 5: Analysis and visualization → [`Data_Visualization.ipynb`](notebooks/Data_Visualization.ipynb)

Summary statistics and charts for each question: the most and least common skills, entry-level vs. startup skills, how skill demand changed over time, years of experience required, degree requirements, salary by location, remote vs. on-site pay, skills and salary, and a comparison of the two data sources.

### Rules followed throughout

- **The raw data was never modified.** Every notebook writes to a new file.
- **Flag, don't delete.** Duplicates, senior roles, outliers, and non-job posts are marked with True/False columns instead of being removed, so every decision can be reversed. The only row removed was one Hacker News post with no text.
- **Missing values were left missing** unless there was real evidence to fill them. Salaries were never filled in with an average.

---

## Key Findings

| | Finding |
|---|---|
| **Skills** | Python (50.5%) and Java (47.9%) were by far the most common skills, each appearing in about half of entry-level postings. |
| **Experience** | Only about 1 in 4 entry-level postings stated a number of years. Of those, **38% asked for 2+ years** and 18% asked for 3+. |
| **Degrees** | About two-thirds of entry-level postings mentioned a degree, but only about **one-third clearly required one**. 14% accepted equivalent experience. |
| **Pay** | The median entry-level salary was **\$90,000**, ranging from \$70,000 in Illinois to \$100,000 in California. Remote jobs had a higher median than on-site jobs (\$95,000 vs. \$87,200), but only 59 remote postings listed a salary. |
| **Skills and pay** | Postings mentioning Python, machine learning, or Java had higher median salaries. SQL was the only skill linked to lower pay. |
| **Startups** | On Hacker News, AI agent tools grew the fastest over two years, while React, machine learning, and AWS made up a smaller share of skills mentioned. |

## What This Means

For CS students looking for their first job, our findings suggest that having strong programming skills is important, especially in **Python and Java**, since these were the two most common languages in entry-level job postings. Jobs that mentioned Python also had a higher median salary ($95,000 compared to $80,000 for jobs that didn't mention it). Students should also learn tools like **Git and APIs**, since employers often look for more than just one programming language. In fact, entry-level postings mentioned a median of 5 skills per job.

![Top 15 skills in entry-level postings](images/top-skills.png)


Another thing we found is that **entry-level doesn't always mean no experience**. Some jobs still ask for one or two years of experience, which is why internships and personal projects can be helpful. We even found a few entry-level postings asking for 8 to 10 years of experience. This shows that students should read the actual job description instead of assuming a job requires no experience just because it's labeled entry-level.

![Years of experience asked for in entry-level postings](images/years-of-experience.png)


We also found that **not every job requires a college degree**. About two-thirds of entry-level postings (66.2%) referred to a degree in some way, but only about one-third (34.9%) clearly required one. Some employers (14.2%) also accepted equivalent work experience instead of a degree. Startups were even less focused on degrees: only 2.2% of Hacker News posts referred to a degree at all.

| Degree status | Postings | Percent |
|---|---|---|
| Required | 303 | 34.9% |
| Preferred | 98 | 11.3% |
| Pursuing (for students) | 35 | 4.0% |
| Mentioned (unclear if required) | 138 | 15.9% |
| Not mentioned | 293 | 33.8% |


**Location made a big difference in salary**, with some areas paying tens of thousands of dollars more than others. However, remote and on-site jobs had similar salaries, so we didn't find much of a pay difference between the two.

![Remote vs. on-site median salary](images/remote-vs-onsite.png)


We also noticed that some skills were rarely mentioned in entry-level postings. Among the 38 skills we tracked, Ruby (2.3%), Terraform (2.1%), and MCP (1.3%) were the least common. Some languages were so rare that they fell below our 5% cutoff for tracking, such as PHP (1.8%), Kotlin (1.7%), and MATLAB (0.6%), even though they are used or taught elsewhere. Kotlin's low number is partly because our searches used general software titles, which missed most mobile jobs.


![10 least common tracked skills](images/least-common-skills.png)


Lastly, **AI tools are becoming more common**, especially in startup postings. Over the two years we studied, AI agent tools more than doubled their share of skill mentions on Hacker News. While these tools are still not common requirements for entry-level jobs, they could become more important in the future. For now, students should focus on building strong programming skills while also keeping up with newer technologies like AI.

![Rising and falling skills in Hacker News posts by quarter](images/skills-over-time.png)

---

## Limitations


- Only about half of the entry-level job postings included salary information, so our salary analysis is based on a smaller number of jobs. Some states also had very few postings, which could affect how accurate the comparisons are.
- We used keyword searches to identify skills, job requirements, and experience levels. Because of this, we may have missed some information or incorrectly categorized certain jobs.
- Our SerpAPI data was collected in October 2026, so it only shows what the job market looked like at that time. We also didn't specifically search for mobile development jobs, so those roles may be underrepresented.
- Hacker News is mostly used by startups and tends to have more senior-level job postings. Because of this, its results may not reflect the overall job market.
- While we found that certain skills were linked to higher salaries, this doesn't necessarily mean those skills are the reason for the higher pay. Other factors, such as location, experience, or company type, could also play a role.

---

## Problems We Ran Into

- **A salary of \$243.8 million.** One Hacker News post listed a salary as "\$178.5k - \$243,800". Our code mistakenly applied the "k" to both numbers, turning \$243,800 into \$243.8 million. We fixed this by only applying "k" to numbers under 1,000. We also added a check that marks any salary over \$1 million as unclear.
- **The same jobs being posted multiple times.** Some companies posted the same jobs in different monthly Hacker News threads. We found 1,923 duplicate posts. Instead of deleting them, we added an `is_duplicate` column to identify them and excluded them from our analysis.
* **How we defined entry-level jobs.** At first, we planned to use our `is_entry_level` column, but that column labels a job as entry-level if it asks for 2 years of experience or less. That would have been a problem, since one of our questions was how much experience entry-level jobs ask for. Using this column would have partly decided the answer before we looked at the data. To avoid this, we used the job title instead (`seniority == "Entry"`), so a job counted as entry-level only if its title said so, like "Junior Developer" or "Software Engineer I." With this definition, 38% of the entry-level jobs that stated years of experience asked for at least 2.
- **Job postings getting longer over time.** We noticed that Hacker News posts mentioned more skills over time, increasing from an average of 2.35 skills per post to 3.03. This made it seem like almost every skill was becoming more popular. To get a better comparison, we looked at each skill's percentage of all skill mentions instead. This showed that some skills, like React, machine learning, and AWS, were actually becoming less common relative to other skills.
- **Two columns giving different results for degrees.** We originally had two columns, `needs_degree` and `degree_status`, that used different rules to identify degree requirements. Because of this, they sometimes gave different results for the same job. We fixed this by making `needs_degree` only identify jobs that clearly required a degree and adding `mentions_degree` to track any mention of a degree.
---

## How to Run

The notebooks were written for **Google Colab**. First, download the data from the [Google Drive folder](https://drive.google.com/drive/folders/1HvIqlEDyIEtb_P6CljXlcfVkqqcCvZyX?usp=sharing). Then run the notebooks in order (see [`notebooks/README.txt`](notebooks/README.txt)), uploading the files listed below to Colab:

| Notebook | Upload to Colab | Output |
|---|---|---|
| 1. SerpAPI Data Cleaning | `raw/SerpAPI raw data/raw_serpapi_batch1.json` to `raw_serpapi_batch4.json` | `serp_clean.csv` |
| 2. HN Data Cleaning | `raw/raw_hn_24m.json` | `hn_clean.csv` |
| 3. Combine Data | `serp_clean.csv`, `hn_clean.csv` | `jobs_combined.csv` |
| 4. Feature Extraction | `jobs_combined.csv` | `jobs_features.csv` |
| 5. Data Visualization | `jobs_features.csv` | charts and summary statistics |

Notebooks 1 and 2 can be run in either order. Every output file is also included in the Google Drive folder, so any notebook can be run on its own.

---


## AI Use

AI (Claude, by Anthropic) was used throughout this project: to plan the data collection within SerpAPI's search limits, explain pandas and regex concepts,debug code, write the regex patterns used for extraction, check output files for errors, and help format the charts. All cleaning and analysis decisions were made and approved by the group.

For full transparency, a detailed AI disclosure is also included in each notebook. Every step where AI was used is marked with an **"AI assistance"** note explaining exactly what AI did in that step.
