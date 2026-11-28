Name: Jonathan Vega
Project title: What Affects MPG? (Cars93 analysis of weight, engine size, and city MPG)

Folders
- Data/          The Cars93 data file (Cars93.csv) and a ReadMe describing it.
- Proposal/      My project proposal (Deliverable 2), Proposal_Vega.
- Project/       The final report: Report_Vega.Rmd and the knitted Report_Vega.html.
- Presentation/  My final presentation slides (Deliverable 6), Presentation_Vega.

To run the report
1. Open Project/Report_Vega.Rmd in RStudio and knit it with the Project folder as the working directory (Knit does this automatically). The report reads the data with the relative path ../Data/Cars93.csv, so keep the folder structure as is.
2. Packages needed (install once if missing):
   install.packages(c("dplyr", "ggplot2", "knitr", "rmarkdown"))
