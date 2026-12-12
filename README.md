# 🏥 Hospital Analysis Dashboard (Power BI)

> An interactive, six-page Power BI report that tracks patients, doctors, hospital capacity, pharmacy stock and finances in one place, so hospital managers can see what is happening and where to act.

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-blue)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

<p align="center">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/Hospital_Overview.png" width="45%" alt="Overview">
  &nbsp;&nbsp;
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/Hospital_Patients.png" width="45%" alt="Patient">
</p>

<p align="center">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/Hospital_doctor.png" width="45%" alt="Doctor">
  &nbsp;&nbsp;
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/hospital_hos.png" width="45%" alt="Hospital">
</p>

<p align="center">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/hospital_finance.png" width="45%" alt="Finance">
</p>

---

## 📌 Introduction

Hospitals generate data in many separate places: admissions, appointments, billing, pharmacy, beds and staff. When that data lives in separate spreadsheets, it is hard to answer simple questions such as *"How many patients are still admitted?"*, *"Where does our revenue come from?"* or *"Which medicines are running low?"*

This project brings those sources together into one **Power BI data model** and presents them in a clean, click-through dashboard. It has a **Home** navigation page and five analysis pages: **Overview, Patient, Doctor, Hospital and Finance**.

**Why it matters:** a manager can move from a high-level summary to a single patient's profile in a few clicks, and can spot capacity, revenue and stock problems early.

---

## 📂 Dataset File

| Item | Location |
|---|---|
| Power BI report | `Hospital_Analysis_Dashboard.pbix` (Available In repository) |
| Raw data (Excel) | `/Raw_data` folder (see list below) |

The report loads **8 Excel workbooks** through Power Query:

`patient_info.xlsx` · `appointments.xlsx` · `bills.xlsx` · `medical_stock_info.xlsx` · `medicine_patient.xlsx` · `patient_tests.xlsx` · `Beds_Info.xlsx` · `Staff.xlsx`

> **Note:** the data is a sample/synthetic hospital dataset (admissions from **May 2023 to October 2023**), used for learning and portfolio purposes. It contains no real patient information.

---

## ❓ Question To Solve

> **How can a hospital monitor patient flow, doctor performance, bed capacity, pharmacy stock and revenue in one dashboard, and what actions should management take based on the numbers?**

Sub-questions answered by the dashboard:

- How many patients are admitted vs. discharged, and how satisfied are they?
- Which charge types and payment methods generate the most revenue?
- How are beds used across General, Private and ICU rooms?
- Which medicines are selling faster than stock can cover?
- How much commission does a doctor earn at different bill values and rates?

---

## 🛠️ Skills Used / Tools Used

| Category | Details |
|---|---|
| **BI Tool** | Microsoft Power BI Desktop |
| **ETL** | Power Query (Excel connectors, type detection, promoted headers) |
| **Data Modelling** | Star-style relationships, calculated tables, calendar table |
| **DAX** | `CALCULATE`, `DIVIDE`, `DISTINCTCOUNT`, `SELECTEDVALUE`, `SWITCH`, `VAR/RETURN`, `GENERATESERIES`, `SUMMARIZE`, `CALENDARAUTO` |
| **Visual Design** | Custom page backgrounds, page navigator, bookmarks, action buttons, conditional icons, slicers, gauge, donut, area, stacked and clustered charts |
| **Analysis** | KPI design, trend analysis, segmentation (age, department, charge type), what-if analysis |
| **Source Format** | Excel (`.xlsx`) |

---

## 🗃️ Dataset Contains

| Table | Rows | What it holds |
|---|---:|---|
| `patient info` | 30 | Patient demographics, status, admission/discharge dates, assigned doctor, room, surgery details, satisfaction rating & feedback |
| `appointment` | 35 | Appointment date/time, reason, diagnosis, fees, payment method, status |
| `bills` | 210 lines (30 bills) | Charge type (Surgery, Room, Test, Fees, Medicine, Other, Discount), value, payment method/status |
| `medical stock info` | 15 | Medicine name, category, supplier, cost/unit price, stock quantity, reorder level, expiry date |
| `medicine patient` | 517 | Medicine quantities dispensed to patients, by date |
| `patient test` | 30 | Test status, result (Normal/Abnormal), amount, notes |
| `bed info` | 13 | Room type (General, Private, ICU), bed count, occupied/available status |
| `staff` | 20 | Role (Nurse, Ward Boy), shift, salary, joining date, department |
| `Calender` | calculated | Date table with month, day and month-year columns |
| `Estimate Patient Amount`, `Estimate Commission Rate` | calculated | What-if parameters for the commission calculator |

**Data types:** text (IDs, names, status), integers (age, quantity, salary), decimals (cost price), dates (admission, discharge, appointment, expiry).

**Model relationships:** `appointment`, `bills`, `medicine patient`, `patient test` → `patient info` (many-to-one on `patient_id`); `medicine patient` → `medical stock info` (on `medicine_id`); `patient info` ↔ `bed info` (on room id).

---

## 📊 KPI Headline

| KPI | Value |
|---|---:|
| 👥 Total Patients | **30** |
| 🛏️ Admitted / Discharged | **8 / 22** |
| ✅ Discharge Rate | **73.3%** |
| ⭐ Average Satisfaction Rating | **4.16 / 5** (19 rated patients) |
| 💰 Total Bill Amount (net of discounts) | **700,505** |
| 🩺 Doctor Fees Billed | **24,300** |
| 💼 Doctor Commission (10% of bills) | **70,051** |
| 💊 Medicine Units Sold / In Stock | **3,928 / 4,030** |
| 🏨 Beds Occupied | **9 of 25 (36%)** |
| 📅 Appointments (Completed / Scheduled) | **30 / 5** |
| 🧪 Tests Completed (Abnormal results) | **30 (26 abnormal)** |
| 👩‍⚕️ Doctors / Staff | **15 / 20** |

<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/core_kpis.png" alt="Bank Loan KPI Summary" width="375">
</p>

---

## 🔍 Analysis

**1. Data preparation (Power Query)**
- Connected eight Excel workbooks, promoted headers and set correct data types.
- Built a `department` table from `staff` and a dedicated `Calender` date table.

**2. Data modelling**
- Linked every transaction table to `patient info` through All Necessary Tables.
  <p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/data_modeling.png" alt="Bank Loan KPI Summary" width="375">
</p>

**3. Calculations (DAX)**
- Created a central `Key_Measure` table holding all measures, for example:

```DAX
Total Bill Amount =
VAR gross = CALCULATE ( SUM ( bills[Value] ), bills[Charge_Type] <> "Discount" )
VAR disc  = CALCULATE ( SUM ( bills[Value] ), bills[Charge_Type] = "Discount" )
RETURN gross - disc

Discharged % =
VAR allpatient = CALCULATE ( [Patient Count], ALL ( 'patient info'[patient_status] ) )
RETURN DIVIDE ( [Discharged patient], allpatient )

Estimated Commission =
VAR amt  = MAX ( 'Estimate Patient Amount'[Estimate Patient Amount] )
VAR rate = MAX ( 'Estimate Commission Rate'[Estimate Commission Rate] )
RETURN amt * DIVIDE ( rate, 100 )
```

- Added calculated columns: `age category` (Under 18 / 18-30 / 31-45 / 46-60 / 60+), `bed status`, `room type`, and status icons (✔ for *Completed*) that use image URLs.

**4. Dashboard design**
- Six pages with custom backgrounds, a page navigator, bookmarks for the profile panel, and slicers for patient, doctor, month and date.

| Page | Purpose |
|---|---|
| 🏠 **Home** | Navigation hub with a short description of each page |
| 📈 **Overview** | Hospital-wide KPIs: patients, discharge %, beds, stock vs. sales, bills by charge type, patient status |
| 🧑‍🤝‍🧑 **Patient** | Single-patient profile: doctor, diagnosis, bed, ratings, bill, medicines used |
| 👨‍⚕️ **Doctor** | Doctor profile, salary, fees, commission and an interactive **Commission Calculator** |
| 🏨 **Hospital** | Age groups, bed availability by room type, surgery and test schedules |
| 💵 **Finance** | Bills, staff salaries, medicine stock vs. sales by medicine and supplier, monthly trends |

---

## 📖 Every KPI Depth Explained and Insights

### 1. Patient Count and Discharge %
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/patient_count.png" width="120" alt="Patient Count" />
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/patient_discharge.png" width="220" alt="Discharge Percentage" />
</p>

- **Definition:** distinct patients; discharged patients ÷ all patients.
- **Result:** 30 patients, 22 discharged (**73.3%**), 8 still admitted.
- **Insight:** the average stay of discharged patients is about **7.9 days** (range 4 to 10 days). Patients are split evenly by gender (15 / 15), and most are aged **31 to 60** (23 of 30). There are no patients under 18.
- For Patient Count and Discharged. **DAX** `DISTINCTCOUNT('patient info'[patient_id])` , `VAR allpatient= CALCULATE([Patient Count],ALL('patient info'[patient_status]))
RETURN DIVIDE([Discharged patient],allpatient)`

### 2. Patient Satisfaction Rating
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/satisfaction_rating.png" alt="Bank Loan KPI Summary" width="180">
</p>

- **Definition:** average of `satisfaction_rating` (1 to 5), shown as a star rating.
- **Result:** **4.16 / 5** from 19 rated patients. No one scored below 3 (3★ = 4 patients, 4★ = 8, 5★ = 7).
- **Insight:** the lowest ratings came from Gastroenterology (2), Nephrology (1) and Urology (1). Three discharged patients (P027, P028, P030) have no rating, so feedback coverage is incomplete.
- **DAX** `AVERAGE('patient info'[satisfaction_rating])`

### 3. Total Bill Amount (Revenue)
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/total_bill_amt.png" alt="Bank Loan KPI Summary" width="280">
</p>

- **Definition:** all charges excluding discounts, minus discounts.
- **Result:** gross billing **713,805**, discounts **13,300**, net **700,505**. Average bill per patient is about **23,350**, but the median is only **8,818**, so a few large bills pull the average up.
- **Insight by charge type (share of gross billing):**

| Charge Type | Amount | Share |
|---|---:|---:|
| Surgery | 430,000 | 60.2% |
| Room | 174,000 | 24.4% |
| Test | 52,000 | 7.3% |
| Other | 28,000 | 3.9% |
| Doctor Fees | 24,300 | 3.4% |
| Medicine | 5,505 | 0.8% |

- Surgery and room charges together make up **about 85%** of billing. Surgery revenue comes from only **9 bills** with a surgery value.
- By payment method (net): **Insurance 57.5%**, Credit Card 29.3%, Cash 13.2%.
- By age group, patients aged **46 to 60** have an average bill of about **56,983**, versus under 9,000 for every other age group.
- Top departments by billing: **Urology (122,650)**, **Oncology (90,130)**, **Orthopedics (87,460)**.

### 4. Doctor Fees, Commission and the Commission Calculator
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/doctor_fees.png" width="100" alt="Patient Count" />
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/doctor_commission.png" width="100" alt="Discharge Percentage" />
   <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/commission_calculator.png" width="255" alt="Discharge Percentage" />
</p>

- **Definition:** `Doctor Fees` = sum of bills with charge type *Fees*; `Doctor Commission Amount` = Total Bill Amount × 10%; the calculator lets users pick any patient amount and commission rate (0 to 100%).
- **Result:** 15 doctors with an average salary of **138,333** (range 115,000 to 160,000). 12 are *Available* and 3 are *On Leave*.
- **Insight:** at a 10% commission, the current net billing implies about **70,051** in total commission. The calculator makes it easy to test other rates before changing a policy.
- **DAX** `CALCULATE(SUM(bills[Value]),bills[Charge_Type]="fees")` , `[Total Bill Amount]*[Doctor Commission (%)]` ,
 `VAR amt  = MAX ( 'Estimate Patient Amount'[Estimate Patient Amount] )
VAR rate = MAX ( 'Estimate Commission Rate'[Estimate Commission Rate] )
RETURN amt * DIVIDE ( rate, 100 )`

### 5. Bed Occupancy
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/bed_status.png" alt="Bank Loan KPI Summary" width="165">
</p>

- **Definition:** occupied beds ÷ total beds from `bed info`.
- **Result:** 25 beds in total, **9 occupied (36%)**.

| Room Type | Beds | Occupied |
|---|---:|---:|
| General | 17 | 5 (29%) |
| Private | 4 | 4 (100%) |
| ICU | 4 | 0 (0%) |

- **Insight:** Private rooms are fully used while General beds have spare capacity and no ICU bed is in use.

### 6. Medicine Stock vs. Sales
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/stock_vs_sale.png" alt="Bank Loan KPI Summary" width="195">
</p>

- **Definition:** `Total Stock QTY` ( **DAX** `SUM('medical stock info'[stock_qty])` ) compared with `Total Medicine Sale QTY` ( **DAX** `SUM('medicine patient'[qty])` ).
- **Result:** 4,030 units in stock, 3,928 units dispensed across 517 dispensing records (May to Oct 2023). Monthly dispensing peaked in **June 2023 (839 units)**.
- **Insight:** for **8 of 15 medicines**, dispensed quantity is higher than the stock recorded. The biggest gaps are **Insulin (253 dispensed vs. 100 in stock)**, **Diazepam (300 vs. 150)** and **Ceftriaxone (200 vs. 120)**. Paracetamol, Ibuprofen and Omeprazole have the most unused stock.

### 7. Appointments and Tests
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/appointment_slicer.png" alt="Bank Loan KPI Summary" width="200">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/sugery%2Ctest.png" width="200" alt="Discharge Percentage" />
</p>

- **Result:** 35 appointments (30 completed, 5 scheduled follow-ups with fees still *Pending*). All 30 lab tests are completed, with **26 abnormal** and 4 normal results.
- **Insight:** the high share of abnormal results suggests the dataset reflects a sicker, admitted patient group, so follow-up care planning matters.
- Appointment In Doctor , Surgery In Hospital . 

### 8. Staff and Salary
- **Result:** 20 staff (15 nurses, 5 ward boys), total salary **794,000**. Nurses average **44,133** and ward boys **26,400**. Shifts: 10 morning, 5 evening, 5 night.
- **Insight:** half of the staff work the morning shift, so evening and night cover is thinner.

### 9. Other Important KPIs
<p align="left">
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/patient_info.png" width="310" alt="Patient Count" />
  <img src="https://github.com/iqbal-data/hospital-management-analysis-dashboard-powerbi/blob/main/Images/doctor_appointment.png" width="350" alt="Discharge Percentage" />
</p>

- **Patient Info:** Show all About Patient age , admission , discharged , cure , test etc
- **Doctor Appointment:** Show Doctor Past and Upcoming Appointments
  
---

## 💡 Key Insights

1. **Surgery drives the business.** 60% of billing comes from surgery, and only 9 bills carry a surgery value.
2. **Insurance is the main payer** at 57.5% of net revenue, so delays in insurance settlement would affect cash flow quickly.
3. **Patients aged 46 to 60 generate the highest bills** (about 7× the other age groups' average).
4. **Private rooms are at 100% occupancy**, while ICU and many General beds are free.
5. **Eight medicines are dispensed faster than the recorded stock**, including critical ones like Insulin and Ceftriaxone.
6. **Patient satisfaction is healthy (4.16 / 5)**, but 3 discharged patients were never rated.
7. **73% of patients are already discharged**, with a stable average stay of about 8 days.

---

## 🧗 Challenges Faced

- **Flat, denormalised patient table.** Doctor, room, department, surgery and satisfaction details are all stored in `patient info`. This repeats doctor salary on every patient row, so a simple sum counts it more than once (4,135,000 as a row sum vs. 2,075,000 for 15 unique doctors). Measures had to be written carefully.
- **Many-to-many relationship** between `patient info` and `bed info` on the room ID, because room IDs repeat in the bed table.
- **Calculated columns that depend on blanks** (`room type`, `bed status`) were hard to get right when most patients had no room assigned.
- **Zero-value bill lines.** 74 of 210 bill lines have a value of 0 (for example 21 surgery lines), so revenue per charge type had to be checked against the source.
- **Icons driven by image URLs** for status columns required measure-based logic (`IF Completed → check icon`).
- **Building a dynamic commission calculator** with `GENERATESERIES` (0 to 100% and 100 to 100,000) and `SELECTEDVALUE`.
- **Auto date/time tables** created many hidden date tables, increasing model size.

---

## ✅ Recommendations to Improve

**For the hospital**
1. **Reorder stock for high-demand medicines** (Insulin, Diazepam, Ceftriaxone, Salbutamol, Atorvastatin) and set automatic alerts when stock falls below the reorder level.
2. **Reduce idle stock** of slow movers such as Paracetamol and Ibuprofen to free up cash and avoid expiry.
3. **Plan Private-room capacity.** With 100% occupancy, consider converting some free General beds or adding Private rooms.
4. **Review ICU utilisation.** Four ICU beds are free, so check whether demand is genuinely low or patients are being routed elsewhere.
5. **Diversify revenue.** Because surgery is 60% of billing, grow outpatient services, diagnostics and preventive packages.
6. **Target the 46 to 60 age group** with health check-up and chronic-care programmes.
7. **Collect a rating from every discharged patient** with an automatic feedback reminder, and review low scores in Gastroenterology, Nephrology and Urology.
8. **Balance staff shifts.** Add evening and night nurses, since 50% of staff are on the morning shift.
9. **Set a clear discount policy.** Discounts total 13,300 (1.9%); keep tracking them by department.

---

## 🏁 Conclusion

This project turns eight separate hospital spreadsheets into one connected, interactive story. The dashboard shows a hospital with **good patient satisfaction (4.16/5)** and **steady discharges (73%)**, but with clear risks: **revenue concentrated in surgery and insurance**, **Private rooms at full capacity**, and **medicine stock that does not keep up with demand**.

By acting on the recommendations (restocking, capacity planning, revenue diversification and better feedback collection), management can improve both patient care and financial resilience. The project also demonstrates end-to-end BI skills: data cleaning, modelling, DAX, KPI design and storytelling.

---

## ⬇️ How to Download and Use Project

1. **Clone or download** this repository

2. **Install Power BI Desktop** (free) from the [Microsoft Store](https://www.microsoft.com/store/apps/9NTXR16HNW1T) or the Power BI website. Use a **recent version**, because this file was saved with a late-2026 release and older versions may not open it.

3. **Open** `Hospital_Analysis_Dashboard.pbix` by double-clicking it.

4. **Point the data to your folder** (the original file reads from `E:\`):
   - Go to **Home → Transform data → Data source settings**.
   - Select each Excel source and click **Change Source…**.
   - Browse to the matching file in the `/data` folder and click **OK**.

5. Click **Close & Apply**, then **Refresh**.

6. **Explore the report.** Start on the **Home** page and use the page navigator, slicers (patient, doctor, month) and the **Commission Calculator** on the Doctor page.

> 💡 **Tip:** if you only want to look at the dashboard, you can view the screenshots in the `/images` folder without installing anything.

### Repository structure
```

├── images/                    # Dashboard screenshots
├── Raw_data/                  # Dashboard Tables and data
├── Customer Analytics.pbix    # Dataset, data model, pivot tables, and dashboards
└── README.md                  # Project documentation
```

---

## 👋 About Me

Hi, I'm **Iqbal Danish**, an aspiring **Data Analyst** passionate about turning raw data into clear, decision-ready insights.

- 🎓 **Background:** Currently pursuing a Bachelor of Business Administration (BBA)
- 🛠️ **Skills:** Excel, Statistics, Power BI, Python, SQL, and Interactive Dashboard Creation
- 💼 **Interests:** Data Analytics, Business Intelligence, Data Storytelling, and Retail/E-commerce Operations
- 🎯 **Currently:** Looking for a **Data Analyst** role.

**Let's connect**

- 💼 LinkedIn: _[your-linkedin-url]_
- 🐙 GitHub: _[your-github-url]_
- 📧 Email: _[your-email]_

⭐ *If you found this project helpful, please consider giving the repository a star!*
