<!DOCTYPE html>
<html>
<head>
  <title>Gift Battle</title>
</head>
<body>
  <h1>Gift Battle</h1>
  <button id="openCaseBtn">Open Case</button>
  <p id="result"></p>

  <script>
    const items = [
      {name: "Common", chance: 70},
      {name: "Rare", chance: 20},
      {name: "Epic", chance: 9},
      {name: "Legendary", chance: 1}
    ];

    document.getElementById("openCaseBtn").onclick = function() {
      let roll = Math.random() * 100;
      let cumulative = 0;
      for (let item of items) {
        cumulative += item.chance;
        if (roll <= cumulative) {
          document.getElementById("result").innerText = "You got: " + item.name;
          break;
        }
      }
    }
  </script>
</body>
</html>
