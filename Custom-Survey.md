# How The Survey Works

- The survey is rendered in nested components. Specifically, index.js —> Router —> App.js —> MultipartSurvey —> SurveyPage —Survey.
- Each section of the survey contains a chunk of questions. Each question contains information that tells the component how to display it: question type, validation, where to go after input is submitted.
- The text is stored separately from the components and the questions in the `content` folder.

# Updating Copy

To update the text of a translation, use the flow in A Non-Developer's Guide to Making Changes.

1. Find the language file in `src/content/locales`. Language files are javascript and their titles align to [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) codes, e.g. 'en.js' and 'es.js'.
    - These files each contain a [javascript object](https://www.w3schools.com/js/js_objects.asp), or all the text of the site organized into key-value pairs.
    - The [camel case](https://en.wikipedia.org/wiki/Camel_case) words to the left of a colon are keys, and to the right of the colon are values.
2. Edit the text inside the single quotes on the value side of the key-value pair. Javascript is finnicky about the placement of spaces, new lines, commas and quotation marks, so only edit inside the quotation marks. 
    - Example Before: `{ myKey: 'my value' }`
    - Example After: `{ myKey: 'My New And Improved Edited Value!!! :)' }`

# Adding a New Language

To add a new language file, use the flow in "A Non-Developer's Guide to Making Changes".

1. Add the language file to the `src/questions/locales`  folder with a title that matches the two-letter [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) codes. For Tagalog, the title would be `tl.js`.
2. Update `index.js` in the same folder. Import the file at the top, and then add it to the list. To add Tagalog it would look like this:

```jsx
import en from './en.js';
import es from './es.js';
import tl from './tl.js';

export const contextData = {
  en,
  es,
	tl,
};
```

When you push these changes, Github will run some checks to make sure the language file isn't missing any translated fields.

When the tests run, they will also make sure all the characters in your translation file pass our `safeTextValidation`. Our survey currently accepts some accented Latin characters. If you need to add a language with a different character set ask a developer to update the regex in `safeTextValidation`.

To add a link to your new language on the home page of the app, go to `src/UI/LanguageChanger` and add a button. For Tagalog, that would look like this:

```jsx
import React from 'react';
import './LanguageChanger.scss';

const LanguageChanger = ({ currentLanguage, handleLanguageChange }) => {
  return (
    <div className="language-changer--container">
      <button
        className={`language-btn ${
          currentLanguage === 'en' ? 'language-btn--active' : ''
        }`}
        onClick={() => handleLanguageChange('en')}
      >
        English
      </button>
      |
      <button
        className={`language-btn ${
          currentLanguage === 'es' ? 'language-btn--active' : ''
        }`}
        onClick={() => handleLanguageChange('es')}
      >
        Spanish
      </button>
      |
      <button
        className={`language-btn ${
          currentLanguage === 'tl' ? 'language-btn--active' : ''
        }`}
        onClick={() => handleLanguageChange('tl')}
      >
        Tagalog
      </button>
    </div>
  );
};

export default LanguageChanger;
```

# Adding Questions

To add a question, ask a developer to help. Here are the steps:

- Add the copy for the question to each translation file in `src/content/locales`
- Add the question to the appropriate section in `src/questions`
- Add the `questionId` to the array of questions being generated at the bottom of that section's file
- Run the tests and update any affected tests, for example, integration tests that expect a specific question order
- Update the schema on AWS in Kinesis Firehose to expect the new survey response fields that the question generates. You can see a full formatted survey response by adding `console.log(readyForSurveyFirehoseData)` to `handleFinalFormSubmission` in `App.js`

# Changing Question Order

To add a question, ask a developer to help. Here are the steps:

1. To change question order within a section, just rearrange the array at the bottom of the section's file in `src/content/questions`
2. To move a question to a different section, move the function generating the question to the other section file, and add the questionId to the array of questions at the bottom of the file.
3. Run the tests and update them accordingly. The integration tests take the entire survey, so it will definitely break those. The numbers at the end of the slugs also aren't hardcoded, so some individual question tests will need to be updated to point to the right question again. 

# Editing Skip Logic

To add a question, ask a developer to help. Here's a guide:

- Each section of the survey has its own `nextPageLogic`, which lives in the section files in `src/content/questions`.
- To adjust the logic of a single question, move it to its own section. The order of the question sections is set in `src/content/questions/index`.

# Disabling A Test

1. If you make a change that causes one or more tests to fail, that doesn't necessarily mean the app is broken.
2. In the short term, you can find the failing test by looking in the logs. On Github, where it says it failed the check, click the red x, then click "details." Locate which test, in which file, is failing.
3. Edit the file, and change `it(...` to `it.skip` until a developer can take a look at what's causing the fail.