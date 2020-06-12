# How The Survey Works

- The survey is rendered in nested components. Specifically, index.js  —> Router —> App.js —> MultipartSurvey —> SurveyPage —Survey.
- Each section of the survey contains a chunk of questions. Each question contains information that tells the component how to display it: question type, validation, where to go after input is submitted.
- The text is stored separately from the components and the questions in the `content` folder.
- For all changes, follow the steps in A Non-Developer's Guide to Making Changes.

# Updating Copy

- To update the text of a translation, go to  `src/content/locales` and find the language file you wish to update. Language files have titles that match their [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) codes, like 'en.js' and 'es.js'.
- These files each contain a [javascript object](https://www.w3schools.com/js/js_objects.asp),  or all the text of the site organized into key-value pairs.
- The [camel case](https://en.wikipedia.org/wiki/Camel_case) words to the left of a colon are keys, and to the right  of the colon are values. We **only** edit the values of a key-value pair.
    - Ex: `{ myKey: 'my value' }`
- Javascript is finnicky about the placement of commas and quotation marks. Only edit the text inside the single quotes on the value side of the key-value pair.

# Adding Questions
- To add a question, figure out the most-similarly-formatted question in the survey. For example, if I wanted to add a "do you like ice cream" question, I might choose "living separately," which is a yes/no question:

- Find that question in `src/questions` under the file of the section it falls in. `livingSeparately` is in `src/questions/profile`, which is also where I want to put my new question. 

```export const livingSeparately = (language) => {
  return createQuestion({
    name: 'livingSeparately',
    questionType: questionType.RADIO,
    language,
  });
};
```

- Copy it, change it. Here's my new question:
```export const likesIceCream = (language) => {
  return createQuestion({
    name: 'likesIceCream',
    questionType: questionType.RADIO,
    language,
  });
};
```


- Add the new question to the list of questions at the bottom of the file:

```export const profileQuestions = {
  questions: [
    [role],
    [zipcode],
    [zipcode, placeOfWork],
    [gender],
    [age],
    [ethnicity],
    [householdSize],
    [livingSeparately],
    [likesIceCream],
    [trainedPatientGroup],
    [trainedScopeOfPractice],
    [workingInTrainedScopeOfPractice],
  ],
```

- Add the text to all of the existing translation files in `src/content/locales`. Reference the question you're modeling after to figure out which fields to include.

```
  },
  livingSeparately: {
    name: 'livingSeparately',
    label:
      'Are you currently living separately from your household due to concern for workplace exposure?',
    options: {
      yes: 'Yes',
      no: 'No',
    },
    placeholder: 'Select',
    otherLabel: 'Other',
    required: 'This question is required',
  },
```

```
  },
  likesIceCream: {
    name: 'likesIceCream',
    label:
      'Do you like ice cream?',
    options: {
      yes: 'Yes, I love ice cream!',
      no: 'No, I am lactose intolerant.',
    },
    placeholder: 'Select',
    otherLabel: 'Other',
    required: 'This question is required',
  },
```

```
  likesIceCream: {
    name: 'likesIceCream',
    label:
      '¿Te gusta el helado?',
    options: {
      yes: 'Si',
      no: 'No',
    },
    placeholder: 'Seleccionar',
    otherLabel: 'Otro',
    required: 'Esta pregunta es requerido',
  },
```
- Note: it's important that the keys for the question are the same in all languages. That's how the app finds the right text to display.


# Changing Question Order
- To change the order of questions within a section of the app, simply rearrange the array of questions at the bottom of the file. For example, if I wanted to move `likesIceCream` to be the first question of the profile section, I would just move it to the top of the list here where we added it before:

```export const profileQuestions = {
  questions: [
    [likesIceCream],
    [role],
    [zipcode],
    [zipcode, placeOfWork],
    [gender],
    [age],
    [ethnicity],
    [householdSize],
    [livingSeparately],
    [trainedPatientGroup],
    [trainedScopeOfPractice],
    [workingInTrainedScopeOfPractice],
  ],
```

- If you want to move a question from one section to another, you'll need to move the question function into the other section's file, and then also add it to the question list at the bottom of the file. For example, if I wanted to move ``likesIceCream``` to the health section, I'd move the following into `src/questions/health`:

```export const likesIceCream = (language) => {
  return createQuestion({
    name: 'likesIceCream',
    questionType: questionType.RADIO,
    language,
  });
};
```

And then add it to the question array at the bottom:

```
export const physicalAndPsychologicalHealth = {
  questions: [[physicalSymptoms], [mentalSymptoms], [likesIceCream], [emotionsExperienced]],
  nextPageLogic: (surveyPageFormValues, translations, storage) => {
    return routes.WELL_BEING_SECTION_START;
  },
};
```

- Rearranging the order of the questions will break some integration tests. See the section at the bottom for how to temporarily disable these. 

# Editing Skip Logic
[ADDING]

# Disabling A Test

1) If you make a change that causes one or more tests to fail, it doesn't necessarily mean the app is broken.

2) In the short term, you can find the failing test by looking in the logs. On Github, where it says it failed the check, click the red x, then click "details." Locate which test, in which file, is failing. 

3) Edit the file, and change `it(...` to `it.skip` until a developer can take a look at what's causing the fail.