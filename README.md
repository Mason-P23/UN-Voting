# How Often Does Mexico Vote with the U.S. at the UN?
This project measures how often Mexico and the United States cast the same vote in the UN General Assembly each year from 1990-2022, and how that agreement has changed over time.

## Data
Source: 
Fjelstul, Joshua, Simon Hug & Christopher Kilby (2026). "Decision-Making in the United Nations General Assembly: A Comprehensive Database of Resolutions-related Decisions." The Review of International Organizations 21(2):447-464.

Fjelstul, Joshua, Simon Hug & Christopher Kilby (2023). "UNGA-DM Codebook, v 2023.2." https://unvotes.unige.ch/download_file/1/1.

This project uses the UNGA-DM Database V3.0 (regular sessions 1-78), downloaded from https://unvotes.unige.ch/. This covers 7,509 recorded decisions from 1946 to 2023. The data file (votes_extr.csv) is not included here because it is too large for GitHub. 

Size: 1,205,730 rows by 20 columns. Each row is one country's vote on one General Assembly decision. 

## Method
All recorded votes are included because every recorded vote signals a country's position. This project only uses each country's original recorded vote, the official position on the day of the vote. Later amendments affect under 0.5% of rows. In addition, this project only compared  decisions where both countries cast a vote. 

Decisions where either country was absent or not voting were not counted, because an absence is not a position. This removed 104 of 7,509 decisions. A match means both countries cast the same vote. Any other combination is a mismatch, including one country abstaining while the other votes for or against. 

The agreement rate is calculated by matches/decisions for the same year. 2023 is left out of the results because the data contains only 26 decisions for that year, compared with 75 or more in 1990 to 2022, so that rate is not trustworthy. 


## Results

![U.S. Mexico agreement, 1990-2022](same_votes_Mex_USA.png)

The median agreement percentage of yearly agreement rates is 23.7% with a mean of 26.0%; this suggests a slight right skew. The IQR is 19.2-31.6% with a minimum of 12.4% in 1990 and a maximum of 45.5% in 2016. Agreement rose in the early to mid 1990s, stayed mostly below 23% from 2001 to 2008, after 2008 climbed to a high in 2016, fell rapidly from 2017 to 2020, and then rebounded in 2021 to 2022. 

## How to run
1. Download "all recorded votes by member states (csv)" from https://unvotes.unige.ch//.
2. Save it as data/votes_extr.csv.
3. Run UN_Voting.ipynb.

## Status
In progress: robustness check, Israel comparison, historical analysis. 
