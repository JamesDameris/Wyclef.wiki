# Social Practice JSON File Structure
### Below is the formatting that will be used for writing a social practice JSON:
```
{ “socialPractice”: 
  { “name”: “of social practice here”,
    “roles”: [“one”, “two”],
    “intialState”: 
    [
      “List”,
      “of”,
      “Associated”,
      “World”,
      “Items”,
      “That”,
      “Social”,
      “Practice”,
      “Might”,
      “Interact”, 
      “With”
    ],
    “actions”: 
    [
      {“action”: “List”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] },
      {“action”: “of”, 
         “conditions”: [ “To”, “be”, “met” ]  
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “Related”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “Actions”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “That”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “Social”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “Practice”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “Will”, 
         “conditions”:[ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
      {“action”: “Provide”, 
         “conditions”: [ “To”, “be”, “met” ] 
         “outcomes”: [ “To”, “be”, “had” ] 
      },
    ],
    “utilities”:
    [
      ...
    ]
    “description”: “of the social practice”
  }
}

```

### Additionally Below is an Example Social Practice JSON

```
{ “socialPractice”: 
  { “name”: “coffee date”,
    “roles”: [“inviter”, “invitee”],
    “intialState”: 
    [
      {“beverage”: 
      [
        {“Coffee”: [“Cappuccino”, “Latte”, “Americano”, “Cup of Coffee”, “Drip Coffee”, “Cold Brew”, “Shot of Espresso”] },
        {“Tea”: [“Matcha”, “Jasmine”, “Oolong”, “Earl gray”, “Camomile”] },
         “Water”,
      ] 
      }
      “Sugar Cube”,
      “Packet of Sugar”,
      “Half & Half”,
      “Chair”, 
      “Wifi”: [“Wifi Name”, “Wifi Password”],
      “Espresso Machine”,
      “Portafilter”,
      “Tamper”,
      “Pitcher”,
      “Napkin”
    ],
    “actions”: 
    [
      {“action”: “Order”, 
         “conditions”: [ data beverage!B!T] 
         “outcomes”: [ “insert Actor!beverage!Ordered” ] 
      },
      {“action”: “[Actor]: Drink your [Beverage]”,
         “conditions”: [ Actor!beverage!B ] 
         “outcomes”: [ “incr Actor!beverage!amount 1”, incr Actor!energy; ] 
      },
      {“action”: “[Actor]: Ask ‘How ‘bout the Weather’”, 
         “conditions”: [ NULL ] } 
         “outcomes”: [ “insert practice.response.Y.X”, “decr Invitee.relationship.Inviter.evaluation.affability” ] 
      },
      {“action”: “[Actor]: Critique date’s [Other!beverage] choice”, 
         “conditions”: [ NULL ] 
         “outcomes”: [ “Invitee.relationship.Inviter.evaluation.personality!” ] 
      },
      {“action”: “[Actor]: Talk about [Actor!job]”, 
         “conditions”: [ NULL ] 
         “outcomes”: [ Invitee.relationship.Inviter.evaluation.stability; ] 
      },
      {“action”: “[Actor]: Ask about [Hobby]”, 
         “conditions”: [ NULL ] 
         “outcomes”: [ “call update_conversation.X.Y”, “Chance of Similar Hobby”, “insert practice.[Actor!hobby]” ] 
      },
      {“action”: “[Actor]: Spill [Actor!beverage]”, 
         “conditions”: [ NULL ] 
         “outcomes”: [ Actor!mood;, “insert practice.spill.Actor.Other” ] 
      }
    ],
    “utilities”:
    [
      {“utility”: “update_conversation”, 
         “conditions”: [ NULL ] 
         “outcomes”: [ “” ]
      }
    ],
    “description”: “Simple Coffee date, with romantic interest or a friend/acquaintance. Third Wave coffee shop with Espresso drinks, lots of 
    remote tech workers in the shop”
  }
}

```