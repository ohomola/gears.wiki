# Table of contents
1. [Web browser keywords](#web-browser-keywords)
2. [Web browser instructions](#web-browser-instructions)
3. [Memory variables](#memory-variables)
4. [Lazy Expressions](#lazy-expressions)
5. [Result reports](#result-reports)


# Web browser keywords

All pre-built keywords are based on a principle of black-boxing. The scenario thus should be independent on any internal structure of the application under-test. The same keyword which works on javascript framework-driven websites should also work on legacy web-sites. 

Here follows the list of existing keywords and their sample use:

## Click

Clicks an element identified by a visible text on the screen. It accepts a What as a mandatory parameter, which is the text it should look for. It only clicks on exact text matches (case insensitive). If there is no readable text visible (i.e. icon button) you can provide any unique attribute value of the HTML element (e.g. id) as the What parameter. Click will scan all attribute values, so you do not have to provide the attribute's name, just the value.

| Discriminator | What |
| ------------- | ---- |
| Click         | Save |
> This scenario will click on a first element with text equal to 'save' (case insensitive)

If multiple matches are found, Click will done on the first match found. For this scenario you can use optional 

> Where parameter is a subject for future extensions

| Discriminator | What | Where  |
| ------------- | ---- | ------ |
| Click         | Save | bottom |

> This scenario will click on an element with text equal to 'save' (case insensitive) which is the lowest on the screen.

All valid values for Where parameter:
* left
* right
* top
* bottom

## Fill

Sends keyboard text input to a text field or multi-line text area. The 'What' parameter indicates a visible label text relative to the input field. This will work for traditional label tags as well as grey 'placeholder' text inside elements.

| Discriminator | What  | Text  |
| ------------- | ----- | ----- |
| Fill          | login | user1 |


# Web browser instructions
| Discriminator | What | Comment | 
| ------------- | ---- | ------- | 
| Click         | Login | Clicks first element with text 'login' |
| Click         | 2. button Login from right| Sorts all buttons with text 'login' by their X position from the rightomost to left, then it clicks on the second one in that order|
| Click         | link 'Home from left' from right| Clicks first link with text 'Home from right' found from the right side of the screen |
| Click         | 24th button 'Delete' below first name | Clicks 24th input containing text 'delete' found anywhere under an element with text 'first name'|


# Lazy Expressions
## Accessing Memorized variables
## Accessing web-page element text
## Helpers
## SQL
> Note: Not implemented yet.


