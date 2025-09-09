<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Structured HTML Form</title>
</head>
<body>
  <main>
    <h1>Application Form</h1>
    <p>Please complete all required fields marked with *</p>

    <form action="/submit" method="POST">

      <!-- Personal Information -->
      <fieldset>
        <legend>Personal Information</legend>

        <label for="full-name">Full Name *</label>
        <input type="text" id="full-name" name="full_name" required>

        <label for="email">Email Address *</label>
        <input type="email" id="email" name="email" required>

        <label for="dob">Date of Birth *</label>
        <input type="date" id="dob" name="dob" required>
      </fieldset>

      <!-- Contact Details -->
      <fieldset>
        <legend>Contact Details</legend>

        <label for="phone">Phone Number *</label>
        <input type="tel" id="phone" name="phone" required>

        <label for="address">Home Address *</label>
        <textarea id="address" name="address" rows="3" required></textarea>
      </fieldset>

      <!-- Account Setup -->
      <fieldset>
        <legend>Account Setup</legend>

        <label for="username">Username *</label>
        <input type="text" id="username" name="username" required>

        <label for="password">Password *</label>
        <input type="password" id="password" name="password" required>

        <label for="confirm-password">Confirm Password *</label>
        <input type="password" id="confirm-password" name="confirm_password" required>
      </fieldset>

      <!-- Preferences -->
      <fieldset>
        <legend>Preferences</legend>

        <p>Gender *</p>
        <label><input type="radio" name="gender" value="male" required> Male</label>
        <label><input type="radio" name="gender" value="female"> Female</label>
        <label><input type="radio" name="gender" value="other"> Other</label>

        <label for="newsletter">
          <input type="checkbox" id="newsletter" name="newsletter">
          Subscribe to Newsletter
        </label>
      </fieldset>

      <!-- Submission -->
      <button type="submit">Submit Application</button>
      <button type="reset">Reset Form</button>
    </form>
  </main>
</body>
</html>