# Thompson Construction

The Thompson Construction is an algorithm to convert regular expressions into NFA (**N**ondeterministic **F**inite **A**utomaton) with $$\epsilon$$-transitions.

## Basic idea of the algorithm

The Thompson Construction constructs a NFA from a Regex by utilising some simple rules. These determine what should be created or concatenated next. The Rules are the following:
1. Creating an $$\epsilon$$-NFA from an $$\epsilon$$-expression
1. Creating a basic NFA from an alphanumeric character
1. Creating an NFA from a Union expression `|`
1. Creating an NFA from a Concatenation expression `.`
1. Creating an NFA from a Kleene star expression `*`

***

To visualise these rules further:

An $$\epsilon$$-expression gets evaluated to:

An alphanumeric value gets evaluated to:

A union expression gets evaluated to:

A concatenation expression gets evaluated to:

A Kleene star gets evaluated to:


## Implementation in Rust

***

# Glushkov Construction

## Basic idea of the algorithm

## Implementation in Rust