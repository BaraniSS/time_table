# Ex04 Time Table
NAME: BARANI SS

REG NO: 212224230032
# Date:07/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Slot Time Table</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:12px;background:#f2f2f2;font-family:"Times New Roman",Times,serif;color:#000}
.page{max-width:900px;margin:0 auto;background:#fff;padding:16px 20px 30px}
.banner{display:block;width:100%;max-width:680px;height:auto;margin:0 auto}
h1{font-size:1.05rem;text-align:center;margin:26px 0 8px;font-weight:700}
.wrap{overflow-x:auto}
table.slot{width:100%;min-width:760px;border-collapse:separate;border-spacing:3px;background:#2f6f78;border:3px solid #2f6f78;box-shadow:0 3px 6px rgba(0,0,0,.45),inset 0 0 0 2px #7fb6bd;text-align:center}
table.slot th{background:#ffff33;padding:8px 4px;border:1px solid #555;font-size:1rem;font-weight:700}
table.slot td{background:#00e5ee;padding:10px 4px;font-size:1rem}
table.slot td.time{background:#ffff33;font-weight:700;border:1px solid #555;font-size:.92rem}
table.slot td.lunch{letter-spacing:8px}
table.slot td.holiday{background:#ffe9a8;font-weight:700;letter-spacing:4px}
table.slot td.holiday div{writing-mode:vertical-rl;margin:0 auto}
table.subjects{width:100%;min-width:560px;border-collapse:separate;border-spacing:2px;margin-top:26px;border:2px solid #999;background:#ddd;font-size:1rem}
table.subjects th,table.subjects td{background:#fff;border:1px solid #888;padding:7px 8px;text-align:center}
table.subjects td.name{text-align:left}
@media print{body{background:#fff;padding:0}}
</style>
</head>
<body>
<div class="page">
  <h1>SLOT TIME TABLE - NIRUDHI A</h1>

  <div class="wrap">
  <table class="slot">
    <tr><th>Day/Time</th><th>Monday</th><th>Tuesday</th><th>Wednesday</th><th>Thursday</th><th>Friday</th><th>Saturday</th><th>Sunday</th></tr>
    <tr><td class="time">8:00–9:30 AM</td><td>FREE SLOT</td><td>PYP</td><td>PYP</td><td>PYP</td><td>PYP</td><td>FWAD</td><td class="holiday" rowspan="7"><div>HOLIDAY</div></td></tr>
    <tr><td class="time">9:44–11:14 AM</td><td>FWAD</td><td>FWAD</td><td>DLA</td><td>DLA</td><td>DLA</td><td>MENTOR MEET</td></tr>
    <tr><td class="time">11:14 AM–12:44 PM</td><td>MENTOR MEET</td><td>-</td><td>MENTOR MEET</td><td>MENTOR MEET</td><td>IML</td><td>-</td></tr>
    <tr><td class="time">12:44–1:15 PM</td><td colspan="6">L U N C H</td></tr>
    <tr><td class="time">1:15–2:44 PM</td><td>DLA</td><td>FWAD</td><td>-</td><td>IML</td><td>IML</td><td>-</td></tr>
    <tr><td class="time">2:44–3:00 PM</td><td>FWAD</td><td>DLA</td><td>DLA</td><td>DLA</td><td>--</td>IML</td><td>-</td></tr>
    <tr><td class="time">3:00–4:30 PM</td><td>-</td><td>IML</td><td>IML</td><td>_</td><td>IML</td><td>-</td></tr>
  </table>
  </div>

  <!-- Replace the "-" with the real subject codes, e.g. 19AI414 -->
  <div class="wrap">
  <table class="subjects">
    <tr><th>S. No.</th><th>Subject Code</th><th>Subject Name</th></tr>
    <tr><td>1.</td><td>19AI414</td><td class="name">Fundamentals of Web Application Development (FWAD)</td></tr>
    <tr><td>2.</td><td>19AI301</td><td class="name">Python Programming (PYP)</td></tr>
    <tr><td>3.</td><td>19AI410 </td><td class="name">Deep Learning and Its Applications (DLA)</td></tr>
    <tr><td>4.</td><td>19AI413</td><td class="name">Introduction to Machine Learning (IML)</td></tr>
  </table>
  </div>
</div>
</body>
</html>```

```
# OUTPUT
<img width="1193" height="832" alt="Gemini_Generated_Image_gsoeiwgsoeiwgsoe" src="https://github.com/user-attachments/assets/268ac277-232c-4db4-a4bd-6b279a3bfb50" />


<img width="698" height="222" alt="Screenshot 2026-12-03 214636" src="https://github.com/user-attachments/assets/d8312032-2414-4e23-b851-120ec253700e" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
