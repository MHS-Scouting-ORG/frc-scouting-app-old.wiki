# Introduction

# Important Links
Blue Alliance API Swagger - https://www.thebluealliance.com/apidocs/v3

Blue Alliance Website - https://www.thebluealliance.com/

Chief Delphi - https://www.chiefdelphi.com/

Mozilla JS reference - https://developer.mozilla.org/en-US/docs/Web/JavaScript

React - https://reactjs.org/

## Data Object

```
{
  "TeamId" : <The Team Number>,
  "RegionalId" : <The Regional Id from Blue Alliance>,
  "MatchId" : <The Match Number from the Regional>,

  "TotalPoints" : <Number>,
  "TotalGridPoints" : <Number>,
   "CubeTotalPoints" : <Number>,
   "ConeTotalPoints" : <Number>,
   "HighGridPoints" : <Number>,
   "MidGridPoints" : <Number>,
   "LowGridPoints" : <Number>,
   "CubesAccuracy" : <Number>,
   "ConesAccuracy" : <Number>,
   "LowAccuracy" : <Number>,
   "MidAccuracy" : <Number>,
   "HighAccuracy" : <Number>,
   "HighCubesAccuracy" : <Number>,
   "HighConesAccuracy" : <Number>,
   "MidCubesAccuracy" : <Number>,
   "MidConesAccuracy" : <Number>,
   "LowCubesAccuracy" : <Number>,
   "LowConesAccuracy" : <Number>,

  "Autonomous": {
    "SmartPlacement": <Number>,
    "Scored": {
       "Cones": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
       "Cubes": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
    },
    "Attempted": {
      "Cones": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
       "Cubes": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
    },

    "LeftCommunity": <Bool>,
    "ChargeStation":<one of "DockedEngaged", "Docked", "Attempted", "None">
  },
  "TeleOp" : {
    "Scored": {
       "Cones": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
       "Cubes": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
    },
    "Attempted": {
      "Cones": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
       "Cubes": {
         "Upper": <Number>,
         "Mid": <Number>,
         "Lower": <Number>
       },
    },
    "Low Grid Accuracy" : <Number>,
    "Mid Grid Accuracy" : <Number>,
    "Upper Grid Accuracy" : <Number>,
    "RankingPts": <check multiple of "Win", "Tie", "Sustainability Bonus", "Activation Bonus">
    "Endgame": <one of "DockedEngaged", "Docked", "Attempted", "None", "Parked"> :{
      <if "DockedEngaged", "Docked", or "Attempted" clicked>: {
         "Start": <Number>,
         "End" : <Number>,
         "Comments": <string> (tbd)
       },
    },
    "IntakeFrom" : <check multiple of "SingleSubstation", "DoubleSubstation", "Portals", "SlidingShelves", "Ground">,
    "SmartPlacement": <Bool>,
    "Penalties" : {
      "Fouls" : <Number>,
      "Tech": <Number>,
      "Yellow" : <Number>,
      "Red" : <Number>,
      "Disabled" : <Bool>,
      "DQ": <Bool>,
      "BrokenBot": <Bool>,
      "NoShow": <Bool>
    },
    "Priorities": <check multiple of "Low", "Mid", "Upper", "Cones", "Cubes", "ChargeStation", "Defense", "SingleSubstation", "DoubleSubstation">,
    "Drive Base Speed": <one of "Slow", "Semi Slow", "Normal", "Fast", "Really Fast">,
    "Comments": <string>
  }

}
```