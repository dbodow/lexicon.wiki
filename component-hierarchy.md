# Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * `SessionButtonsContainer` > `SessionButtons`
* State: `session`
**Note:** All other components are rendered inside of `MainPage`

## Session / Sign Up Form
* `SessionFormContainer` and `SignUpFormContainer`
  * `SessionForm` and `SignUpForm`
* Route: `/#/login` and `/#/signup`
* State: `errors.login` and `errors.signup`

## Quizzes
* c.f. https://www.vocabulary.com/play/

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
c.f. https://www.vocabulary.com/dictionary/  
n.b. real-time search results outside of the user's lists will not be possible while using rate-limited external apis; real-time search results will only show user's list words and then suggest a broader search if empty

### Word Search
* `WordSearchContainer
  * `WordSearchContent`
    * `WordSearchResultIndex`
      * `WordSearchResultIndexItem`
    * `WordDefinitionsIndex`
      * `WordDefinitionsIndexItem`
* Routes: `#/lookup`, `#/lookup/:word`
* State: `words`, `ui`

## Lists
c.f. https://www.vocabulary.com/lists/

### Lists Index
* `ListIndexContainer`
  * `ListIndex`
    * `ListIndexItem`
* Routes: `#/lists`
* State: `lists`, `ui`

### List Search (not real-time; get request on form submission)
* `ListSearchBar`
* Routes: `#/lists/:list_id` (component on show page)
* State: `lists`, `words[:id]`, `ui`

### List Show
* `ListShowContainer`
  * `ListShowWordIndex`
    *`ListShowWordIndexItem`
* Routes: `#/lists/:list_id`
* State: `lists`, `words[:id]`, `ui`

### New List Form 
**Enter Words Phase**
* `NewListFormContainer`
  * `NewListForm`
* Routes: `#/lists/new`
* State: `ui`

**Select Words Phase**
* `WordSelectionIndexContainer`
  * `WordSelectionIndex`
    * `WordSelectionIndexItem`
* Routes: `#/lists/new/confirm`
* State: `ui`, `words`