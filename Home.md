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
    "Endgame": <one of "DockedEngaged", "Docked", "Attempted", "None", "Parked">
    # Filled In only if EndGame is DockedEngaged, Docked, or Attempted
    "EndgameTally": {
         "Start": <Number>,
         "End" : <Number>,
         "Comments": <string> (tbd)
    },
    "SmartPlacement": <Bool>,
    "DriveStrength": <string>,
    "DriveSpeed": <string>
    "ConesAccuracy" : {
       "High": <Number>,
       "Mid" : <Number>,
       "Low" : <Number>,
       "Overall": <Number>
    },
    "CubesAccuracy" : {
       "High": <Number>,
       "Mid" : <Number>,
       "Low" : <Number>,
       "Overall": <Number>
    },
    "Scoring" : {
       "Total": <Number>,
       "GridPoints" : <Number>,
       "ScoringByPlacement": {
          "High": <Number>,
          "Mid" : <Number>,
          "Low" : <Number>
       },
       "Cones": <Number>,
       "Cubes": <Number>
    }

    "RankingPts": <check multiple of "Win", "Tie", "Sustainability Bonus", "Activation Bonus">
    },
    ""Priorities": <check multiple of "Low", "Mid", "Upper", "Cones", "Cubes", "ChargeStation", "Defense", "SingleSubstation", "DoubleSubstation">,"
    "Penalties" : {
      "Fouls" : <Number>,
      "Tech": <Number>,
      "Yellow" : <Bool>,
      "Red" : <Bool>,
      "Disabled" : <Bool>,
      "DQ": <Bool>,
      "BrokenBot": <Bool>,
      "NoShow": <Bool>
    },
    "Comments": <string>,
    "SummeryComements": <string>


}
```