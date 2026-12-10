---
layout: post
title: Guido's Gorgeous Lasagna
image: "/posts/lasagna.jpg"
tags: [Python, Numbers, Bools, Conditionals]
---

In this post I'm going to run through the learning exercise, "Guido's Gorgeous Lasagna" on Exercism. 
This is a learning exercise to help with Python Basics. 

This exercise introduces 4 major Python language features:
1. Name Assignment (variables and constants)
2. Functions (the def and the return keywords)
3. Using comments
4. Docstrings

---

There are five tasks included, all related to cooking the recipe. 

---

The first task is to define the expected bake time in minutes as a constant. 
Define the EXPECTED_BAKE_TIME constant the represents how many minutes the lasagna should bake in the oven. According to the cookbook, the Lasagna should be in the oven for 40 minutes.
So here, we define our constant: 

```ruby

EXPECTED_BAKE_TIME = 40

```

When I first ran the test, I made the mistake of definining "EXPECTED_BAKING_TIME" instead of "EXPECTED_BAKE_TIME" 
Pay attention to spelling and if the instructions call for a different variable. 

---
We then complete the bake_time_remaining function


```ruby
def bake_time_remaining(elapsed_bake_time):
    return EXPECTED_BAKE_TIME - elapsed_bake_time
```

Task 2 is to calculate the remaining bake time in minutes. 
The task is to complete bake_time_remaining() function that takes the actual minutes the lasagna has been in the oven as an argument and we have to return how many minutes the lasagna still needs to bake based on the EXPECTED_BAKE_TIME constant. 

```ruby
def preparation_time_in_minutes(number_of_layers):
    return number_of_layers * 2 
```

Task 3: Calculate preparation time in minutes.
Here, we need to define the preparation_time_in_minutes() function. This takes the number_of_layers we want to add to our lasagna as an argument and should return how many minutes it would take or you would spend making them. 
Each layer takes 2 minutes to prepare.

```ruby
def elapsed_time_in_minutes(number_of_layers, elapsed_bake_time):
    return preparation_time_in_minutes(number_of_layers) + elapsed_bake_time

```
Task 4: Calculate the elapsed time (prepping + baking) in minutes
The next step is to define the elapsed_time_in_minutes() function that takes two parameters as arguments:

1. number_of_layers - this is the number of layers added to the lasagna
2. elapsed_bake_time - this is the number of minutes the lasagna has spent baking in the oven already.

This function should return the total minutes you have in the kitchen cooking. This is the preparation time layering, plus the time the lasagna has spent baking in the oven. 

```ruby
def elapsed_time_in_minutes(number_of_layers, elapsed_bake_time):
return elapsed_bake_time
```

Lastly, task 5 is to update the recipe with notes.
We are to add notes using the docstring function. 
This is an example: 

```ruby
 """Calculate the bake time remaining.
 
    Parameters:
        elapsed_bake_time (int): The baking time already elapsed.
 
    Returns:
        int: The remaining bake time (in minutes) derived from 'EXPECTED_BAKE_TIME'.
 
    Function that takes the actual minutes the lasagna has been in the oven as
    an argument and returns how many minutes the lasagna still needs to bake
    based on the `EXPECTED_BAKE_TIME`.
    """
```
