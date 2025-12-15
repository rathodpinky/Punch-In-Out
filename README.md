<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>In-Out Punch System</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background: #f4f6f9;
        }
        .card {
            border-radius: 12px;
        }
        .time {
            font-size: 18px;
            font-weight: bold;
        }
        table {
            font-size: 14px;
        }
    </style>
</head>

<body>

<div class="container mt-4">

    <!-- Punch Card -->
    <div class="row justify-content-center">
        <div class="col-md-5">
            <div class="card shadow p-4">
                <h3 class="text-center mb-3">Attendance Punch</h3>

                <p class="text-center" id="date"></p>
                <p class="text-center time" id="clock"></p>

                <div class="d-grid gap-2 mt-3">
                    <button class="btn btn-success" id="inBtn" onclick="punchIn()">Punch IN</button>
                    <button class="btn btn-danger" id="outBtn" onclick="punchOut()" disabled>Punch OUT</button>
                </div>

                <hr>

                <p><strong>In Time:</strong> <span id="inTime">--</span></p>
                <p><strong>Out Time:</strong> <span id="outTime">--</span></p>
            </div>
        </div>
    </div>

    <!-- Attendance Table -->
    <div class="row mt-5">
        <div class="col-md-12">
            <div class="card shadow p-3">
                <div class="d-flex justify-content-between">
                    <h4>Attendance Records</h4>
                    <button class="btn btn-primary btn-sm" onclick="downloadExcel()">Download Excel</button>
                </div>

                <div class="table-responsive mt-3">
                    <table class="table table-bordered table-striped">
                        <thead class="table-dark">
                            <tr>
                                <th>Date</th>
                                <th>In Time</th>
                                <th>Out Time</th>
                            </tr>
                        </thead>
                        <tbody id="attendanceTable">
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

</div>

<script>
    const dateEl = document.getElementById("date");
    const clockEl = document.getElementById("clock");
    const today = new Date().toDateString();

    dateEl.innerText = today;

    function updateClock() {
        clockEl.innerText = new Date().toLocaleTimeString();
    }
    setInterval(updateClock, 1000);

    let attendanceData = JSON.parse(localStorage.getItem("attendance")) || [];

    function punchIn() {
        const inTime = new Date().toLocaleTimeString();

        const record = {
            date: today,
            inTime: inTime,
            outTime: ""
        };

        attendanceData.push(record);
        localStorage.setItem("attendance", JSON.stringify(attendanceData));

        document.getElementById("inTime").innerText = inTime;
        document.getElementById("inBtn").disabled = true;
        document.getElementById("outBtn").disabled = false;

        loadTable();
    }

    function punchOut() {
        const outTime = new Date().toLocaleTimeString();

        attendanceData[attendanceData.length - 1].outTime = outTime;
        localStorage.setItem("attendance", JSON.stringify(attendanceData));

        document.getElementById("outTime").innerText = outTime;
        document.getElementById("outBtn").disabled = true;

        loadTable();
    }

    function loadTable() {
        const table = document.getElementById("attendanceTable");
        table.innerHTML = "";

        attendanceData.forEach(record => {
            const row = `
                <tr>
                    <td>${record.date}</td>
                    <td>${record.inTime}</td>
                    <td>${record.outTime || "-"}</td>
                </tr>
            `;
            table.innerHTML += row;
        });
    }

    function downloadExcel() {
        let csv = "Date,In Time,Out Time\n";

        attendanceData.forEach(record => {
            csv += `${record.date},${record.inTime},${record.outTime}\n`;
        });

        const blob = new Blob([csv], { type: "text/csv" });
        const url = window.URL.createObjectURL(blob);

        const a = document.createElement("a");
        a.href = url;
        a.download = "attendance.csv";
        a.click();

        window.URL.revokeObjectURL(url);
    }

    loadTable();
</script>

</body>
</html>
