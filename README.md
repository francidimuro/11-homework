# 11-homework
Analyzing PDFs.


## 01 – Eagan Police Incident Report

Extracting structured data from an 8-page, partly redacted police incident report


**What I did**
- Pulled single fields (time, latitude, longitude) by finding a label and reading to its `.right()`
- Viewed and worked across every page at once with `pdf.pages`
- Found redaction boxes (`rect[fill~=black]`) and identified which fields were redacted
  (DOB, address, city, state, etc.) by checking text to their `.left()`
- Isolated the Property section with `.below(until=..., include_endpoint=False)`
- Used `.inspect()` and `.show()` to find the horizontal lines marking the header and footer
- Removed the header and footer on every page with `pdf.add_exclusion()` to get the full narrative of the incident
- Wrote a one-sentence summary of the incident