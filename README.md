🗣️ Text-to-Speech Converter

🚀 Project Overview

This is a simple, browser-based Text-to-Speech (TTS) Converter application. It allows users to type or paste text into a dedicated area and have it read aloud using the device's built-in speech synthesis capabilities. The application also provides a selection of available voices (languages/accents) to customize the output.

It serves as a clean, functional demonstration of using the Web Speech API (`SpeechSynthesisUtterance`) with pure HTML, CSS, and Vanilla JavaScript.

 ✨ Key Features

Text Input: A large text area for typing or pasting content.
Voice Selection:Automatically detects and populates a dropdown with all available system voices (languages and accents).
  Speech Output: Converts the entered text into audible speech upon clicking the "Listen" button.
  Responsive Design: Uses a simple layout suitable for various screen sizes.
  Themed Styling: Features a clean, appealing gradient background with a prominent, well-styled input area.

 🛠️ Technology Stack

| Category | Technologies Used 
| Markup   | HTML5 
| Styling  | CSS3 (with linear gradients) 
| Logic    | Vanilla JavaScript (Web Speech API) 

 ⚙️ How to Run Locally

This is a static web application and requires no server or complex setup.

1. Save the Files:*Ensure you have the following three files saved in the same folder:
   `index.html`
   `style.css`
    `index.js`
2.  Open in Browser: Simply double-click the `index.html` file. It will open in your default web browser (like Chrome, Firefox, or Edge).
3.  Start Converting:
      * Type or paste text into the large text area.
      * Select your preferred voice from the dropdown menu.
      * Click the **Listen** button to hear the output\!

💡 Code Highlights (JavaScript)

The core functionality is achieved using the browser's native `SpeechSynthesisUtterance` interface:

```javascript
let speech = new SpeechSynthesisUtterance();

// 1. Get available voices and populate the select dropdown
window.speechSynthesis.onvoiceschanged = () => {
    // ... logic to populate select element ...
};

// 2. Set the text and speak when the button is clicked
document.querySelector("button").addEventListener("click", () => {
    speech.text = document.querySelector("textarea").value;
    window.speechSynthesis.speak(speech);
});
```

🖼️ Preview
✍️ Author

  Sheikh Shahnaz
 
