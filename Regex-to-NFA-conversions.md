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

Before explaining the implementation of the main function
```rust
fn thompson_construction(normalised_regex: &str) -> NFA {
```
I first want to go over how the rules are implemented by explaining the code for the Kleene star.

The following code snippet is the current implementation (as of 23.04.2025) of the Kleene star rule.
It gets passed a reference to the NFA that we are supposed to apply the rule to.
After the function applied the rule it will return the new NFA with always **one** finite state.
```rust
fn apply_kleene_star(last_nfa: &NFA) -> NFA {
    // Initialize the new NFA
    let mut transitions = HashMap::new();

    // Set the index of the new accepting state to the highest index of the old NFA + 2
    // The 2 derives from the fact that we have a new start and end state
    // ===
    // HACK: I get the amount of states / highest index of the last NFA by getting the index
    // of the accepting state as the Thompson construction will always produce a NFA where the
    // accepting / finite state is the one with the highest index
    let new_accepting = last_nfa.accepting_state + 2;

    // Epsilon transition from new start to original start
    transitions.insert((0, None), vec![1]);

    // Copy existing transitions, shifting state numbers to make room for new start
    for ((state, input), targets) in &last_nfa.transitions {
        // Shift each transition to new indices
        transitions.insert((state + 1, *input), targets.iter().map(|s| s + 1).collect());
    }

    // Epsilon transitions returning to original start for loops, and new accepting state
    transitions
        .entry((&last_nfa.accepting_state + 1, None))
        .or_insert_with(Vec::new)
        .push(1);

    transitions
        .entry((&last_nfa.accepting_state + 1, None))
        .or_insert_with(Vec::new)
        .push(new_accepting);

    // Final acceptance state is accepting with epsilon transition from start for empty string
    transitions
        .entry((0, None))
        .or_insert_with(Vec::new)
        .push(new_accepting);

    NFA {
        transitions,
        accepting_state: new_accepting,
    }
}
```
***

Now let us take a look at the implementation of the `fn thompson_construction(normalised_regex: &str) -> NFA` function itself. My implementation uses two Vectors for tracking the operators (e.g. `.`, `|`, `*`, `(`, `)`) and the created NFAs. These will be concatenated during the function run based on the `concat_flag`. Lastly we need an `escape_sequence` flag for checking if we want some character with a meaning as a transition character. Therefore, we initialise them in the function as follows.

> [!NOTE]
> The function will get a normalized Regex as an input.
> This means that the Regex only contains these special characters: `|`, `*`, `(`, `)`, `\`
> The function does not check if it got a valid Regex or if it is normalised, as this is done by the DFA implementation

```rust
let mut operators: Vec<char> = Vec::new();
let mut nfa_stack: Vec<NFA> = Vec::new();
let mut concat_flag = false;
let mut escape_sequence = false;
```

Now we can take a look at the main for-loop. It will iterate over the `normalised_regex` and apply the rules based on the presented characters.

An alphanumeric character will get converted into a basic NFA and pushed onto the `nfa_stack`.

A `(` will introduce a new subexpression, therefore we push the `(` onto the `operators` vector.

A `)` marks the end of a subexpression. Therefore, the function will evaluate all the NFAs of the subexpression into one NFA. This is done by utilising the `apply_operators` function, which we look at later on.

A `*` will get applied to the last NFA directly, as it (the last NFA) can only be applied to a single character or a group. A group will be already converted into one NFA because it must be within parentheses.

A `|` will union two subexpressions, therefore it will get pushed onto the `operators` vector.

```rust
for symbol in normalised_regex.chars() {
    if escape_sequence {
        if concat_flag {
            operators.push('.');
        }
        nfa_stack.push(create_basic_nfa(&symbol));
        concat_flag = true;
        escape_sequence = false;
        continue;
    }
    match symbol {
        '(' => {
            if concat_flag {
                operators.push('.');
            }
            operators.push('(');
            concat_flag = false;
        }
        ')' => {
            let mut is_epsilon = true;
            while let Some(op) = operators.pop() {
                if op == '(' && is_epsilon {
                    nfa_stack.push(create_basic_epsilon_nfa());
                    break;
                } else if op == '(' {
                    break;
                }
                is_epsilon = false;
                apply_operator(&mut nfa_stack, op);
            }
            concat_flag = true;
        }
        '*' => {
            let last_nfa = nfa_stack.pop().expect("Expected NFA for Kleene Star");
            nfa_stack.push(apply_kleene_star(&last_nfa));
            concat_flag = true;
        }
        '|' => {
            operators.push('|');
            concat_flag = false;
        }
        '\\' => {
            escape_sequence = true;
        }
        _ => {
            if concat_flag {
                operators.push('.');
            }
            nfa_stack.push(create_basic_nfa(&symbol));
            concat_flag = true;
        }
    }
}
```

One of the last steps is to concatenate the remaining NFAs on the `nfa_stack` by applying the operations saved on the operators 'stack'.

```rust
while let Some(op) = operators.pop() {
    apply_operator(&mut nfa_stack, op);
}
```

The function `apply_operator` is defined as follows:
```rust
fn apply_operator(nfa_stack: &mut Vec<NFA>, operator: char) {
    match operator {
        '|' => {
            let nfa_right = nfa_stack.pop().expect("Expected NFA for union");
            let nfa_left = nfa_stack.pop().expect("Expected NFA for union");
            nfa_stack.push(union(&nfa_left, &nfa_right));
        }
        '.' => {
            let nfa_right = nfa_stack.pop().expect("Expected NFA for concatenation");
            let nfa_left = nfa_stack.pop().expect("Expected NFA for concatenation");
            nfa_stack.push(concatenate(&nfa_left, &nfa_right));
        }
        _ => panic!("Unknown operator {:?}", operator),
    }
}
```
It is used to resolve subexpressions in the regular expression.

At the end the function checks if everything worked correctly, by checking if the `nfa_stack` has exactly one NFA left (the final one). If this check succeeds the function will return the newly created NFA.
```rust
if nfa_stack.len() != 1 {
    panic!("Invalid Regex, unexpected final NFA stack size");
}

nfa_stack.pop().unwrap()
```

***

# Glushkov Construction

## Basic idea of the algorithm

## Implementation in Rust
