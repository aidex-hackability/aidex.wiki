# Aidex Free Me Voice Control Interface (VCI) Development Blog

## What are we doing?
We are developing a voice control interface for the [AIDex](https://github.com/aidex-hackability/aidex) system for assisting the ones in need in the *the tetraplegia community*.

We will be building a simple prototype based on the *Alexea Skill Kit (ASK)* using the [Nodejs SDK](https://github.com/alexa/alexa-skills-kit-sdk-for-nodejs). The [Hello World Custom Skill](https://github.com/alexa/skill-sample-nodejs-hello-world) will be used as the foundation.

For basic step-by-step instruction on how to built and test a custom skill, this [tutorial](https://github.com/alexa/skill-sample-nodejs-quiz-game) is an excellent starting point.

## Basics

You will need for the following account before developing any Alexea Custom Skills:
- [Amazon Development Portal](https://developer.amazon.com/edw/home.html#/)
- [Amazon Web Service (AWS)](https://aws.amazon.com/)

## Interaction Model
A simple single turn stateless interaction model will be used for the first prototype, and more complicated model will be incorporated as needed.

### Intent Schema
There we defines actions our users to be able to take.

```javascript
{
  "intents": [
    {
      "slots": [
        {
          "name": "System",
          "type": "AIDEX_SYSTEMS"
        }
      ],
      "intent": "SystemIntent"
    },
    {
      "slots": [
        {
          "name": "City",
          "type": "AMAZON.US_CITY"
        }
      ],
      "intent": "ClimateIntent"
    },
    {
      "slots": [
        {
          "name": "FanLevel",
          "type": "AIDEX_FAN_LEVELS"
        }
      ],
      "intent": "FanIntent"
    },
    {
      "slots": [
        {
          "name": "PowerSelector",
          "type": "AIDEX_POWER_SELECTORS"
        }
      ],
      "intent": "PowerIntent"
    },
    {
      "slots": [
        {
          "name": "LightLevel",
          "type": "AIDEX_LIGHT_LEVELS"
        }
      ],
      "intent": "LightIntent"
    },
    {
      "slots": [
        {
          "name": "DriveDirection",
          "type": "AIDEX_DRIVE_DIRECTIONS"
        },
        {
          "name": "DriveDegree",
          "type": "AIDEX_DRIVE_DEGREES"
        },
        {
          "name": "DriveSpeed",
          "type": "AIDEX_DRIVE_SPEEDS"         
        }
      ],
      "intent": "DriveIntent"
    },
    {
      "intent": "AMAZON.StopIntent"
    },
    {
      "intent": "AMAZON.CancelIntent"
    },
    {
      "intent": "AMAZON.StartOverIntent"
    },
    {
      "intent": "AMAZON.HelpIntent"
    }
  ]
}
```

### Utterances and Intents
Here is the preliminary Utterance/Intent set for the prototype.

```
SystemIntent {System}
SystemIntent control {System}
SystemIntent activate {System}
SystemIntent open {System}
SystemIntent start {System}
SystemIntent close {System}
SystemIntent stop {System}
ClimateIntent what is the room temperature set to
ClimateIntent what is the weather
ClimateIntent what is the outside weather
ClimateIntent what is the weather in {City}
ClimateIntent temperature
ClimateIntent {City} temperature
ClimateIntent temperature {City}
FanIntent is the fan on
FanIntent is the fan off
FanIntent what is the fan level
FanIntent fan on
FanIntent fan off
FanIntent turn the fan on
FanIntent turn the fan off
FanIntent set fan to level {FanLevel}
PowerIntent is power {PowerSelector} on
PowerIntent is power {PowerSelector} off
PowerIntent power status
PowerIntent what is the power status
PowerIntent turn the power {PowerSelector} on
PowerIntent turn the power {PowerSelector} off
LightIntent is light on
LightIntent is light off
LightIntent light status
LightIntent what is the light status
LightIntent turn the light on
LightIntent turn the light off
LightIntent set light to level {LightLevel}
DriveIntent stop the drive
DriveIntent start the drive
DriveIntent what is the drive speed
DriveIntent go {DriveDirection} by {DriveDegrees}
DriveIntent set drive speed {DriveSpeed}
DriveIntent turn around
DriveIntent reverse
DriveIntent stop
```
### Adding Custom Slot Types
Here we are going to add some custom slots to make the dialogue more neutral.

- AIDEX_SYSTEMS: Climate Control, Fan Control, Power Control, Light Control, Drive Control
- AIDEX_FAN_LEVELS: 1, 2, 3
- AIDEX_POWER_SELECTORS: 1, 2, 3, 4
- AIDEX_LIGHT_LEVELS: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
- AIDEX_DRIVE_DIRECTIONS: left, right, reverse
- AIDEX_DRIVE_DEGREES: 10 degrees, 20 degrees, 30 degrees, 40 degrees, 50 degrees, 60 degrees, 70 degrees, 80 degrees, 90 degrees
- AIDEX_DRIVE_SPEED: 1, 2, 3


