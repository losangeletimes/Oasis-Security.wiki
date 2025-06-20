Welcome to the Oasis-Security wiki!

<!DOCTYPE html>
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
</html>