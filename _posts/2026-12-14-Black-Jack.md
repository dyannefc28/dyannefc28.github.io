---
layout: post
title: Black Jack
image: "/posts/blackjack.png"
tags: [Python, Numbers, int, float, arithmetic]
---

In this post I'm going to run through the Black Jack learning exercise on Exercism.
The main goal of this exercise is to get familiar with the concepts of Comparisons in Python.

Python supports basic comparison operators such as:

< (greater than) 
> (less than)
== (equal to)
<= (greater than or equal to)
>= (less than or equal to)
!= (not equal to)
is (identity)
is not (negated identity)
in (containment test)
not in (negated containment test)

In this exercise, the rules of Black Jack will be implemented. 
The first taks is to calculate the value of a card. 
In order to do so, the first thing we're going to do is to define the value_of_card(<card>) function with a parameter of card. 
Then we return the numeric score for a card string. In this case, it's "J", "Q", "K", "A".
Face cards return 10, which Aces default to 1.


```ruby

def value_of_card(card)
    if card in ("J", "Q", "K"):
        return 10
    if card == "A":
        return 1
    return int(card)

```

Task 2:

```ruby

def higher_card(card_one, card_two):
   
    val_one = value_of_card(card_one)
    val_two = value_of_card(card_two)
    
    if val_one > val_two:
        return card_one
    if val_two > val_one:
        return card_two
    return (card_one, card_two)
```

Task 3

```ruby
def value_of_ace(card_one, card_two):

    if "A" in (card_one, card_two):
        return 1
    if value_of_card(card_one) + value_of_card(card_two) + 11 <= 21:
        return 11
    return 1
```

Task 4

```ruby
def is_blackjack(card_one, card_two):
    
    ten_cards = ("10", "J", "Q", "K")
    return ("A" in (card_one, card_two)) and (
        card_one in ten_cards or card_two in ten_cards
    )
```

Task 5

```ruby
def can_split_pairs(card_one, card_two):
    
    return value_of_card(card_one) == value_of_card(card_two)
```

Task 6

```ruby
def can_double_down(card_one, card_two):

    total = value_of_card(card_one) + value_of_card(card_two)
    return total in (9, 10, 11)
```