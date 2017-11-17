### Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * Components:
    * `SessionButtonsContainer` > `SessionButtons`
      * State: `session`
**Note:** All other components are rendered inside of `MainPage`

## Session / Sign Up Form
* `SessionFormContainer` and `SignUpFormContainer`
  * Components:
    * `SessionForm` and `SignUpForm`
* Route: `/#/login` and `/#/signup`
* State: `errors.login` and `errors.signup`

## Quizzes
* c.f. (https://www.vocabulary.com/play/)

### Quiz Question Phase

* `QuizContainer`
  * `QuizQuestion`
    * `ResponseBankIndex`
      * `ResponseBankIndexItem`
  * `QuizAnswer`
* Route: `/#/quiz`
* State: `quiz`, `words[:id]`, `ui` 

### Quiz Results Phase
* `QuizWordContainer`
  * `QuizWordIndex
    * `QuizWordIndexItem
* Route: `/#/quiz`
* State: `quiz`, `words[id]`, `ui`

## Words

### Word Search (real-time search also functions as word show; the page content is populated during search)
* `WordSearchContainer
  * `WordSearchContent`
    * `WordSearchResultIndex`
      * `WordSearchResultIndexItem`
    * `WordDefinitionsIndex`
      * `WordDefinitionsIndexItem`
* Routes: `#/lookup`, `#/lookup/:word`
* 

## Lists

### List Search (not real-time; get request on form submission)



### New List Form

## List Show