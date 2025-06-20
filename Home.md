Welcome to the Oasis-Security wiki!

`<form>
  <label for="userQuestion">Ask your question:</label>
  <input type="text" id="userQuestion" name="userQuestion">
</form>
`
`<!DOCTYPE html>
<html>
<head><title>AskQst</title></head>
<body>
    <h2>AskQst App - Test Your CS Knowledge</h2>
    <form method="POST">
        <label>Question:</label><br>
        <input type="text" name="question" required><br><br>
        <label>Your Answer (Yes/No):</label><br>
        <input type="text" name="answer" required><br><br>
        <input type="submit" value="Submit Answer">
    </form>
    <h3>{{ response }}</h3>
</body>
</html>`