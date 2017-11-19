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
* `SessionFormContainer` and `SignUpFormContainer` (provides ajax request dispatch for user/session creation)
  * `SessionForm` and `SignUpForm`
* Route: `/#/login` and `/#/signup`
* State: `errors.login` and `errors.signup`

## Words
c.f. https://www.vocabulary.com/dictionary/  
n.b. real-time search results outside of the user's lists will not be possible while using rate-limited external apis; real-time search results will only show user's list words and then suggest a broader search if empty

### Word Search / Word Show (same page)
* `WordSearchContainer` (provides `words` state and ajax request dispatch for word search)
  * `WordSearchContent`
    * `WordSearchResultIndex`
      * `WordSearchResultIndexItem`
    * `WordDefinitionsIndex`
      * `WordDefinitionsIndexItem`
* Routes: `#/lookup`, `#/lookup/:word`
* State: `words`, `ui`

## Lists
c.f. https://www.vocabulary.com/lists/

### Lists Index / Search
* `ListSearchContainer` (provides `lists` state)
  * `ListSearchBar
  * `ListIndex`
    * `ListIndexItem`
* Routes: `#/lists`
* State: `lists`, `ui`

### List Show
* `ListShowContainer` (provides `lists` and `words` state)
  * ListShow
    * `ListShowWordIndex`
      * `ListShowWordIndexItem`
* Routes: `#/lists/:list_id`
* State: `lists`, `words[:id]`, `ui`

### New List Form 
**Enter Words Phase**
* `NewListFormContainer` (provides ajax request dispatch for list word lookup)
  * `NewListForm`
* Routes: `#/lists/new`
* State: `ui`

**Select Words Phase**
* `CreateListFormContainer` (provides ajax request dispatch for list creation and `words` state)
  * `CreateListForm`
    * `WordSelectionIndex`
      * `WordSelectionIndexItem`
* Routes: `#/lists/new/confirm`
* State: `ui`, `words`

## Quizzes
* c.f. https://www.vocabulary.com/play/

### Question Phase

* `QuizQuestionContainer` (Provides `quiz` & `words` state and ajax request dispatch for word mastery/points updating)
  * `QuizQuestion`
    * `ResponseBankIndex`
      * `ResponseBankIndexItem`
* Route: `/#/quiz`
* State: `quiz`, `words[:id]`, `ui` 

### Results Phase
* `QuizResultContainer`
  * `QuizResult`
    * `QuizWordIndex`
      * `QuizWordIndexItem`
* Route: `/#/quiz`
* State: `quiz`, `words[id]`, `ui`

## User Progrss
* `ProgressReportContainer` (provides `words` and `lists` state)
  * `ProgressReport`
    * `ListProgressIndex`
      * `ListProgrssIndexItem`
    * `TroubleWordIndex`
      * `TroubleWordIndexItem`
    * `MasteredWordIndex`
      * `MasteredWordIndexItem`