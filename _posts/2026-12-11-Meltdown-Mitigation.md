---
layout: post
title: Meltdown Mitigation
image: "/posts/alert.jpg"
tags: [Python, Numbers, int, float, arithmetic]
---

In this post I'm going to run through the learning exercise, "Meltdown Mitigation'
This exercise introduces if, elif and else statements. These statements control the flow of execution and make decisions in a program. 
Conditional statements must be resolved as True or False by returning a boolean expression. 

---
In this challenge, a simple control system is developed for a nuclear reactor. 
Per the instructions of this exercise, for a reactor to produce power, it must be in a state of criticality.
If the reactor is in a state less than criticality, it can be damaged.
If the reactor state goes beyond criticality,it can overload and result in a meltdown. 
The goal is to prevent a meltdown and correctly manage the reactor state. 

---

The first task in this exercise is to check for criticality. 
A reactor is said to be balanced in criticality if it satisfies these conditions:

1. The temperature is less than 800K
2. The number of neutrons emitted per second is greater than 500
3. The product of temperature and neutrons emitted per second is less than 500000.

Here, the function is_critically_balanced() takes the temperature measured in kelvin and neutrons_emitted as the parameters.
It should return True if the criticality conditions are met and False, if not. 

```ruby

def is_critically_balanced(temperature, neutrons_emitted):
    return temperature < 800 and neutrons_emitted > 500 and temperature * neutrons_emitted < 500000

```

Next is to determine the power output range. Once the reactor has started producing power, its efficiency needs to be determined.
Efficiency should be grouped into 4 bands:

1. Green: if efficiency is 80% or more
2. Orange: if efficiency is less than 80% but at least 60%
3. Red: if efficiency is below 60% but still 30% or more, and
4. Black: if it's less than 30%

In this task, the function reactor_efficieny() takes three parameters - voltage, current, and theoretical_max_power.
The percentage value can be calculated as (generated_power / theoretical_max_power) * 100, where generated_power = voltage * current/

```ruby

def reactor_efficiency(voltage, current, theoretical_max_power):

    generated_power = voltage * current
    efficiency = generated_power / theoretical_max_power * 100
    if efficiency >= 80:
        return 'green'
    elif efficiency >= 60:
        return 'orange'
    elif efficiency >= 30:
        return 'red'
    else:
        return 'black'

```

The final task involves creating a fail-safe mechanism to avoid overload and meltdown. This mechanism will determine if the reactor is below, at, or above the ideal criticality threshold. Criticality can then be increased, decreased, or stopped by inserting (or removing) control rods into the reactor.

The task is to implement the function called fail_safe(), which takes 3 parameters: temperature measured in kelvin, neutrons_produced_per_second, and threshold, and outputs a status code for the reactor.

If temperature * neutrons_produced_per_second < 90% of threshold, output a status code of 'LOW' indicating that control rods must be removed to produce power.

If the value temperature * neutrons_produced_per_second is within 10% of the threshold (so either 0-10% less than the threshold, at the threshold, or 0-10% greater than the threshold), the reactor is in criticality and the status code of 'NORMAL' should be output, indicating that the reactor is in optimum condition and control rods are in an ideal position.

If temperature * neutrons_produced_per_second is not in the above-stated ranges, the reactor is going into meltdown and a status code of 'DANGER' must be passed to immediately shut down the reactor.

```ruby

def fail_safe(temperature, neutrons_produced_per_second, threshold):

    actual = temperature * neutrons_produced_per_second
    if actual < threshold * 0.9:
        return 'LOW'
    elif actual <= threshold * 1.1:
        return 'NORMAL'
    else:
        return 'DANGER'

```