# How The Survey Works

- The survey is rendered in nested components. Specifically, index.js  —> Router —> App.js —> MultipartSurvey —> SurveyPage —Survey.
- Each section of the survey contains a chunk of questions. Each question contains information that tells the component how to display it: question type, validation, where to go after input is submitted.
- The text is stored separately from the components and the questions in the `content` folder.