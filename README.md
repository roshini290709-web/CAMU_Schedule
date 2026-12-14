# Ex08 CAMU Schedule using Bootstrap
## Date:14/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>My Schedule</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <table class="table bg-success table-bordered table-stripped" cellspacing="2" cellpadding="10" align="center">
        <h3 align="center">SLOT TIME TABLE - ANLI JOVITA C (26008892)</h3>
        <tr class="bg-danger" align="center">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr align="center">
        <td class="bg-danger"><b>8.00 - 9.30</b></td>
        <td colspan="2" align="center">FREE SLOT</td>
        <td>FWAD</td>
        <td>FREE SLOT</td>
        <td>STATISTICS</td>
        <td>PYTHON</td>
        </tr>
        <tr align="center">
            <td class="bg-danger"><b>9.45 - 11.15</b></td>
            <td>FWAD</td>
            <td>GER</td>
            <td>FREE SLOT</td>
            <td>STATISTICS</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
        </tr>
        <tr align="center">
        <td class="bg-danger"><b>11.15 - 1.15</b></td>
        <td colspan="6" align="center">LUNCH</td>
        </tr>
        <tr align="center">
            <td class="bg-danger"><b>1.15 - 2.45</b></td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td colspan="3" align="center">FREE SLOT</td>
            <td>CDS</td>
        </tr>
        <tr align="center">
            <td class="bg-danger"><b>3.00 - 4.30</b></td>
            <td>EMPD</td>
            <td>EDM</td>
            <td>PYTHON</td>
            <td>GER</td>
            <td>PYTHON</td>
            <td>EMPD</td>
        </tr>
        
        <br><br>    

        <table class="table table-bordered" cellspacing="2" cellpadding="10" align="center">
            <tr  class="bg-info" align="center">
                <th>S.NO.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr align="center">
                <td class="bg-info">1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development(FWAD)</td>
            </tr>
            <tr align="center">
                <td class="bg-info">2.</td>
                <td>19GE626</td>
                <td>German Language A1 Basic(GER)</td>
            </tr>
            <tr align="center">
                <td class="bg-info">3.</td>
                <td>19AI301</td>
                <td>Python Programming(PYTHON)</td>
            </tr>
            <tr align="center">
                <td class="bg-info">4.</td>
                <td>19EY708</td>
                <td>Career Development Skills(CDS)</td>
            </tr>
            <tr align="center">
                <td class="bg-info">5.</td>
                <td>19MA211</td>
                <td>Statistics and Numerical Methods(STATISTICS)</td>
            </tr>
            <tr align="center">
                <td class="bg-info">6.</td>
                <td>19AI303</td>
                <td>Engineering Mechanics and Product Development(EMPD)</td>
            </tr>
            <tr align="center">
                <td class="bg-info">7.</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling(EDM)</td>
            </tr>

    </body>

</html>
```


## OUTPUT:

<img width="1726" height="617" alt="Screenshot 2026-12-14 101046" src="https://github.com/user-attachments/assets/d6cc4698-5c20-45e1-9b1d-a26c4b6cc818" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
