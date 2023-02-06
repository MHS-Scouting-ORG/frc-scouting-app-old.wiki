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
  "TeamId" : <The Teeam Number>,
  "RegionalId" : <The Regional Id from Blue Alliance>,
  "MatchId" : <The Match Number from the Regional>,
  "Autonomous": {
    "Cones": {
      "Upper": <Number>.
      "Mid" : <Number>,
      "Lower" : <Number>
    },
    "Cubes": {
      "Upper": <Number>.
      "Mid" : <Number>,
      "Lower" : <Number>
    },
    "LeftCommunity": <Bool>,
    "ChargeStation":<one of "DockedEngaged", "Docked", "Attempted", "None">
  },
  "TeleOp" : {
    "Cones": {
      "Upper": <Number>.
      "Mid" : <Number>,
      "Lower" : <Number>
    },
    "Cubes": {
      "Upper": <Number>.
      "Mid" : <Number>,
      "Lower" : <Number>
    },
    "Accuracy" : <Number>,
    "RankingPts": <Number>,
    "LeftCommunity": <Bool>,
    "ChargeStation":<one of "DockedEngaged", "Docked", "Attempted", "None", "Parked">
    "Fouls" : {
      "Tech": <Number>,
      "Standard": <Number>,
      "Yellow" : <Number>,
      "Red" : <Number>,
      "DQ": <Bool>
    },
    "SmartPlacement": <Bool>,
    "Comments":<string>
  }

}
```