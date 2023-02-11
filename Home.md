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
  "Autonomous": {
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
    "Accuracy" : <Number>,
    "RankingPts": <check multiple of "Win", "Tie", "Sustainability Bonus", "Activation Bonus">
    "ChargeStation": <one of "DockedEngaged", "Docked", "Attempted", "None", "Parked"> 
    "Penalties" : {
      "Fouls" : <Number>,
      "Tech": <Number>,
      "Yellow" : <Number>,
      "Red" : <Number>,
      "Disabled" : <Bool>,
      "DQ": <Bool>,
      "BrokenBot": <Bool>
      "NoShow": <Bool>
    },
    "IntakeFrom" : <check multiple of "SingleSubstation", "DoubleSubstation", "Portals", "SlidingShelves", "Ground">
    "SmartPlacement": <Bool>,
    "Comments":<string>
  }

}
```