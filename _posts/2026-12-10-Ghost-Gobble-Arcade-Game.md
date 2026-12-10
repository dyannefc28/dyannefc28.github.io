---
layout: post
title: Ghost Gobble Arcade Game
image: "/posts/Pacman.jpg"
tags: [Python, Conditionals]
---

In this post I'm going to run through the learning exercise, "Ghost Gobble Arcade Game" on Exercism.
This is a learning exercise to help with the knowledge of Bools.

Bool type only has two values: True and False
Boolean expressions can be evaluated using and, or, and not operators. 
---

There are four tasks included in this learning exercise. 

---

The first task is to define the eat_ghost() function. It should take two parameters - if Pac-Man has a power pellet active and if Pac-Man is touching a ghost.
The function should return TRUE only if both parameters are met. Therefore, we will use the and operator. The and operator in Python evaluates two expressions and will return TRUE, only if both expressions are true. 

```ruby

def eat_ghost(power_pellet_active, touching_ghost):
    return power_pellet_active and touching_ghost

```

TASK 2: Define If Pac-Man scores
The task is to define the score() function. The two parameters that we require are if Pac-Man is touching a power pellet and if Pac-Man is touching a dot. 
This function would return True if Pac-man is touching a power pellet or a dot. 
In this case, we will use the OR keyword. This is a logical operator that returns true if at least one of the expressions are true. 

```ruby
def score(touching_power_pellet, touching_dot):
    return touching_power_pellet or touching_dot 
```

TASK 3: Define if Pac-Man loses
Define the lose() function that takes two parameters (if Pac-Man has a power pellet active and if Pac-Man is touching a ghost)
The function should return TRUE if Pac-Man is touching a ghost and does not have a power pellet active. 
Combining 'and' and 'not' checks that one condition is true while another is false. 

```ruby
def lose(power_pellet_active,touching_ghost):
    return touching_ghost and not power_pellet_active
```

Task 4: Define if Pac-Man wins
Define the win() function that takes three parameters (if Pac-Man has eaten all of the dots, if Pac-Man has a power pellet active, and if Pac-Man is touching a ghost).
The function should return TRUE if Pac-Man has eaten all of the dots and has not lost bases on task 3. 

```ruby
def win(has_eaten_all_dots, power_pellet_active, touching_ghost):
    return has_eaten_all_dots and not lose(power_pellet_active,touching_ghost)

```
