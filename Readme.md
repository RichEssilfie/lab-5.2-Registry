1. How did event.preventDefault() help in handling form submission?

event.preventDefault() stopped the page from refreshing when the form was submitted. This allowed the validation code to run first so the form could check for errors and show messages before submitting.

2. What is the difference between using HTML5 validation attributes and JavaScript-based validation? Why use both?

HTML5 validation gives basic checks like required fields and email format with very little code. JavaScript validation allows more control, custom rules, and better error messages. Using both makes the form more reliable and user-friendly.

3. How did you use localStorage to save and retrieve the username? What are its limitations?

The username was saved to localStorage after a successful registration and loaded back when the page refreshed. This makes the form easier to use. However, localStorage is not secure, so it should not be used to store sensitive information like passwords.

4. What challenge did you face with real-time validation and how did you solve it?

A challenge was making sure error messages updated correctly as the user typed. This was fixed by using the input event and checking validity each time the user entered data.

5. How did you make sure error messages were user-friendly and shown at the right time?

Error messages were kept short and clear and displayed right below each input field. They only appeared when there was an error and disappeared as soon as the user fixed the input.

