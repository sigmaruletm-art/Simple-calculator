<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 60px;
            background-color: #f2f2f2;
        }

        .calculator {
            background: white;
            padding: 25px;
            display: inline-block;
            border-radius: 10px;
            box-shadow: 0px 0px 10px gray;
        }

        input {
            padding: 10px;
            margin: 8px;
            width: 120px;
            font-size: 16px;
        }

        button {
            padding: 10px 15px;
            margin: 5px;
            font-size: 18px;
            cursor: pointer;
        }

        h2 {
            color: #333;
        }
    </style>
</head>

<body>

    <div class="calculator">
        <h1>Simple Calculator</h1>

        <form method="POST">

            <input type="number" step="any" name="num1" placeholder="First Number" required>

            <input type="number" step="any" name="num2" placeholder="Second Number" required>

            <br><br>

            <button type="submit" name="operation" value="add">+</button>

            <button type="submit" name="operation" value="subtract">−</button>

            <button type="submit" name="operation" value="multiply">×</button>

            <button type="submit" name="operation" value="divide">÷</button>

        </form>

        <h2>Result: {{ result }}</h2>
    </div>
    <script>
let display = document.getElementById("display");

function append(value) {
    display.value += value;
}

function clearDisplay() {
    display.value = "";
}

function calculate() {
    try {
        display.value = eval(display.value);
    } catch {
        display.value = "Error";
    }
}
</script>

</body>
</html>
