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

Fills a text input element (or dropdown) located by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter **What**. 

>The Fill understands simple instructions differently than Click , which means you do not need to specify 'input next to login' each time you are looking for input labelled 'login'. Instead you can ask just for 'login' - Fill assumes you're looking for something that has a label next to it somewhere.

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
Web element instruction is a text passed to all web-based keywords to specify the query for the keyword. Instruction must follow a very specific syntax which a simplified english expression. It allows only as much flexibility to cover main use-cases in order to keep it simple enough to use.

The instruction effectivelly breaks the text into several components by it's structural position. There total of 5 different elements:
1. Order - this indicates you're asking for Nth element. For example the '1st' in '1st button'. If not specified, 1 is used.
1. Subject type - Indicates the type of element you are looking for. Default is Any element type. If specified can be one of the following:
  1. button
  1. link
  1. input
  1. textArea _(treated same as input)_
  1. textfield _(treated same as input)_
1. Subject name - visible name of what you are looking for. This must be full - no partial matches are considered.
1. Direction - indicates where you are looking for the element. Default is 'Near' which is generic enough although not reliable when multiple occurences of the seached element exist. This can be also one of the following values:
  1. left from - only takes elements left from another element (must provide Locale)
  1. right from - only takes elements right from another element (must provide Locale)
  1. above - only takes elements above another element (must provide Locale)
  1. below - only takes elements below another element (must provide Locale)
  1. from right - goes from right edge of the browser i.e. sorts elements by their X coordinates descending.
  1. from left - goes from left edge of the browser i.e. sorts elements by their X coordinates ascending.
  1. from bottom- goes from left edge of the browser i.e. sorts elements by their Y coordinates descending.
  1. from top - goes from left edge of the browser i.e. sorts elements by their Y coordinates ascending.
1. Locale specified only if relative direction is specified. This is a visible text of another element.

The query is interpreted in the following manner:

| Whole instruction                  | Order | Subject Type | Subject Name | Direction | Locale | 
| ------                             | ----- | ----         | -------      | --------- | ----   | 
| 1st input Password right from Login| 0     | Input        | Password     | RightFrom | Login  |

Note that none of the parts is mandatory, so the following samples are all valid (if perhaps not all sensible):

| Whole instruction                 | Order | Subject Type | Subject Name | Direction | Locale | 
|---                                | ----- | ----         | -------      | --------- | ----   | 
| button                            | 1     | Button       |   _Anything _| _Anywhere_|        |
| login                             | 1     | _Anything_   |   Login      | _Anywhere_|        |
| 1st                               | 1     | _Anything_   |   Login      | _Anywhere_|        |
| above login                       | 1     | _Anything_   |   _Anything _| Above     | Login  |
| 2th login                         | 2     | _Anything_   |   _Anything _| Above     |        |

> Nothing is case-sensitive.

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



