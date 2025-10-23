# Daikibo Telemetry Dashboard (Power BI)

### 🎯 Objective
Analyze machine downtime across Daikibo’s four factories to determine:
1. Which factory experienced the most downtime
2. Which machine types were most frequently unhealthy in that location

---

### 🧩 Data
Telemetry data (1 month - May 2021) from 4 factories:
- Tokyo (Meiyo)
- Osaka (Seiko)
- Berlin
- Shenzhen

Each factory has 9 types of machines sending data every 10 minutes.

---

### ⚙️ Steps in Power BI
1. Imported JSON data (converted to Excel)
2. Created measure:  
   `Unhealthy = COUNTROWS(FILTER('Telemetry', 'Telemetry'[Status] = "Unhealthy")) * 10

3. Built visuals:
   - Bar chart: **Down Time per Factory**
   - Bar chart: **Down Time per Device Type**
4. Created an interactive dashboard (factory filter → machine breakdown)

---

### 📈 Insights
- **Top Factory with Downtime:** (Example: Daikibo Berlin)
- **Most Frequent Unhealthy Machines:** (Example: Machine Type 3, Machine Type 7)

---
