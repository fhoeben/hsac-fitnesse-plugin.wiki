# Plugin to add some additional features to a [FitNesse](http://fitnesse.org) wiki.

## Wiki symbols:
- [Relative dates](1.-Symbol-Samples#relative-dates): months or weekdays from today (extension on standard !today)
- [Random values](1.-Symbol-Samples#random-values): strings, numbers and [Burger Service Nummers (Dutch social security numbers)](1.-Symbol-Samples#random-burger-service-nummers)

## Slim tables:
- [table template](2.-Table-Template-Example): scenario without need to define all parameters in first line
- [storyboard](3.-(Template)-Storyboard-Example): script which takes a 'screenshot' after each row
- [template storyboard](3.-(Template)-Storyboard-Example): 'table template' scenario where a 'screenshot' is taken for each row

## Usage:
This plugin is included in the FitNesse baseline installation of https://github.com/fhoeben/hsac-fitnesse-fixtures.
After starting that installation Wiki pages demonstrating the use of this plugin can be opened:
- HsacExamples.SymbolSamples
- HsacExamples.SlimTests.BrowserTests.TableTemplateTest
- HsacExamples.SlimTests.BrowserTests.StoryboardTest and
- HsacExamples.SlimTests.BrowserTests.TemplateStoryboardTest.

To use this plugin in a 'plain vanilla' FitNesse installation:
- copy .jar it to `$FITNESSE_HOME/plugins`
