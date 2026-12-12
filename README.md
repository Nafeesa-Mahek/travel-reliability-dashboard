# Urban Travel-Time Reliability Dashboard

**Live site:** https://nafeesa-mahek.github.io/travel-reliability-dashboard/

An interactive decision-support dashboard for transport planners, built for the CS3072 Data Science Using Python project *The Hidden Cost of Unreliable Travel* (Effat University, Fall 2026) by Nafeesa Mahek, Najeyah Waseem and Iqra Fatma.

It compares taxi travel-time reliability in **New York City** and **Chicago** (October 2024 – September 2025):

- **Overview:** typical and worst-case trip times, Buffer Index and model accuracy for each city
- **When:** hour × weekday heatmaps of pace, worst-case pace and Buffer Index
- **Where:** maps of the least reliable areas
- **Why:** what drives delay (permutation importance and partial dependence)
- **Policy:** NYC congestion pricing, difference-in-differences against untolled trips and downtown Chicago
- **Compare:** how well a model trained in one city works in the other
- **Planner:** pick an hour, distance, day and weather to see the typical and worst-case time

The analysis, data and full report are in the project repository: https://github.com/Nafeesa-Mahek/CS3072-Data-Science-Project

The site is static HTML, CSS and JavaScript with [Plotly.js](https://plotly.com/javascript/); the files in `data/` are exported by `notebooks/07_dashboard_export.ipynb` in the project repository. To run it locally: `python -m http.server 8000` in this folder, then open http://localhost:8000.

Data: NYC Taxi & Limousine Commission, City of Chicago Data Portal, Open-Meteo (CC BY 4.0), MTA.
