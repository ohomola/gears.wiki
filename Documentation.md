# Table of contents
1. [List of Keywords](#list-of-keywords)
1. [Common Keyword properties](#common-keyword-properties)
1. [Web element instructions](#web-element-instructions)
1. [Highlighting](#highlighting)
1. [Extracting text](#extracting-text)
1. [Web element techniques](#web-element-techniques)
1. [Memory variables](#memory-variables)
1. [Lazy Expressions](#lazy-expressions)
1. [Result reports](#result-reports)

# List of Keywords
Full list of keywords:
* [Click](#click)
* [Fill](#fill)
* [Clear](#clear)
* [Wait](#wait)
* [IsVisible](#isvisible)
* [GoToUrl](#gotourl)

## Click
Clicks an element identified by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter 'What'. See [Web element instructions](#web-element-instructions) for more info.

Click uses direct lookup by instruction. Samples below.

| Discriminator | What |
| ------------- | ---- |
| Click         | Save |
| Click         | 1st button 'save customer' below 'New Customer'|
| Click         | 4th button from right|

### Additional properties
* Technique - specify technique to use for clicking. See [Web element technique](#web-element-techniques)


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

## Clear
## Wait
## IsVisible
## GoToUrl 
# Common Keyword properties
# Web element instructions
| Discriminator | What | Comment | 
| ------------- | ---- | ------- | 
| Click         | Login | Clicks first element with text 'login' |
| Click         | 2. button Login from right| Sorts all buttons with text 'login' by their X position from the rightomost to left, then it clicks on the second one in that order|
| Click         | link 'Home from left' from right| Clicks first link with text 'Home from right' found from the right side of the screen |
| Click         | 24th button 'Delete' below first name | Clicks 24th input containing text 'delete' found anywhere under an element with text 'first name'|
# Highlighting

# Extracting text
# Web element techniques
# Memory variables

# Lazy Expressions
## Accessing Memorized variables
## Accessing web-page element text
## Helpers
## SQL
# Result reports
> Note: Not implemented yet.


