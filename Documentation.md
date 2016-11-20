# List of keywords
## Click
Clicks an element identified by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter 'What'. See [Web element instructions](#web-element-instructions) for more info.

| Discriminator | What |
| ------------- | ---- |
| Click         | Save |
| Click         | 1st button 'save customer' below 'New Customer'|
| Click         | 4th button from right|

### Additional properties
* Technique - specify technique to use for clicking. See [Web element technique](#web-element-techniques)

## Fill

Fills a text input element (or dropdown) located by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter **What**. The Fill uses smart lookup, which means that unless a more specific query is specified, the Fill will look for inputs near anything with the requested visible text. See [Web element instructions](#web-element-instructions) for more info.

**Text** parameter is the text to be filled into the element.

| Discriminator | What  | Text  |
| ------------- | ----- | ----- |
| Fill          | login | user1 |
| Fill          | input right from login | password |

### Additional properties
* Technique - specify technique to use for clicking. See [Web element technique](#web-element-techniques)


## Clear
## Wait
## IsVisible
## GoToUrl 
# Common Keyword properties
# Web element instructions

The query is interpreted in the following manner:

1st input Password right from Login

will be analysed in the following format

| Whole instruction                  | Order | Subject Type | Subject Name | Direction | Locale | 
| ------                             | ----- | ----         | -------      | --------- | ----   | 
| 1st input Password right from Login| 0     | Input        | Password     | RightFrom | Login  |

Note that none of the parts is mandatory, so the following samples are all valid (if perhaps not all sensible):

| Whole instruction                 | Order | Subject Type | Subject Name | Direction | Locale | 
|---                                | ----- | ----         | -------      | --------- | ----   | 
| button                            | 0     | Button       |   _Anything _| _Anywhere_|        |
| login                             | 0     | _Anything_   |   Login      | _Anywhere_|        |
| 1st                               | 0     | _Anything_   |   Login      | _Anywhere_|        |
| above login                       | 0     | _Anything_   |   _Anything _| Above     | Login  |
| 2th login                         | 1     | _Anything_   |   _Anything _| Above     |        |

| Discriminator | What | Comment | 
| ------------- | ---- | ------- | 
| Click         | Login | Clicks first element with text 'login' |
| Click         | 2. button Login from right| Sorts all buttons with text 'login' by their X position from the rightomost to left, then it clicks on the second one in that order|
| Click         | link 'Home from left' from right| Clicks first link with text 'Home from right' found from the right side of the screen |
| Click         | 24th button 'Delete' below first name | Clicks 24th input containing text 'delete' found anywhere under an element with text 'first name'|
# Highlighting
>TODO
# Extracting text
>TODO
# Web element techniques
>TODO
# Memory variables
>TODO
# Lazy Expressions
>TODO
## Memorized variables
>TODO
## Extracting text
>TODO
## Helpers
>TODO
## SQL
> Note: Not implemented yet.
# Result reports
>TODO



