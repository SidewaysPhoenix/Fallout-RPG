```statblock
layout: Fallout_2d20_Perks
name: "The Gambler"
levelReq: "1"
lvlIncreasePerRank: ""

otherReq: "GM approval"
otherReqModifier: ""

maxRank: "1"
specialReq:
  - name: "STR"
    desc: "-"
  - name: "PER"
    desc: "-"
  - name: "END"
    desc: "-"
  - name: "CHA"
    desc: "-"
  - name: "INT"
    desc: "-"
  - name: "AGI"
    desc: "-"
  - name: "LCK"
    desc: "-"
    
effectPerRank:
  - name: "Rank 1"
    desc: |
            *Hot Streak*
            Once per combat, after incapacitating an enemy, you may roll 1d20.
            
            | Roll | Outcome |
            | --- | --- |
            | *1* | Perform an additional major action without spending AP. |
            | *2-10* | Perform an additional minor action without spending AP. |
            | *11-19* | No benefit. |
            | *20* | You cannot purchase additional actions on your next turn. |

showCurrentRankEffectOnly: "false"

oldFileName: ""
```