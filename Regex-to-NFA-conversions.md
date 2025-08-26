# Thompson Construction

The Thompson Construction is an algorithm to convert regular expressions into NFA (**N**ondeterministic **F**inite **A**utomaton) with $$\epsilon$$-transitions.

## Basic idea of the algorithm

The Thompson Construction constructs an NFA from a regex by utilising simple rules that determine the creation or concatenation of states. These rules are the following:
1. Creating an $$\epsilon$$-NFA from an $$\epsilon$$-expression
1. Creating a basic NFA from an alphanumeric character
1. Creating an NFA from a Union expression `|`
1. Creating an NFA from a Concatenation expression `.`
1. Creating an NFA from a Kleene star expression `*`

Due to the nature of these rules, the final NFA and every constructed NFA along the way will always have exactly **one accepting state**.

***

To visualise these rules further:

An $$\epsilon$$-expression gets evaluated to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/d9d8b5c5-5abe-45f1-bd6a-9249d4c2a4a9" width="50%">

</div>
<br><br>
An alphanumeric character is transformed to:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/381147a6-7ace-493f-8c13-f6acd1109410" width="50%">

</div>
<br><br>
A union expression is constructed as:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/36bcb319-8324-4505-900f-efcf55d9d9f9" width="50%">

</div>
<br><br>
A concatenation expression is formed by:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/bdad88d7-e757-4eba-ae10-6c81c4ec3ecb" width="50%">

</div>
<br><br>
A Kleene star expression results in:
<br>
<div align="center">

<img src="https://github.com/user-attachments/assets/5743cc06-6f20-4e9b-99ab-b63d314aee9c" width="50%">

</div>
<br><br>

## Implementation in Rust

Before delving into the main function implementation,
```rust
fn thompson_construction(normalised_regex: &str) -> NFA {
```
let's examine how the rules are applied, specifically focusing on the Kleene star implementation.

The following code snippet is the current implementation (as of 23.04.2025) of the Kleene star rule.
It receives an NFA reference for rule application and returns a new NFA with exactly **one** accepting state.
```rust
fn apply_kleene_star(last_nfa: &NFA) -> NFA {
    // Initialize the new NFA
    let mut transitions = HashMap::new();

    // Set the index of the new accepting state to the highest index of the old NFA + 2
    // The `+2` accounts for the creation of new start and accepting states.
    // ===
    // HACK: I get the amount of states / highest index of the last NFA by getting the index
    // of the accepting state, as Thompson Construction always yields an NFA where the accepting state has the highest index.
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

Now let us take a look at the implementation of the `fn thompson_construction(normalised_regex: &str) -> NFA` function itself.
My implementation uses two Vectors for tracking the operators (e.g. `.`, `|`, `*`, `(`, `)`) and the created NFAs.
These will be concatenated during the function run based on the `concat_flag`.
Additionally, the `escape_sequence` flag checks for characters intended as transition symbols.
Initialization is as follows.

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

Now let's explore the main loop, iterating over `normalised_regex` and applying corresponding rules.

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
            // If concat_flag is false, we have an empty right operand for union
            if !concat_flag {
                nfa_stack.push(create_basic_epsilon_nfa());
            }

            // Process all operators until we hit the matching '('
            while let Some(op) = operators.pop() {
                if op == '(' {
                    break;
                }
                apply_operator(&mut nfa_stack, op);
            }

            // If stack is empty after processing, we had completely empty parentheses
            if nfa_stack.is_empty() {
                nfa_stack.push(create_basic_epsilon_nfa());
            }

            concat_flag = true;
        }
        '*' => {
            let last_nfa = nfa_stack.pop().expect("Expected NFA for Kleene Star");
            nfa_stack.push(apply_kleene_star(&last_nfa));
            concat_flag = true;
        }
        '|' => {
            // Process all concatenation operators (higher precedence than union)
            while let Some(&op) = operators.last() {
                if op == '(' || op == '|' {
                    break;
                }
                operators.pop();
                apply_operator(&mut nfa_stack, op);
            }

            // If we have no operand for the left side of union, create epsilon
            if !concat_flag {
                nfa_stack.push(create_basic_epsilon_nfa());
            }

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
    if op == '(' {
        panic!("Unmatched opening parenthesis"); // NOTE: This should not be reachable when creating the DFA, as we check if it is a valid regex
    }
    apply_operator(&mut nfa_stack, op);
}
```

The function `apply_operator` is defined as follows:
```rust
fn apply_operator(nfa_stack: &mut Vec<Nfa>, operator: char) {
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
        _ => unreachable!("Unknown operator {}", operator),
    }
}
```
It is used to resolve subexpressions in the regular expression.

At the end the function checks if everything worked correctly, by checking if the `nfa_stack` has exactly one NFA left (the final one).
If this check succeeds the function will return the newly created NFA.
```rust
if nfa_stack.len() != 1 {
    panic!(
        "Invalid Regex, unexpected final NFA stack size: {}",
        nfa_stack.len()
    );
}

nfa_stack.pop().unwrap()
```

***

# Glushkov Construction

The Glushkov Construction is an approach to convert regular expressions into an NFA (**N**ondeterministic **F**inite **A**utomaton) without utilizing epsilon transitions.

## Basic Idea of the Algorithm

Unlike other methods, this construction assigns unique positions to characters for straightforward conversion efficiently. It leverages the regex's abstract syntax tree (AST) structure to extract the initial positions and follow relationships, providing a direct pathway for transforming an NFA into a DFA.

Key Concepts:
- Each character occurrence receives a unique state position.
- The First, Last, and Follow positional sets are calculated from the regex AST.
- Follow sets establish transition relationships for constructing the NFA.

## Implementation in Rust

The implementation consists of several components: converting a regex to an AST, computing positional sets, creating the NFA, and efficiently converting it into a DFA. Below is the detailed overview and code explanation for the Glushkov Construction process:

### Regex Parsing to AST

First, the regex string is parsed into an abstract syntax tree representation.

```rust
// Parser for regex string to AST
fn parse_regex(regex: &str) -> Result<RegexAst, String> {
    ...
}

fn parse_alternation(chars: &[char], mut pos: usize) -> Result<(RegexAst, usize), String> {
    ...
}

fn parse_concatenation(chars: &[char], mut pos: usize) -> Result<(RegexAst, usize), String> {
    ...
}

fn parse_factor(chars: &[char], mut pos: usize) -> Result<(RegexAst, usize), String> {
    ...
}
```

### Glushkov Construction for NFA

The algorithm constructs an NFA in the absence of epsilon transitions based on positional mappings:

```rust
fn glushkov_construction(ast: RegexAst) -> Result<Nfa, String> {
    let mut state_counter = 0u32;
    let mut state_to_char: HashMap<u32, char> = HashMap::new();

    // Assign unique state numbers to each character occurrence
    assign_positions(&ast, &mut state_counter, &mut state_to_char);

    let start_state = state_counter;

    // Compute First, Last, Follow sets - each with fresh position counter
    let first_set = first(&ast);
    let last_set = last(&ast);
    let follow_map = follow(&ast);

    // Build NFA
    let mut transitions = HashMap::new();
    let mut accepting_states = HashSet::new();

    // Transitions from start state
    for &state in &first_set {
        if let Some(&ch) = state_to_char.get(&state) {
            transitions
                .entry((start_state, ch))
                .or_insert_with(Vec::new)
                .push(state);
        }
    }

    // Internal transitions based on follow sets
    for (state, follow_states) in follow_map {
        for &follow_state in &follow_states {
            if let Some(&ch) = state_to_char.get(&follow_state) {
                transitions
                    .entry((state, ch))
                    .or_insert_with(Vec::new)
                    .push(follow_state);
            }
        }
    }

    // Accepting states
    if nullable(&ast) {
        accepting_states.insert(start_state);
    }
    for &state in &last_set {
        accepting_states.insert(state);
    }

    Ok(Nfa {
        transitions,
        accepting_states,
    })
}
```
