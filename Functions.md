```lua
StatisticsUpdatePData(Name, text1, text2)
```
## Description
* This function adds +1 to your a given PData-entry
* If extra text is given, entry-milestone is announced in the chat
## Arguments
* **str** Name: 

  _The PData-entry name_
* **str** text1 = nil: 

  _Text in front of the announced milestone-number_
* **str** text2 = nil:

  _Text after the announced milestone-number_
## Returns
Nothing.

### Example
```lua
StatisticsUpdatePData("stat_RoundsPlayed", "played his/her", "th round")
```
Output _(if milestone is achieved)_:
> [Statistic-Milestone] Henotu played his/her 100th round


***

```lua
AddYourStatisticsAddon(ButtonName, FunctionName, Number)
```
## Description
* Adds your addition to the GUI in form of a button
* It would be best if you use this inside of a hook. ( i.e. "TTT2FinishedLoading" or "PlayerReady")
## Arguments
* **str** ButtonName: 

  _The displayed name of the button_
* **function** FunctionName:

  _The name of the global function in your addition. This function should have a structure like this_
* **number** Number = nil:

  _The position of the button in the GUI_ **You should not use this if you are an external developer**
## Returns
Nothing.

### Example
```lua
hook.Add("TTT2FinishedLoading", "unique_identifier", function()
  AddYourStatisticsAddon("Your ButtonName", ButtonNameDrawGui)
end)
```