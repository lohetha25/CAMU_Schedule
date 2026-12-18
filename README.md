# Ex08 CAMU Schedule using Bootstrap
## Date:19/12/2026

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
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="/">CAMU Schedule</a>

            <button class="navbar-toggler" type="button"
                    data-bs-toggle="collapse"
                    data-bs-target="#mainNavbar">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="mainNavbar">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="/">Timetable</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Class Timetable -->
    <main class="container my-5">

        <div class="text-center mb-4">
            <h1 class="fw-bold text-primary">Class Timetable</h1>
            <p class="text-secondary">Daily class schedule</p>
        </div>

        <div class="table-responsive shadow-sm rounded">

            <table class="table table-bordered table-striped table-hover table-light align-middle text-center mb-0">

                <thead class="table-primary">
                    <tr>
                        <th>Time</th>
                        <th>Monday</th>
                        <th>Tuesday</th>
                        <th>Wednesday</th>
                        <th>Thursday</th>
                        <th>Friday</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>9:00 - 10:00</th>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>Database</td>
                    </tr>

                    <tr>
                        <th>10:00 - 11:00</th>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Web Development</td>
                        <td>Python</td>
                    </tr>

                    <tr>
                        <th>11:00 - 12:00</th>
                        <td>Database</td>
                        <td>Web Development</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Web Development</td>
                    </tr>

                    <tr class="table-warning">
                        <th>12:00 - 1:00</th>
                        <td colspan="5" class="fw-bold">Lunch Break</td>
                    </tr>

                    <tr>
                        <th>1:00 - 2:00</th>
                        <td>Web Development</td>
                        <td>Database</td>
                        <td>Python</td>
                        <td>Database</td>
                        <td>Mathematics</td>
                    </tr>

                    <tr>
                        <th>2:00 - 3:00</th>
                        <td>English</td>
                        <td>Python</td>
                        <td>Web Development</td>
                        <td>Python</td>
                        <td>English</td>
                    </tr>
                </tbody>

            </table>
        </div>

        <p class="text-muted text-center small mt-3">
            Note: This is a sample timetable.
        </p>

    </main>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center py-3 mt-5">
        <div class="container">
            <p class="mb-0">Created by Lohetha Lohetha</p>
        </div>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```

## OUTPUT:
<img width="1915" height="695" alt="image" src="https://github.com/user-attachments/assets/c8bc2b36-7f33-462c-aba3-faf095605085" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
