# 🏥 Hospital Emergency Room Dashboard

![Hospital Emergency Room Dashboard](assets/dashboard.png)

A monthly Excel dashboard built from real (anonymized) hospital ER data — patient counts, wait times, satisfaction scores, admission status, gender split, age groups, and department-wise load, all on one clean screen.

I basically wanted to see, at a glance, how the ER is performing month by month — is the wait time going up, are we admitting more people than we're turning away, which department is getting hammered, that kind of stuff. So I pulled the raw data into Excel, cleaned it up, and built this interactive dashboard on top of it.

## 📊 What's inside

- **`Hospital Emergency Room Data.csv`** — the raw dataset (patient ID, admission date, gender, age, race, department referral, admission flag, satisfaction score, wait time).
- **`Hospital Emergency Room Dashboard Excel.xlsx`** — the actual Excel file with the dashboard, slicers, and all the formulas.
- **`Hospital Emergency Room Dashboard Excel.pdf`** — a snapshot of the dashboard as a PDF, so you can view it without opening Excel.
- **`assets/dashboard.png`** — a cropped image of the dashboard (the one at the top of this README).

## 🔍 What you can see on the dashboard

- **Month slicer** — jump between Jan–Dec and everything else updates instantly.
- **Key numbers up top** — total patients, average wait time, and patient satisfaction score, each with a little trend sparkline.
- **Patient Attend Status** (pie chart) — how many patients were seen on time vs. delayed.
- **Gender Wise Analysis** (donut chart) — male vs. female patient split.
- **Admission Status table** — admitted vs. not admitted, with percentages and progress bars.
- **No. of Patient by Age Group** (bar chart) — which age brackets are showing up most.
- **No. of Patient by Department** (horizontal bars) — where the patient load is actually concentrated (spoiler: General Practice and "None" dominate).

## 🛠️ How it was made

1. Started with the raw CSV export of ER visits.
2. Cleaned it up in Excel — fixed blank satisfaction scores, standardized date formats, etc.
3. Built pivot tables for each metric (admission status, gender, age buckets, department).
4. Wired everything to a single **Month** slicer so the whole dashboard reacts to one filter.
5. Styled it to look like a proper report — dark navy theme, card-based layout, consistent color coding (blue = primary, orange = secondary).

## 🚀 How to use it

- Open `Hospital Emergency Room Dashboard Excel.xlsx` in Excel, click a month in the slicer, and watch the whole dashboard update.
- Don't have Excel handy? Just open the PDF for a static view, or check the image at the top of this file.
- Want to reuse the raw data for your own analysis? Grab the CSV — it's the untouched source data.

## 📌 Notes

- This is sample/demo hospital data — not real patient records — so feel free to poke around and experiment with it.
- The dashboard is currently filtered to **June** in the screenshot/PDF — swap the slicer in Excel to see any other month.

---

Made with Excel, a bit of patience, and way too many pivot tables. If you spot something worth improving, PRs are welcome.
