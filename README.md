<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Student Grade Calculator</title>

<style>
body{
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#4facfe,#00f2fe);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.container{
    background:white;
    padding:25px;
    width:320px;
    border-radius:10px;
    box-shadow:0 0 15px rgba(0,0,0,0.2);
    text-align:center;
}

h2{
    margin-bottom:15px;
}

input{
    width:90%;
    padding:8px;
    margin:6px 0;
    border-radius:5px;
    border:1px solid #ccc;
}

button{
    margin-top:10px;
    padding:10px 20px;
    border:none;
    background:#007bff;
    color:white;
    border-radius:5px;
    cursor:pointer;
    font-size:15px;
}

button:hover{
    background:#0056b3;
}

#result{
    margin-top:15px;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">

<h2>Student Grade Calculator</h2>

<input type="number" id="s1" placeholder="Subject 1 Marks">
<input type="number" id="s2" placeholder="Subject 2 Marks">
<input type="number" id="s3" placeholder="Subject 3 Marks">
<input type="number" id="s4" placeholder="Subject 4 Marks">
<input type="number" id="s5" placeholder="Subject 5 Marks">

<button onclick="calculateGrade()">Calculate</button>

<div id="result"></div>

</div>

<script>

function calculateGrade(){

let s1 = Number(document.getElementById("s1").value);
let s2 = Number(document.getElementById("s2").value);
let s3 = Number(document.getElementById("s3").value);
let s4 = Number(document.getElementById("s4").value);
let s5 = Number(document.getElementById("s5").value);

let total = s1+s2+s3+s4+s5;
let average = total/5;

let grade;

if(average >= 90){
    grade = "A";
}
else if(average >= 75){
    grade = "B";
}
else if(average >= 60){
    grade = "C";
}
else if(average >= 40){
    grade = "D";
}
else{
    grade = "Fail";
}

document.getElementById("result").innerHTML =
"Total Marks: " + total +
"<br>Average: " + average.toFixed(2) +
"<br>Grade: " + grade;

}

</script>

</body>
</html>
