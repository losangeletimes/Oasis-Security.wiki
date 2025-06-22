`<!DOCTYPE html>
<html>
<head>
  <title>AskQst - Oasis Security</title>
</head>
<body>
  <h2>AskQst App – Test Your Computer Science Knowledge</h2>
  <form method="POST">
    <label for="question">Ask your question:</label><br>
    <input type="text" name="question" id="question" required><br><br>

    <label for="answer">Your Answer (Yes/No):</label><br>
    <input type="text" name="answer" id="answer" required><br><br>

    <input type="submit" value="Submit Answer">
  </form>

  {% if response %}
    <h3>{{ response }}</h3>
  {% endif %}
</body>
</html>`
![googleCloudColoredLogo](https://github.com/user-attachments/assets/377e1254-6170-4b48-a135-1e1a3867f041)
![Gemini(1)](https://github.com/user-attachments/assets/e989dfcb-e060-4d02-a984-a2e37a39f283)
