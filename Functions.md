`StatisticsUpdatePData(Name, text1, text2)`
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
`StatisticsUpdatePData("stat_RoundsPlayed", "played his/her", "th round")`
Output _(if milestone is achieved)_:
> [Statistic-Milestone] Henotu played his/her 100th round
