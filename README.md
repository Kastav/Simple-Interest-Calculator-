<html>
<head>
  <title>Simple Interest</title>
</head>
<body>

<h2>Simple Interest Calculator</h2>

<input type="number" id="p" placeholder="Principal">
<input type="number" id="r" placeholder="Rate">
<input type="number" id="t" placeholder="Time"> 

<button onclick="calc()">Calculate</button>

<p id="res"></p>

<script>
function calc(){
  let p = document.getElementById("p").value;
  let r = document.getElementById("r").value;
  let t = document.getElementById("t").value;

  let si = (p*r*t)/100;

  document.getElementById("res").innerText = "SI: " + si;
}
</script>

</body>
</html>
