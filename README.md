# Ex.06 Design of a Standard Calculator
## Date:18-12-2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
calculator html&script
<html>
    <head>
        <title>Calculator</title>
        <link rel="stylesheet"  href="calc.css">
    </head>
   <body>
    <center><h1>Calculator</h1></center>
    <center><h2>SANTHOSH K (26016599)</h2></center>
    <div class="container">
    <input type="text" id="t1" disabled>
    <br><br>
    <button class="ac" onclick="AC()">AC</button>
    <button onclick="AppendNumber('1')">1</button>
    <button onclick="AppendNumber('2')">2</button>
    <button onclick="AppendOperator('/')">/</button>
    <br><br>
    <button onclick="AppendNumber('3')">3</button>
    <button onclick="AppendNumber('4')">4</button>
    <button onclick="AppendNumber('5')">5</button>
    <button onclick="AppendOperator('*')">*</button>
    <br><br>
    <button onclick="AppendNumber('6')">6</button>
    <button onclick="AppendNumber('7')">7</button>
    <button onclick="AppendNumber('8')">8</button>
    <button onclick="AppendOperator('-')">-</button>
    <br><br>
    <button onclick="AppendNumber('9')">9</button>
    <button onclick="AppendNumber('0')">0</button>
    <button onclick="Calculate()">=</button>
    <button onclick="AppendOperator('+')">+</button>
    </div>
    <script>
        function AppendNumber(num)
        {
            document.getElementById("t1").value+=num;
        }
        function AppendOperator(op)
        {
            document.getElementById("t1").value+=op;
        }
        function AC()
        {
                document.getElementById("t1").value=""
        }
        function Calculate()
        {
            document.getElementById("t1").value=eval(document.getElementById("t1").value);
        }
    </script>
   </body> 
</html>

calculator css
body {
    background-color: lightblue;
    margin: 0;
    padding: 0;
    text-align: center;
}
h1 {
    color: black;
    font-size: 40px;
    margin-top: 40px;
    margin-bottom: 25px;
}
.container {
    background-color: darkblue;
    width: 300px;
    margin: 20px auto;
    padding: 25px 15px;
    border-radius: 15px;
}
#t1 {
    width: 250px;
    height: 45px;
    margin-bottom: 20px;
    padding: 5px;
    font-size: 24px;
    text-align: right;
    border-radius: 8px;
    background-color: lightgray;
    color: violet;
}
button {
    width: 55px;
    height: 48px;
    margin: 5px;
    font-size: 20px;
    font-weight: bold;
    color: white;
    background-color: skyblue;  
}

```

## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
