# List of keywords
## Analysis
Turns on troubleshooting mode. During troubleshooting mode you will see detailed information in console about executed commands. Additionally each UI action will be highlighted for a short period of time on the screen before any action taken. Use AnalysisOff to turn off the troubleshooting moode.
## AnalysisOff
Turns off troubleshooting mode. See [Analysis](#analysis).
## Back

Moves selected keyword one step back. You can also add a number parameter to specify the numer of steps.
#### Console Example
    back 4

## Clear

Clears a text input element (or dropdown) located by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter **What**. 

See [Fill](#fill) for more info.

#### Scenario examples
| Discriminator | What  | 
| ------------- | ----- | 
| Clear          | login |     
| Clear          | input right from login |

#### Console examples
    clear

### Additional properties
* [Common Keyword properties](Documentation#common-keyword-properties)  


## Click

Clicks an element identified by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter 'What'. See [Web element instructions](#web-element-instructions) for more info.

| Discriminator | What |
| ------------- | ---- |
| Click         | Save |
| Click         | 1st button 'save customer' below 'New Customer'|
| Click         | 4th button from right|

### Additional properties
* [Common Keyword properties](Documentation#common-keyword-properties)  

## Close

## Comment

## CsvScenarioReport

## DoWhatYouWant

## EndOfScenario

## Eval


## Fill

Fills a text input element (or dropdown) located by a visible text on the screen. The input parameter is a query instruction passed as a string to parameter **What**. 

>The Fill understands simple instructions differently than Click , which means you do not need to specify 'input next to login' each time you are looking for input labelled 'login'. Instead you can ask just for 'login' - Fill assumes you're looking for something that has a label next to it somewhere.

**Text** parameter is the text to be filled into the element.

#### Scenario examples
| Discriminator | What  | Text  |
| ------------- | ----- | ----- |
| Fill          | login | user1 |
| Fill          | input right from login | password |

#### Console examples
    fill login with user1
    fill input right from login with password
    show fill login with user1

### Additional properties
* [Common Keyword properties](Documentation#common-keyword-properties)  

## Forget

## GoTo

## GoToUrl

## Help

## IsTrue

## IsUrl

## IsVisible

## JUnitScenarioReport

## LastPlan

## Open

## Reload


## Remember


| Discriminator | What               | Variable     |
| ------------- | -----              | -----        |
| Remember      | user1              | myLogin      |
| Fill          | login              | [myLogin]    |
| Remember      | {Generate.Word(3)} | randomWord   |
| Fill          | password           | [randomWord] |

## Run


## RunScenario

| Discriminator | FileName           | 
| ------------- | -----              |
| RunScenario   | ./Test1.xlsx       |

## SaveHtml

## Show

## Skip

## Start

## Status

## Stop

## Take


## Wait

Waits for specified number of miliseconds

| Discriminator | What   | 
| ------------- | -----  |
| Wait          | 1000   |

## WhatIsIt



# Common Keyword properties
# Web element instructions
Web element instruction is a text passed to all web-based keywords to specify the query for the keyword. Instruction must follow a simplified english expression syntax. The syntax structure effectivelly breaks the text into several components by it's structural position. There total of 5 different elements:

### Syntax parts

1. **Order** - this indicates you're asking for Nth element. For example the '1st' in '1st button'. If not specified, 1 is used.
1. **Subject type** - Indicates the type of element you are looking for. Default is Any element type. If specified can be one of the following:
  - button
  - link
  - input
  - textArea _(treated same as input)_
  - textfield _(treated same as input)_
1. **Subject name** - visible name of what you are looking for. This must be full - no partial matches are considered.
1. **Direction** - indicates where you are looking for the element. Default is 'Near' which is generic enough although not reliable when multiple occurences of the seached element exist. This can be also one of the following values:
  - left from - only takes elements left from another element (must provide Locale)
  - right from - only takes elements right from another element (must provide Locale)
  - above - only takes elements above another element (must provide Locale)
  - below - only takes elements below another element (must provide Locale)
  - from right - goes from right edge of the browser i.e. sorts elements by their X coordinates descending.
  - from left - goes from left edge of the browser i.e. sorts elements by their X coordinates ascending.
  - from bottom- goes from left edge of the browser i.e. sorts elements by their Y coordinates descending.
  - from top - goes from left edge of the browser i.e. sorts elements by their Y coordinates ascending.
1. **Locale** specified only if relative direction is specified. This is a visible text of another element.

The query is interpreted in the following manner:

| Whole instruction                  | Order | Subject Type | Subject Name | Direction | Locale | 
| ------                             | ----- | ----         | -------      | --------- | ----   | 
| 1st input Password right from Login| 0     | Input        | Password     | RightFrom | Login  |

Note that none of the parts is mandatory, so the following samples are all valid (if perhaps not all sensible):

| Whole instruction                 | Order | Subject Type | Subject Name | Direction | Locale | 
|---                                | ----- | ----         | -------      | --------- | ----   | 
| button                            | 1     | Button       |   _Anything_ | _Anywhere_|        |
| login                             | 1     | _Anything_   |   Login      | _Anywhere_|        |
| 1st                               | 1     | _Anything_   |   Login      | _Anywhere_|        |
| above login                       | 1     | _Anything_   |   _Anything_ | Above     | Login  |
| 2th login                         | 2     | _Anything_   |   _Anything_ | Above     |        |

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



