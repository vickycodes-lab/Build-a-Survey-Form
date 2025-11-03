# Build-a-Survey-Form
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Survey Form</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>

  <h1 id="title">Customer Feedback Survey</h1>
  <p id="description">Please help us improve by filling out this quick survey.</p>

  <form id="survey-form">

    <label id="name-label" for="name">Name:</label>
    <input id="name" type="text" name="name" placeholder="Enter your name" required />

    <label id="email-label" for="email">Email:</label>
    <input id="email" type="email" name="email" placeholder="Enter your email" required />

    <label id="number-label" for="number">Age:</label>
    <input id="number" type="number" name="age" min="10" max="120" placeholder="Enter your age" required />

    <label for="dropdown">How did you hear about us?</label>
    <select id="dropdown" name="referrer" required>
      <option value="" disabled selected>(Select one)</option>
      <option value="friends">Friends or Family</option>
      <option value="social">Social Media</option>
      <option value="ads">Advertisements</option>
      <option value="other">Other</option>
    </select>

    <fieldset>
      <legend>Would you recommend us?</legend>
      <label>
        <input type="radio" name="recommend" value="definitely" required />
        Definitely
      </label>
      <label>
        <input type="radio" name="recommend" value="maybe" />
        Maybe
      </label>
      <label>
        <input type="radio" name="recommend" value="not-sure" />
        Not Sure
      </label>
    </fieldset>

    <fieldset>
      <legend>What features do you use? (Check all that apply)</legend>
      <label><input type="checkbox" name="features" value="chat" /> Chat</label>
      <label><input type="checkbox" name="features" value="video" /> Video Calls</label>
      <label><input type="checkbox" name="features" value="files" /> File Sharing</label>
      <label><input type="checkbox" name="features" value="other" /> Other</label>
    </fieldset>

    <label for="comments">Additional Comments:</label>
    <textarea id="comments" name="comments" rows="4" placeholder="Your thoughts..."></textarea>

    <button type="submit" id="submit">Submit</button>

  </form>

</body>
</html>
