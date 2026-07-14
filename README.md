# Hospital Emergency Room Dashboard

![Hospital Emergency Room Dashboard](assets/dashboard.png)

So this is a small dashboard I built in Excel using some ER (emergency room) data. Nothing fancy, just wanted a quick way to look at monthly patient numbers, wait times, satisfaction scores, and which departments are getting the most load, without digging through raw rows every time.

Everything on it updates when you click a month on the left side, so you can flip through Jan to Dec and see how things change.

### Files in here

<img src="https://api.iconify.design/mdi/file-delimited-outline.svg?color=%232f6fed" width="16" height="16" align="top"> `Hospital Emergency Room Data.csv` - the raw data, straight from the source. Patient id, age, gender, department, wait time, all of it.

<img src="https://api.iconify.design/mdi/microsoft-excel.svg?color=%232f6fed" width="16" height="16" align="top"> `Hospital Emergency Room Dashboard Excel.xlsx` - the actual Excel file with the dashboard, slicers and pivot tables built in.

<img src="https://api.iconify.design/mdi/file-pdf-box.svg?color=%232f6fed" width="16" height="16" align="top"> `Hospital Emergency Room Dashboard Excel.pdf` - same dashboard, exported as a PDF in case someone doesn't have Excel open.

<img src="https://api.iconify.design/mdi/image-outline.svg?color=%232f6fed" width="16" height="16" align="top"> `assets/dashboard.png` - the image you see up top, cropped and ready to drop anywhere.

### What's actually on it

It's got the total patient count, average wait time and satisfaction score up top with little sparkline trends. Below that there's a pie chart for on-time vs delayed patients, a donut for male/female split, a table showing admitted vs not admitted, a bar chart breaking patients down by age group, and a horizontal bar chart showing which department gets hit the hardest (turns out General Practice and walk-ins with no specific department make up most of it).

### How I built it

Started with the CSV, cleaned up the messy bits in Excel (some blank satisfaction scores, inconsistent date formats), then built pivot tables for each chart. All of them are connected to one month slicer so the whole thing moves together when you filter. Colors are just navy blue and orange to keep it easy on the eyes and not too busy.

### Using it

Open the xlsx file, click around the month list on the left, and everything reacts. If you just want to see what it looks like without opening Excel, the PDF or the PNG image both work fine.

Right now it's showing June's data in the screenshot, but you can pick any month once you open the actual file.

Just a heads up, this is sample data, not real patient records, so feel free to mess around with it or reuse the file for your own practice.
