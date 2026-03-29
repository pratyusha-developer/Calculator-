# Calculator-
My first project 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Calculator</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #222;
      font-family: Arial;
    }

    .calculator {
      background: #333;
      padding: 20px;
      border-radius: 10px;
    }

    #display {
      width: 100%;
      height: 50px;
      margin-bottom: 10px;
      font-size: 20px;
      text-align: right;
      padding: 10px;
      border: none;
      outline: none;
    }

    button {
      width: 60px;
      height: 60px;
      margin: 5px;
      font-size: 18px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .btn {
      background: #555;
      color: white;
    }

    .operator {
      background: orange;
      color: white;
    }

    .equal {
      background: green;
      color: white;
      width: 130px;
    }

    .clear {
      background: red;
      color: white;
    }
  </style>
</head>
<body>

<div class="calculator">
  <input type="text" id="display" disabled>

  <div>
    <button class="btn" onclick="appendValue('7')">7</button>
    <button class="btn" onclick="appendValue('8')">8</button>
    <button class="btn" onclick="appendValue('9')">9</button>
    <button class="operator" onclick="appendValue('/')">/</button>
  </div>

  <div>
    <button class="btn" onclick="appendValue('4')">4</button>
    <button class="btn" onclick="appendValue('5')">5</button>
    <button class="btn" onclick="appendValue('6')">6</button>
    <button class="operator" onclick="appendValue('*')">*</button>
  </div>

  <div>
    <button class="btn" onclick="appendValue('1')">1</button>
    <button class="btn" onclick="appendValue('2')">2</button>
    <button class="btn" onclick="appendValue('3')">3</button>
    <button class="operator" onclick="appendValue('-')">-</button>
  </div>

  <div>
    <button class="btn" onclick="appendValue('0')">0</button>
    <button class="btn" onclick="appendValue('.')">.</button>
    <button class="clear" onclick="clearDisplay()">C</button>
    <button class="operator" onclick="appendValue('+')">+</button>
  </div>

  <div>
    <button class="equal" onclick="calculate()">=</button>
  </div>
</div>

<script>
  function appendValue(value) {
    document.getElementById("display").value += value;
  }

  function clearDisplay() {
    document.getElementById("display").value = "";
  }

  function calculate() {
    try {
      document.getElementById("display").value =
        eval(document.getElementById("display").value);
    } catch {
      alert("Invalid Expression");
    }
  }
</script>

</body>
</html>
