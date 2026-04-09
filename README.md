<!DOCTYPE html>
<html>
<head>
    <title>Healthcare Prediction System</title>
    <style>
        body {
            font-family: Arial;
            background: url('https://img.freepik.com/free-photo/medical-banner-with-doctor-holding-stethoscope_23-2149611191.jpg');
            background-size: cover;
            color: white;
            text-align: center;
        }

        .container {
            background: rgba(0,0,0,0.7);
            padding: 20px;
            margin: 50px auto;
            width: 400px;
            border-radius: 10px;
        }

        input {
            width: 90%;
            padding: 10px;
            margin: 10px;
            border-radius: 5px;
            border: none;
        }

        button {
            padding: 10px 20px;
            background: green;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        #result {
            margin-top: 20px;
            text-align: left;
        }
    </style>
</head>

<body>

<div class="container">
    <h2>🏥 Healthcare Prediction System</h2>

    <input type="number" id="sugar" placeholder="Blood Sugar(70 – 100 mg/dL)"><br>
    <input type="number" id="chol" placeholder="Cholesterol(< 200 mg/dL)"><br>
    <input type="number" id="hb" placeholder="Hemoglobin(13 – 17 g/dL(M),12 – 15 g/dL(F))"><br>
    <input type="number" id="wbc" placeholder="WBC Count(4,000 – 11,000 cells/µL)"><br>

    <button onclick="predict()">Predict</button>

    <div id="result"></div>
</div>

<script>
function predict() {
    let sugar = document.getElementById("sugar").value;
    let chol = document.getElementById("chol").value;
    let hb = document.getElementById("hb").value;
    let wbc = document.getElementById("wbc").value;

    let result = "<h3>--- Health Report ---</h3>";
    let risk = false;

    if (sugar > 126) {
        risk = true;
        result += "⚠️ Diabetes Risk (Blood Sugar > 126 mg/dL)<br>Reason: High sugar<br>Advice: Reduce sugar intake, Do exercise<br><br>";
    }

    if (chol > 200) {
        risk = true;
        result += "⚠️ Heart Risk (Cholesterol > 240 mg/dL)<br>Reason: High cholesterol<br>Advice: Avoid oily food like French fries,Fried chicken,Samosa <br><br>";
    }

    if (hb < 12) {
        risk = true;
        result += "⚠️ Anemia (Hemoglobin < 12 g/dL)<br>Reason: Low hemoglobin<br>Advice: Eat iron-rich food like Spinach, Dates, Red meat<br><br>";
    }

    if (wbc > 11000) {
        risk = true;
        result += "⚠️ Infection (WBC Count > 11,000 cells/µL)<br>Reason: High WBC<br>Advice: Rest & Consult Doctor<br><br>";
    }

    if (!risk) {
        result += "✅ You are Healthy 👍<br><br>";
    }

    // AI Assistant
    result += "<h3>🤖 AI Assistant</h3>";
    result += "Based on your health data, maintain a balanced diet, regular exercise, and consult a doctor if symptoms persist.";

    document.getElementById("result").innerHTML = result;
}
</script>

</body>
</html>
