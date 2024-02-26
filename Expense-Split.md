# Expense Split

## Overview

The expense splitting module in Project-K is responsible for dividing the expenses among the users involved in the bill. The module takes into account who paid for the bill, who the expenses were split with, and the amount of each expense.

## Technical Details

The following classes are used in the expense splitting module:

* __Expense__: Represents an individual expense.
* __OCR__: Contains the methods for splitting the expenses based on the data returned from the OCR model.

## How it Works

The expense splitting module works as follows:

* The OCR class returns a list of expenses, along with the user who paid for the bill and the users who the expenses were split with.
* Create an instance of the Expense class for each expense.
* Call the __split()__ method on each expense instance to set the __paid_by__ and __split_to__ attributes.
* Call the __final_split()__ method on the __OCR__ class to calculate the amount that each user paid, the amount that each user owes, and the balance amount for each user.

## Conclusion

The expense splitting module in Project-K is a powerful and flexible tool for dividing expenses among users. It can handle complex expense splitting scenarios and is easy to use.