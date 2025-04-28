# Repo-7
# Self-Moving Fruit Plucking Bot - Team 7

## Overview
A cost-effective, automated plucking bot designed for small-scale farmers. The bot is built using eco-friendly materials, capable of navigating even surfaces and adapting to various fruit sizes while minimizing damage during plucking.

---

## Key Details

| #  | Question                                                                        | Answer                     | Objective | Function | Constraint |
|----|----------------------------------------------------------------------------------|----------------------------|-----------|----------|------------|
| 1  | What is the range of arm rotation required for plucking?                        | Approximately 180          |           |          | ✓          |
| 2  | Is the bot be cost effective?                                                   | Yes                        | ✓         |          |            |
| 3  | Will the bot be automated?                                                      | Yes                        | ✓         |          |            |
| 4  | Is portability a key requirement for the bot?                                   | Yes                        | ✓         |          |            |
| 5  | What is the desired speed of bot's movement?                                    | approximately 0.1km/hr     |           |          | ✓          |
| 6  | What is the dimension of prototype?                                             | About 30X25X40 cms         |           |          | ✓          |
| 7  | Will the bot be able to detect obstacles?                                       | Yes                        |           | ✓        |            |
| 8  | Will the bot pluck the target?                                                  | Yes                        |           | ✓        |            |
| 9  | What materials will be used for constructing the prototype?                     | Ecofriendly materials      | ✓         |          |            |
| 10 | Is there any storage facility incorporated in it?                               | Yes                        | ✓         |          |            |
| 11 | Can the bot pluck different fruit sizes?                                        | Yes                        | ✓         | ✓        |            |
| 12 | Who are the intended users of plucking bot?                                     | Small scale farmers        | ✓         |          |            |
| 13 | What type of power source should the battery use?                               | Secondary battery          | ✓         |          |            |
| 14 | Can the bot pluck different fruit sizes? (duplicate)                            | Yes                        | ✓         | ✓        |            |
| 15 | Will the bot operate on different terrains?                                     | Confined to even surface   |           |          | ✓          |
| 16 | What should be the maximum weight of the bot?                                   | Light weighted             | ✓         |          |            |
| 17 | Will the arm be adjustable according to the fruit size?                         | Yes                        | ✓         |          |            |
| 18 | Will the damage of the fruit be minimum?                                        | Yes                        |           | ✓        |            |
| 19 | Will the bot contain a grip to hold and pluck the fruit?                        | Yes                        |           | ✓        |            |
| 20 | What will be the approximate price of the bot?                                  | Upto 5000                  | ✓         |          | ✓          |

---
# Activity 1 – Function Mapping


| TEAM5 | Functions from User Perspective     | Functions from Designer Perspective     |
|-------|-------------------------------------|------------------------------------------|
| 1     | Plucking Bot                        | Positioning the Bot                      |
| 2     | Detection of the target             | Detection of the target                  |
| 3     | Initiating the Movement             | Initiating the Movement                  |
| 4     | Navigation Control                  | Navigation Control                       |
| 5     | Grip Pressure & Plucking            | Grip Pressure & Plucking                 |
| 6     | Securing the Plucked Item           | Securing the Plucked Item                |

# Plucking Bot - Concept Design

This project documents the conceptual design options for a self-moving plucking bot used to pick fruits or flowers based on mechanical and sensor components.

## Concept Design Table

| Serial No. | Subfunctions               | Concept 1           | Concept 2           | Concept 3           | Concept 4               | Concept 5         |
|------------|----------------------------|---------------------|---------------------|---------------------|-------------------------|-------------------|
| 1          | Positioning the Bot        | Wheels              | Conveyer belt       | Wheels              | Omni directional wheels | Wheels            |
| 2          | Detection of the Target    | Colour sensors      | Infrared sensors    | Colour sensors      | Ultrasonic sensors      | Infrared sensor   |
| 3          | Initiating the Movement    | Stepper motor       | DC motor            | Stepper motor       | DC motor                | Servo Motor       |
| 4          | Navigation Control         | Line following sensor | Line following sensors | LIDAR sensor     | GPS module              | Controller        |
| 5          | Apply Grip Pressure        | Fingered gripper    | 5 Tipped plucker    | Fingered gripper    | Rotating blade          | Fingered gripper  |
| 6          | Securing the Plucked Item  | Collection bin      | Conveyer Mechanism  | Trailer/Cart        | Collection bin          | Collection Bin    |

# TEAM Number - 7

## Task 1 - Assign weights to the objectives

| Objectives       | Weights |
|------------------|---------|
| Safety           | 9       |
| Ease of use      | 7       |
| Portability      | 5       |
| Rate of working  | 6       |
| Cost effective   | 6       |

---

## Task 2 - Pugh Chart for the 4 Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|-------------------|---------|----------|----------|----------|----------|----------|
| Safety            | 9       | ++       | +        | Datum    | -        | ++       |
| Ease of use       | 7       | ++       | +        | Datum    | -        | +        |
| Portability       | 5       | +        | Datum    | -        | +        | -        |
| Rate of working   | 6       | +        | ++       | Datum    | +        | -        |
| Cost effective    | 6       | +        | +        | Datum    | -        | -        |

### Scores

| Design    | Score (+) | Score (-) | Total |
|-----------|-----------|-----------|--------|
| Design 1  | 54        | 0         | 54     |
| Design 2  | 39        | 0         | 39     |
| Design 3  | 0         | 0         | 0      |
| Design 4  | 17        | 16        | 1      |
| Design 5  | 36        | 6         | 30     |

Design No,Objective,Score Allocated,Justification for the Score
1,Safety,14,"It is safer to use and no risk of injuries and self processing"
1,Ease of Use,14,"No strain while using as self processing"
1,Portability,8,"Easily movable due to presence of wheels for movement"
1,Rate of working,12,"Use of colour sensors and line following sensor"
1,Cost,6,"Moderately cost effective having great features compared to others"
2,Safety,9,"Ensures safety comparatively less than design1"
2,Ease of Use,7,"Self processing thus easy to use"
2,Portability,5,"Portability less comparatively than 1 bcs of more weight of rotating sensors"
2,Rate of working,12,"Use of rotate and cut mechanism to cut the fruits and collect them in the bin"
2,Cost,6,"Moderate cost effective having good features"
5,Safety,18,"Safer to use and no risk of injuries and self processing"
5,Ease of Use,7,"Self processing with sensors"
5,Portability,5,"Portability less comparatively as presence of conveyer belt"
5,Rate of working,-6,"Use of reliable conveyer belt and camera sensor"
5,Cost,6,"Moderate cost effective having good features"
4,Safety,-9,"Has trimming blades making less safer"
4,Ease of Use,-7,"Needs maintenance of sharp edges of trimmer regularly"
4,Portability,5,"Portable easily due to presence of wheels"
4,Rate of working,6,"Use of sharp hgp trim help in trimming of the fruit from the stem itself"
4,Cost,6,"Moderate cost effective having good features"
3,Safety,0,"Datum"
3,Ease of Use,0,"Datum"
3,Portability,0,"Datum"
3,Rate of working,0,"Datum"
3,Cost,0,"Datum"

# subsystem_interactions.py

# Subsystem List
subsystems = {
    1: "Sensing & navigation unit",
    2: "Gripping & plucking unit",
    3: "Collection & storage unit"
}

# Interaction Details
interactions = {
    "Sensing & navigation unit": {
        "Sensing & navigation unit": {"Spatial": "-", "Data": "✓", "Material": "✓"},
        "Gripping & plucking unit": {"Spatial": "-", "Data": "✓", "Material": "-"}
    },
    "Gripping & plucking unit": {
        "Gripping & plucking unit": {"Spatial": "✓", "Data": "✓", "Material": "-"},
        "Collection & storage unit": {"Spatial": "-", "Data": "-", "Material": "✓"}
    },
    "Collection & storage unit": {
        "Collection & storage unit": {"Spatial": "-", "Data": "-", "Material": "-"},
        "Sensing & navigation unit": {"Spatial": "✓", "Data": "-", "Material": "-"}
    }
}