# Task1_thiranex
<!DOCTYPE html>
<html>
<head>
  <title>Password Strength Analyzer</title>
  <style>
    body { font-family: Arial; margin: 30px; }
    input { padding: 8px; width: 250px; }
    #result { margin-top: 10px; font-weight: bold; }
  </style>
</head>
<body>
  <h2>Password Strength Analyzer</h2>
  <input type="password" id="password" placeholder="Enter password">
  <button onclick="checkStrength()">Check</button>
  <div id="result"></div>

  <script>
    function checkStrength() {
      const pwd = document.getElementById("password").value;
      let strength = 0;

      if (pwd.length >= 8) strength++;
      if (/[A-Z]/.test(pwd)) strength++;
      if (/[0-9]/.test(pwd)) strength++;
      if (/[^A-Za-z0-9]/.test(pwd)) strength++;

      const result = document.getElementById("result");
      if (strength <= 1) result.innerText = "Weak ❌";
      else if (strength === 2) result.innerText = "Medium ⚠️";
      else result.innerText = "Strong ✅";
    }
  </script>
</body>
</html>
