![MD. DIDARUL ISLAM DHRUBO](https://res.cloudinary.com/dmjzfncfi/image/upload/v1796705021/zvyoej0ksrwmmk7dlzo0.png)
# MD. DIDARUL ISLAM DHRUBO 
## 💻 About Me: 
### - 🎓 Computer Science & Technology (CST) <br>- 🏫 Sherpur Polytechnic Institute <br> - 🌐 Web Developer <br> - 📱 Android App Developer
### - HTML, CSS & JavaScript<br>- Complete Android App Development<br>- E-commerce Website Development
## 🌐 Socials:
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/https://www.facebook.com/share/1DH6KD9SNy/) [![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://youtube.com/@https://youtube.com/@apps_create?si=8fxwPc-mzEOy5E6t) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:didarul.islam.78645@gmail.com) 
## 💻 Tech Stack:
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) 
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

## 🌱 Always learning new technologies and building creative projects.
## 💡 Turning ideas into reality through code!

## 📊 GitHub Stats:

## My Project:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Digital Calculator</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #101827;
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.calculator {
  width: 310px;
  background: #1e293b;
  padding: 20px;
  border-radius: 20px;
  box-shadow: 0 10px 30px #0008;
}

h2 {
  color: white;
  text-align: center;
  margin-bottom: 15px;
}

#display {
  width: 100%;
  height: 65px;
  background: #0f172a;
  border: none;
  border-radius: 10px;
  color: white;
  text-align: right;
  padding: 10px;
  font-size: 28px;
  margin-bottom: 15px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 9px;
}

button {
  height: 55px;
  border: none;
  border-radius: 10px;
  background: #334155;
  color: white;
  font-size: 20px;
  cursor: pointer;
}

button:active {
  transform: scale(0.94);
}

.operator {
  background: #2563eb;
}

.clear {
  background: #dc2626;
}

.equal {
  background: #16a34a;
  grid-column: span 2;
}
</style>
</head>

<body>

<div class="calculator">
  <h2>Digital Calculator</h2>

  <input id="display" readonly value="0">

  <div class="buttons">
    <button class="clear" onclick="clearDisplay()">AC</button>
    <button onclick="deleteLast()">DEL</button>
    <button onclick="add('%')">%</button>
    <button class="operator" onclick="add('/')">÷</button>

    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button class="operator" onclick="add('*')">×</button>

    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button class="operator" onclick="add('-')">−</button>

    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button class="operator" onclick="add('+')">+</button>

    <button onclick="add('0')">0</button>
    <button onclick="add('.')">.</button>
    <button class="equal" onclick="calculate()">=</button>
  </div>
</div>

<script>
const display = document.getElementById("display");

function add(value) {
  if (display.value === "Error") display.value = "0";
  if (display.value === "0") display.value = "";
  display.value += value;
}

function clearDisplay() {
  display.value = "0";
}

function deleteLast() {
  display.value = display.value.slice(0, -1) || "0";
}

function calculate() {
  try {
    const expression = display.value;

    if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
      throw new Error();
    }

    const result = Function('"use strict"; return (' + expression + ')')();

    display.value = Number.isFinite(result)
      ? String(Number(result.toFixed(10)))
      : "Error";

  } catch {
    display.value = "Error";
  }
}
</script>

</body>
</html>
