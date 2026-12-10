---
layout: post
title: Currency Exchange
image: "/posts/currency_exchange.png"
tags: [Python, Numbers, int, float, arithmetic]
---

In this post I'm going to run through the learning exercise, "Currency Exchange" on Exercism.
This exercise introduces the three different kinds of built-in numbers in Python: ints, floats, and complex. 
 
---

The challenge for this learning exercise is to create a currency calculator that will: 
1. Estimate the value after the exchange
2. Calculate the currency left after an exchange
3. Calculate the value of bills
4. Calculate the number of bills 
6. Calculate the leftover after exchanging into bills
7. Calculate the value after the exchange

---

For the first task - Estimate the value after the exchange - the first thing is to create the exchange_money() function. This function should take two parameters:
1. budget: which is the amount of money you are planning to exchange
2. exchange_rate: The amount of domestic currency equal to one unit of foreign currency. 

The goal is to return the value of the exchanged currency, which is by dividing the total budget by the rate will result to the converted amount. 

```ruby

def exchange_money(budget, exchange_rate):
    return budget / exchange_rate

```

Next task is to create the get_change() function, which takes two parameters:
1. budget: the amount of money before the exchange
2. exchanging_value: the amount of money that is taken from the budget to be exchanged 

Simple subtraction from the budget will return the change 

```ruby
def get_change(budget, exchanging_value):
    return budget - exchanging_value
```

TASK 3: Calculate value of bills
The next task is to create the get_value_of_bills() function, taking two parameters:
1. denomination: the value of a single bill
2. number_of_bills: the total number of bills 

To get the value of the bills, the value of a single denomination will be multiplied by the total number of bills/ 

```ruby
def get_value_of_bills(denomination, number_of_bills):
    return denomination * number_of_bills 
```

Task 4: Calculate number of bills
This creates the get_number_of_bills() function, taking the amount and the denomination.
This function should return the number of currency bills received within the given amount.  

```ruby
def get_number_of_bills(amount, denomination)
    return float(amount / denomination)
```

Another option to get the number of bills is to use floor division. It uses // operator to divide two numbers and round the result down to the nearest whole number.

```ruby
def get_number_of_bills(amount, denomination)
    return amount // denomination
```

Task 5: Calculate leftover after exchanging into bills
Create the get_leftover_of_bills() function, taking amount and denomination.
This function should return the leftover amount that cannot be returned from your starting amount given the denomination of bills. 
By using the modulo (%) operator, the remainder of the bill gets isolated and removed. 

```ruby
def get_leftover_of_bills(amount, denomination)
    return amount % denomination 
```

Task 6: Calculate value after exchange
The task is to create the exchangeable_value() function, taking budget, exchange_rate, spread, and denomination.
This function should return the maximum value of the new currency after calculating the exchange rate plus the spread. 

The goal is to calculate the maximum whole bill value after accounting for the spread or the exchange fee. 

The first thing is to convert the starting budget into the foreign currency using the actual exchange rate that we just defined. 
Then, we take that converted total and divide it by the denomination.
Finally, the get_value_of_bills function will multiply the denomination by the number of whole bills to find the combined value. 

```ruby
def exchangeable_value(budget, exchange_rate, spread, denomination):
     actual_exchange_rate = exchange_rate + (exchange_rate * (spread) / 100)
    total_foreign_currency = exchange_money(budget, actual_exchange_rate)

    new_currency = int(total_foreign_currency / denomination)
    max_value = new_currency * denomination

    return max_value
```
