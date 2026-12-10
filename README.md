# 🏥 Hospital Analysis Dashboard | Power BI

> An interactive, six-page Power BI dashboard that turns raw hospital records (patients, doctors, beds, billing, pharmacy and staff) into clear answers for hospital management.

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-blue)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-green)
![Domain](https://img.shields.io/badge/Domain-Healthcare-red)

<!-- Add a screenshot of your Home page here -->
![Dashboard Preview](images/home.png)

---

## 📖 Introduction

Hospitals generate data every minute, from admissions and surgeries to medicine dispensing and bills. When that data sits in separate spreadsheets, it is hard to see how the hospital is really performing.

This project brings eight Excel data sources into one **star-style data model** and presents them in a **six-page, navigable Power BI dashboard**:

| Page | Purpose |
|------|---------|
| 🏠 **Home** | Landing page with navigation buttons to every section |
| 📊 **Overview** | Hospital-wide KPIs: patients, discharges, satisfaction, billing, beds, medicine |
| 🧑‍🤝‍🧑 **Patient** | Drill into a single patient's profile, diagnosis, doctor, bill and medicines |
| 👨‍⚕️ **Doctor** | Doctor profile, fees, salary, availability and an interactive commission estimator |
| 🛏️ **Hospital** | Bed and room occupancy, surgery schedule, age groups and lab test results |
| 💰 **Finance** | Revenue by charge type, medicine sales vs. stock, supplier view, staff and salary summary |

**Why it matters:** hospital managers can spot bed pressure, stock risks, revenue drivers and patient-experience trends in seconds instead of hours.

---

## 📂 Dataset File

The dashboard is built from **eight Excel files** (each with a single sheet named `Sheet1`):

| File | Description |
|------|-------------|
| `patient_info.xlsx` | Patient, doctor, room/bed, department, satisfaction and surgery details |
| `appointments.xlsx` | Appointment schedule, status, diagnosis, fees and payment method |
| `bills.xlsx` | Itemised bills per patient by charge type |
| `patient_tests.xlsx` | Lab tests, results and amounts |
| `medicine_patient.xlsx` | Medicines dispensed to each patient (quantity and date) |
| `medical_stock_info.xlsx` | Medicine stock, prices, suppliers and expiry dates |
| `Beds_Info.xlsx` | Beds by room type and availability |
| `Staff.xlsx` | Non-doctor staff: role, department, salary and shift |

📁 **Where to find them:** `data/` folder in this repository *(add your Excel files here)*.

> ⚠️ **Note:** The original Power Query connections point to `E:\` on my machine. See [How to Download and Use Project](#-how-to-download-and-use-project) to re-point them in under a minute.

---

## ❓ Question To Solve

> **"How is the hospital performing across patient care, capacity, doctors, pharmacy and finance, and where should management act first?"**

This breaks down into practical sub-questions:

1. How many patients are admitted vs. discharged, and how satisfied are they?
2. Are beds and rooms being used efficiently?
3. Which charges drive hospital revenue?
4. Is medicine stock keeping pace with demand?
5. How do doctors contribute to revenue, and what could their commission look like?
6. Which age groups and departments see the most patients?

---

## 🛠️ Skills Used or Tools Used

**Tools**
- **Power BI Desktop**: report design, visuals, navigation and bookmarks
- **Power Query (M)**: importing and cleaning the Excel sources
- **DAX**: KPI measures, calculated tables and conditional logic
- **Microsoft Excel**: source data

**Skills demonstrated**
- Data cleaning and type transformation
- Data modelling (one-to-many relationships, a dedicated Calendar table)
- DAX measures (`CALCULATE`, `DISTINCTCOUNT`, `DIVIDE`, `SELECTEDVALUE`, `VAR/RETURN`)
- **What-if parameters** (`GENERATESERIES`) for the commission estimator
- Interactive design: page navigator, **bookmarks** (filter panel show/hide), advanced slicers
- Conditional icons driven by DAX (✅ / ❌ for test and surgery status)
- Star-rating visual built with `REPT(UNICHAR())`
- Custom dashboard backgrounds and consistent UI layout
- Business storytelling and insight writing

---

## 🗃️ Dataset Contains

The model contains **8 business tables** plus date helper tables.

| Table | Rows | Key columns |
|-------|-----:|-------------|
| `patient info` | 30 | `patient_id`, name, gender, age, blood group, admission/discharge date, status, doctor, room, bed, department, satisfaction rating & feedback, surgery details |
| `appointment` | 35 | `appointment_id`, `patient_id`, `doctor_id`, date, time, status, reason, diagnosis, fees, payment method |
| `bills` | 210 | `bill_id`, `patient_id`, `Charge_Type` (Surgery, Room, Test, Medicine, Fees, Other, Discount), `Value`, payment status/method |
| `patient test` | 30 | test id, `patient_id`, test/result date, status, result (Normal/Abnormal), amount |
| `medicine patient` | 517 | `patient_id`, `medicine_id`, `qty`, `date` |
| `medical stock info` | 15 | `medicine_id`, name, category, supplier, cost/unit price, `stock_qty`, reorder level, expiry date |
| `bed info` | 17 | `room_id`, `room_type` (General / Private / ICU), `beds`, `status` |
| `staff` | 20 | `staff_id`, name, department, role, salary, shift |
| `Calender` | auto | Date, Month, Month-Yr, Day (generated with DAX) |

**Data period:** May 2023 – October 2023.
**Relationships:** `appointment`, `bills`, `medicine patient` and `patient test` link to `patient info` on `patient_id`, and `medicine patient` links to `medical stock info` on `medicine_id`.

---

## 🎯 KPI Headline

| KPI | Value | How it is calculated |
|-----|------:|----------------------|
| 👥 **Total Patients** | **30** | `DISTINCTCOUNT(patient_id)` |
| ✅ **Discharged Patients** | **22** | Patient Count where status = *Discharged* |
| 📈 **Discharged %** | **73.3%** | Discharged ÷ all patients |
| 🛌 **Currently Admitted** | **8** | Patient Count where status = *Admitted* |
| ⭐ **Patient Satisfaction** | **4.16 / 5** | Average of 19 submitted ratings |
| 🗓️ **Appointments** | **35** | 30 completed + 5 scheduled |
| 💵 **Total Bill Amount** | **713,805** | Sum of bill values less the discount lines |
| 🩺 **Doctor Fees** | **24,300** | Bill value where charge type = *Fees* |
| 💊 **Medicine Units Sold** | **3,928** | `SUM(qty)` |
| 📦 **Medicine Stock on Hand** | **4,030** | `SUM(stock_qty)` |
| 🛏️ **Bed Occupancy** | **36%** (9 of 25) | Occupied beds ÷ total beds |
| 👨‍⚕️ **Doctors / Staff** | **15 / 20** | Distinct doctors, staff headcount |

*(Currency is shown as recorded in the source data.)*

---

## 🔍 Analysis

**1. Data preparation (Power Query)**
- Connected 8 Excel workbooks and promoted headers.
- Set correct data types (text, whole number, date, time, decimal).
- Kept `patient info` as a single wide table that already joins doctor, room, department, satisfaction and surgery details.

**2. Data modelling**
- Built many-to-one relationships from the transaction tables to `patient info` and from `medicine patient` to `medical stock info`.
- Created a `Calender` table with `CALENDARAUTO()` and added Month, Month-Yr and Day columns.
- Added helper columns such as **age group** (18–30, 31–45, 46–60, 60+) and **discharge month**.

**3. DAX measure layer** (stored in a `Key_Measure` table)
- Patient KPIs: `Patient Count`, `Discharged patient`, `Discharged %`, `Admited Status`
- Finance KPIs: `Total Bill Amount`, `Doctor Fees`, `Doctor Commission Amount`
- Pharmacy KPIs: `Total Medicine Sale QTY`, `Total Stock QTY`
- Visual helpers: star rating, status icons (`Check Icon` / `Image`)

**4. Dashboard design**
- Custom background for each page, a navigation hub on the Home page and a page navigator on every other page.
- Patient and Doctor pages use **bookmarks** to open and close filter panels.
- The Doctor page includes **what-if sliders** (patient spend and commission rate) feeding a gauge against a target.

**5. Insight generation**
- Compared each KPI across time, department, room type, age group and charge type, then wrote the findings below.

---

## 📊 Every KPI Depth Explained and Insights

### 1️⃣ Patient Volume and Discharge Rate
- **What it shows:** how many patients the hospital treated and how many have left.
- **Result:** 30 patients, of whom 22 are discharged (**73.3%**) and 8 are still admitted.
- **Insight:** Discharges are fairly steady month to month (3 to 5 per month between May and October), so there is no sign of a discharge bottleneck. The average stay is about **8 days** (range 4 to 10).

### 2️⃣ Patient Demographics
- **What it shows:** age and gender mix of patients.
- **Result:** 15 male and 15 female patients; ages 28–64 (average ≈ 46).
- **Insight:** **31–45 is the largest age group (13 patients, 43%)**, followed by 46–60 (10 patients). Only 3 patients are under 30. Services should be tuned for working-age adults and the early 50s and 60s.

### 3️⃣ Patient Satisfaction
- **What it shows:** star rating and written feedback per patient.
- **Result:** average **4.16 out of 5** from 19 ratings (7 five-star, 8 four-star, 4 three-star, none lower).
- **Insight:** Praise centres on attentive doctors and successful surgeries. The lower scores mention **long waiting time, unclear communication and missing recovery information**. These are service-process issues, not clinical ones.

### 4️⃣ Billing and Revenue Mix
- **What it shows:** where hospital income comes from, by charge type.
- **Result (charge lines before discount):**

| Charge Type | Amount | Share |
|-------------|-------:|------:|
| Surgery | 430,000 | 60.2% |
| Room | 174,000 | 24.4% |
| Test | 52,000 | 7.3% |
| Other | 28,000 | 3.9% |
| Doctor Fees | 24,300 | 3.4% |
| Medicine | 5,505 | 0.8% |
| *Discounts given* | *13,300* | *1.9% of charges* |

- **Insight:** **Surgery and room charges make up about 85% of revenue.** The average bill is ~23,800 but the median is only ~8,900, so a small number of high-value surgical patients drive the totals. All 210 bill lines are marked *Paid*, and payments are spread evenly across Insurance (11 patients), Cash (10) and Credit Card (9).

### 5️⃣ Bed and Room Occupancy
- **What it shows:** how much of the hospital's capacity is in use.
- **Result:** 9 of 25 beds occupied (**36%**).
- **Insight:** Occupancy is very uneven. **All 4 Private beds are occupied (100%)**, General is at 5 of 17 (29%) and **ICU has 4 beds with none occupied**. Private rooms are the capacity constraint while general capacity has room to spare.

### 6️⃣ Medicine Sales vs. Stock
- **What it shows:** pharmacy demand compared with stock levels, by medicine, supplier and month.
- **Result:** 3,928 units sold against 4,030 in stock. Top sellers: **Ranitidine (312), Diazepam (300), Salbutamol (291)**.
- **Insight:** For **8 of 15 medicines, units sold exceed the stock currently recorded**, led by **Insulin (253 sold vs. 100 in stock)**, Diazepam, Ceftriaxone and Salbutamol. These are the first items to review for reorder. At the other end, Paracetamol and Ibuprofen have the largest buffers. Sales peak on **Thursdays and Wednesdays** and are lowest on Fridays and Tuesdays. June was the busiest month (839 units).

### 7️⃣ Doctors and Commission Estimator
- **What it shows:** doctor profile, availability, fees and an interactive commission calculator.
- **Result:** 15 doctors across 15 specialisations, average experience of about 10 years, with doctor commission set at **10%** of the total bill (≈ 71,380 on the full bill amount).
- **Insight:** **3 of the 15 doctors are currently on leave** and they are linked to 5 patient records, so cover planning matters. Dr. Anita Patel handled the most patients (3). The what-if sliders let a user test different patient spend and commission rates without changing the model.

### 8️⃣ Surgeries and Lab Tests
- **What it shows:** surgery appointment status and test results with ✅/❌ icons.
- **Result:** all 30 surgery appointments and all 30 lab tests are *Completed*. Of the test results, **26 (87%) are Abnormal** and 4 are Normal.
- **Insight:** The high share of abnormal results suggests tests are being ordered for patients with confirmed clinical concerns. The 5 remaining scheduled appointments (25–27 Oct 2023) all belong to patients already in the system.

### 9️⃣ Staff and Workforce
- **What it shows:** headcount, roles, shifts and salaries.
- **Result:** 20 support staff (15 nurses, 5 ward boys) across 10 departments; average salary ≈ 39,700.
- **Insight:** Half the staff work the **morning shift (10)**, with 5 each on evening and night, so coverage is heaviest in the morning.

---

## 💡 Key Insights

1. **Surgery and room charges generate ~85% of revenue.** Protecting surgical capacity is the biggest financial lever.
2. **Private rooms are fully occupied while ICU and General beds are under-used.** Capacity is mismatched with demand.
3. **Eight of fifteen medicines sold more units than current stock levels**, with Insulin the most extreme. This is a stock-out risk.
4. **Satisfaction is strong (4.16/5)**, and the weak spots are waiting time and communication, not treatment quality.
5. **73% of patients are discharged**, with a steady monthly flow and an average stay of about 8 days.
6. **Patients aged 31–60 make up about 77% of the patient base.**
7. **Three doctors on leave** can create coverage gaps for the patients assigned to them.
8. **87% of lab results are abnormal**, which points to high clinical need among the tested patients.

---

## 🧗 Challenges Faced

- **A very wide source table.** `patient info` holds 50+ columns (doctor, room, department, satisfaction, surgery). I had to plan measures carefully so counts such as doctors or patients are not duplicated.
- **Relationship design.** The room-to-bed link is many-to-many, so I had to control filter direction to avoid ambiguous results.
- **Charge-type logic.** All billing sits in one `Value` column split by `Charge_Type`, so fees, discounts and totals required conditional `CALCULATE` measures.
- **Inconsistent and empty data.** Some columns had blank values, inconsistent labels (for example *Occupied* vs. *Occuppied*), a payment value of `0`, and unused empty columns in the staff file. These were handled with helper columns and filters.
- **Date handling.** The sources have many date fields, so I created a dedicated Calendar table and Month-Yr sorting for clean trends.
- **Dynamic visuals.** Building DAX-driven status icons, star ratings and a what-if commission gauge took experimentation.
- **User experience.** Fitting six data-heavy pages into a clean, consistent layout with working navigation and bookmark panels took several design iterations.
- **Small sample size.** With 30 patients, results are illustrative and should not be treated as statistically conclusive.

---

## ✅ Recommendations to Improve

1. **Rebalance bed capacity.** Private rooms run at 100% while ICU sits empty. Review the room mix or introduce a waitlist and an upgrade or transfer policy.
2. **Set automatic reorder alerts.** Add a "stock vs. reorder level" indicator and raise urgent orders for Insulin, Diazepam, Ceftriaxone and Salbutamol.
3. **Track medicine expiry.** Add an expiry-date alert so short-dated stock is used first.
4. **Cut waiting time and improve communication.** Use feedback themes to introduce appointment slotting, clearer discharge instructions and post-surgery recovery guides.
5. **Plan doctor cover.** Show on-leave doctors on the scheduling view and assign backups for their patients.
6. **Grow beyond surgery dependence.** Surgery is 60% of billing. Promote diagnostics, preventive check-ups and outpatient packages to diversify income.
7. **Target the 31–60 age group** with check-up and chronic-care programmes.
8. **Add time to the finance data.** Adding a bill date would enable monthly revenue trends and forecasting.
9. **Extend the model.** Add wait time, readmission rate and cost-per-patient KPIs, and refresh the report on a schedule with live data.

---

## 🏁 Conclusion

This dashboard shows how scattered hospital spreadsheets can become a single decision-support tool. Across 30 patients and six months of activity, the analysis highlights a **well-rated hospital (4.16/5) with a healthy discharge rate (73%)**, but also three clear action areas: **a private-bed capacity squeeze, medicine stock that lags demand, and a revenue base concentrated in surgery**.

Beyond the findings, the project demonstrates end-to-end analytics skills: **data cleaning, modelling, DAX, interactive design and business storytelling**. The same approach scales directly to larger, real-world hospital datasets.

---

## 🚀 How to Download and Use Project

### Prerequisites
- **Power BI Desktop** (free, Windows): [Download here](https://powerbi.microsoft.com/desktop/)
- An internet connection (patient/doctor photos and some icons load from online image links)

### Steps

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
   Or click **Code → Download ZIP** on GitHub and extract it.

2. **Open the project folder** and locate:
   - `Hospital_Analysis_Dashboard.pbix`
   - `data/` (the 8 Excel files)

3. **Open the dashboard** by double-clicking `Hospital_Analysis_Dashboard.pbix` in Power BI Desktop.

4. **Re-point the data source** (needed because the files were originally loaded from `E:\`):
   - Go to **Home → Transform data → Data source settings**.
   - Select each Excel path and click **Change Source…**.
   - Browse to the matching file inside the `data/` folder.
   - Click **Close & Apply**.

5. **Refresh** the report with **Home → Refresh**.

6. **Explore.** Start on the **Home** page and use the navigation buttons to move between Overview, Patient, Doctor, Hospital and Finance. Use the slicers, the filter-panel buttons and the commission sliders to interact.

### Suggested repository structure
```
📁 hospital-analysis-dashboard
 ├── 📄 README.md
 ├── 📊 Hospital_Analysis_Dashboard.pbix
 ├── 📁 data/        (8 Excel source files)
 └── 📁 images/      (dashboard screenshots)
```

---

## 👋 About Me

Hi, I'm **[Your Name]**, an aspiring **Data Analyst** who enjoys turning raw data into clear stories and useful decisions. I work with **Power BI, SQL, Excel and Python**, and I'm especially interested in healthcare analytics and dashboard design.

*(Edit this paragraph with your education, experience and the kind of role you are looking for.)*

📫 **Let's connect**
- 💼 LinkedIn: [your-linkedin-url](https://www.linkedin.com/in/your-profile)
- 🐙 GitHub: [your-github-username](https://github.com/your-username)
- 📧 Email: your.email@example.com

⭐ *If you found this project helpful, please give the repository a star!*
