# Thompson Construction

The Thompson Construction is an algorithm to convert regular expressions into NFA (**N**ondeterministic **F**inite **A**utomaton) with $$\epsilon$$-transitions.

## Basic idea of the algorithm

The Thompson Construction constructs a NFA from a Regex by utilising some simple rules. These determine what should be created or concatenated next. The Rules are the following:
1. Creating an $$\epsilon$$-NFA from an $$\epsilon$$-expression
1. Creating a basic NFA from an alphanumeric character
1. Creating an NFA from a Union expression `|`
1. Creating an NFA from a Concatenation expression `.`
1. Creating an NFA from a Kleene star expression `*`

Because of the way the rules work, the final NFA and every NFA that is created, on the way, have **always only one accepting state**.

***

To visualise these rules further:

An $$\epsilon$$-expression gets evaluated to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/d9d8b5c5-5abe-45f1-bd6a-9249d4c2a4a9" width="50%">

</div>
<br><br>
An alphanumeric value gets evaluated to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/381147a6-7ace-493f-8c13-f6acd1109410" width="50%">

</div>
<br><br>
A union expression gets evaluated to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/36bcb319-8324-4505-900f-efcf55d9d9f9" width="50%">

</div>
<br><br>
A concatenation expression gets evaluated to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/bdad88d7-e757-4eba-ae10-6c81c4ec3ecb" width="50%">

</div>
<br><br>
A Kleene star gets evaluated to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/5743cc06-6f20-4e9b-99ab-b63d314aee9c" width="50%">

</div>
<br><br>

## Implementation in Rust

***

# Glushkov Construction

## Basic idea of the algorithm

## Implementation in Rust