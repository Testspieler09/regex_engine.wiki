# DFA

A **D**eterministic **F**inite **A**utomaton (or DFA for short) is an automaton, that can check if words are part of a language by accepting them. They are formally defined as a 5-tuple.

$$
\begin{aligned}
&D = (Q, \Sigma, \delta, q\_{0}, F) \\
&Q\enspace ..\enspace States \\
&\Sigma\enspace ..\enspace (Input)\enspace Alphabet\\
&\delta\enspace ..\enspace State\enspace transitions\\
&q\_{0}..\enspace Start\enspace state\\
&F\enspace ..\enspace Accepting\enspace states
\end{aligned}
$$

The DFA can also be displayed in a visual manner. Therefore we have these symbols:

The start state [arrow pointing onto a circle / state]:

<div align=center>
<img width="176" alt="image" src="https://github.com/user-attachments/assets/d224f1e1-fd1d-4fcb-ab79-7f08cb81ea2c" />
</div><br>

The end / finite state(s) [a state with a double line as a border]:

<div align=center>
<img width="101" alt="image" src="https://github.com/user-attachments/assets/f6af78fd-5a6c-4736-98c5-e335c9c5ad40" />
</div><br>

State transitions [arrow with the letter from the alphabet that is used to transition to the next state]:

<div align=center>
<img width="217" alt="image" src="https://github.com/user-attachments/assets/ba28bdc6-d7cc-4edc-9ce1-58db3ebbf098" />
</div><br>

## Implementation

The DFA is defined as a trait in `lib.rs`.
As there are two construction implementations, we have two structs that implement the `Dfa` trait.
Both representations only have a different `new` implementation and therefore need seperate struct definitions.

> [!NOTE]
> The Dfa implementations have the convention that the start state will always be 0

```rust
pub struct ThompsonDfa {
    transitions: HashMap<(u32, char), u32>,
    accepting_states: HashSet<u32>,
}

pub struct GlushkovDfa {
    transitions: HashMap<(u32, char), u32>,
    accepting_states: HashSet<u32>,
}
```

The DFA has the following trait definition:
```rust
trait Dfa {
    fn new(regex: &str) -> Result<Self, String>
    where
        Self: std::marker::Sized;
    fn get_transitions(&self) -> &HashMap<(u32, char), u32>;
    fn get_accepting_states(&self) -> &HashSet<u32>;
    fn get_transitions_mut(&mut self) -> &mut HashMap<(u32, char), u32>;
    fn get_accepting_states_mut(&mut self) -> &mut HashSet<u32>;
    fn optimise_dfa(&mut self) {
        ...
    }

    /// Determines if the given input string exactly matches the regex pattern.
    ///
    /// This function processes the input as though it is surrounded by start (`^`) and
    /// end (`$`) position anchors, ensuring that the entire input must conform to the pattern.
    ///
    /// # Parameters
    ///
    /// - `input`: A string slice representing the text to be checked against the regex.
    ///
    /// # Returns
    ///
    /// Returns `true` if the entire input string matches the regex pattern exactly,
    /// considering implicit start and end anchors.
    ///
    /// e.g., for the regex pattern "(a|b)*", the function checks if the input matches
    /// the pattern from start to finish, equivalent to "^(a|b)*$".
    ///
    fn process(&self, input: &str) -> bool {
        let mut current_state = 0;
        for c in input.chars() {
            if let Some(&next_state) = self.get_transitions().get(&(current_state, c)) {
                current_state = next_state;
            } else {
                return false;
            }
        }
        self.get_accepting_states().contains(&current_state)
    }

    fn find_first_match<'a>(&self, text: &'a str) -> Option<&'a str> {
        let mut start_pos = 0;
        while start_pos < text.len() {
            let mut current_state = 0;
            let mut match_start = None;
            let mut match_end = None;

            for (i, c) in text.chars().enumerate().skip(start_pos) {
                if let Some(&next_state) = self.get_transitions().get(&(current_state, c)) {
                    current_state = next_state;
                    match_start = match_start.or(Some(i));

                    if self.get_accepting_states().contains(&current_state) {
                        match_end = Some(i)
                    }
                } else {
                    break;
                }
            }

            if let (Some(start), Some(end)) = (match_start, match_end) {
                return Some(&text[start..=end]);
            } else {
                start_pos += 1;
            }
        }

        None
    }

    fn find_all_matches<'a>(&self, input: &'a str) -> Vec<&'a str> {
        let mut matches: Vec<&str> = Vec::new();

        let mut start_pos = 0;
        while start_pos < input.len() {
            let mut current_state = 0;
            let mut match_start: Option<usize> = None;
            let mut match_end: Option<usize> = None;

            for (i, c) in input.chars().enumerate().skip(start_pos) {
                if let Some(&next_state) = self.get_transitions().get(&(current_state, c)) {
                    current_state = next_state;
                    match_start = match_start.or(Some(start_pos));

                    if self.get_accepting_states().contains(&current_state) {
                        match_end = Some(i);
                    }
                } else {
                    break;
                }
            }

            if let (Some(start), Some(end)) = (match_start, match_end) {
                matches.push(&input[start..=end]);
                start_pos = end + 1;
            } else {
                start_pos += 1;
            }
        }

        matches
    }
}
```

# NFA

A **N**ondeterministic **F**inite **A**utomaton (or NFA for short) is also an automaton that can check if words are part of a language by accepting them.
They are formally defined as a 5-tuple.

$$
\begin{aligned}
&D = (Q, \Sigma, \delta, q\_{0}, F) \\
&Q\enspace ..\enspace States \\
&\Sigma\enspace ..\enspace (Input)\enspace Alphabet\\
&\delta\enspace ..\enspace State\enspace transitions\\
&q\_{0}..\enspace Start\enspace state\\
&F\enspace ..\enspace Accepting\enspace states
\end{aligned}
$$
> [!IMPORTANT]
> The difference between a DFA and an NFA is that an NFA supports three kinds of transitions:
>
> `Deterministic transitions`: From a given state and a specific input character, there is exactly one possible next state
>
> `Nondeterministic transitions`: From a given state and a specific input character, there can be multiple possible next states
>
> $\epsilon$ transitions: These are spontaneous transitions that do not require an input character to transition to another state

The NFA can also be displayed in a visual manner. The symbols are the same as when working with a DFA.

## Implementation

The NFA is defined as a struct with no further implementation.

### Thompson

> [!NOTE]
> I define the finite state as an integer here, as the Thompson construction only creates NFAs with one
>
> The start state will always be 0, therefore we can define an NFA from only transitions and one finite state
```rust
struct NFA {
    transitions: HashMap<(u32, Option<char>), Vec<u32>>,
    accepting_state: u32,
}
```

### Glushkov

> [!NOTE]
> The Glushkov construction can have multiple finite states, therefore we need to use a `HashSet<u32>` here.
>
> The start state will in this case always be the `length(regex_string) + 1`.
> This is due to the fact that each symbol will be a state and the Glushkov construction will add a virtual state.
>
> By my convention, I do not want to shift all state indices by 1, so the start state has the highest scalar.
```rust
struct NFA {
    transitions: HashMap<(u32, Option<char>), Vec<u32>>,
    accepting_state: HashSet<u32>,
}
```
