EX-08 Student Slot Schedule using Bootstrap

AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

DESIGN STEPS:

Step 1:
Clone the repository from GitHub.

Step 2:
Create a Django project.

Step 3:
Create a New App under the Django project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website on localhost.
PROGRAM:

```
<!DOCTYPE html>
<h1 class="h4 mb-3">Daily Class Timetable</h1>
<div class="btn-group flex-wrap mb-3" id="days" role="group" aria-label="Choose a day"></div>

<div class="table-responsive">
  <table class="table table-bordered table-hover align-middle bg-white">
    <caption id="caption" class="caption-top fw-semibold"></caption>
    <thead class="table-dark">
      <tr><th>Period</th><th>Time</th><th>Course Code</th><th>Subject</th><th>Faculty</th><th>Room</th><th>Type</th></tr>
    </thead>
    <tbody id="rows"></tbody>
  </table>
</div>
<p class="text-muted small">Sample data for demonstration. Edit the timetable in script.js.</p>
```

OUTPUT:
<img width="1035" height="392" alt="image" src="https://github.com/user-attachments/assets/d3b1d999-6683-4a1a-9466-f51b6974ac1d" />
<img width="1317" height="681" alt="image" src="https://github.com/user-attachments/assets/40ca856a-69b4-489e-8407-6a00f9e5aabf" />

RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
