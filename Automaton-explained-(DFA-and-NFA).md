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

The DFA is defined as a public struct in `dfa.rs`. The reason for it being public is that the Regex struct is a wrapper for it (and therefore uses it).

```rust
pub struct DFA {
    transitions: HashMap<(u32, Option<char>), u32>,
    accepting_states: HashSet<u32>,
}
```

The DFA has the following implementation:
```rust
impl DFA {
    // This constructor creates a DFA from a regex passed as a string
    // Currently it only uses the Thompson construction, but later on it will 
    // get a additional parameter to test the Glushkov construction as well
    pub fn new(regex: &str) -> Self {
        if !is_valid_regex(regex) {
            panic!("{} is not a valid regular expression!", regex);
        }

        let normalised_regex = normalise_regex(&regex);
        let regex_nfa: NFA = thompson_construction(&normalised_regex);
        let regex_dfa = nfa_to_dfa(&regex_nfa);
        optimise_dfa(&regex_dfa)
    }

    pub fn process(&self, input: &str) -> bool {
        let mut current_state = 0;
        for c in input.chars() {
            if let Some(&next_state) = self.transitions.get(&(current_state, Some(c))) {
                current_state = next_state;
            } else {
                return false;
            }
        }
        self.accepting_states.contains(&current_state)
    }

    pub fn find_first_match<'a>(&self, text: &'a str) -> Option<&'a str> {
        let mut start_pos = 0;
        while start_pos < text.len() {
            let mut current_state = 0;
            let mut match_start = None;
            let mut match_end = None;
            let mut found_match = false;

            for (i, c) in text.chars().enumerate().skip(start_pos) {
                if let Some(&next_state) = self.transitions.get(&(current_state, Some(c))) {
                    current_state = next_state;
                    match_start = match_start.or(Some(i));

                    if self.accepting_states.contains(&current_state) {
                        found_match = true;
                        match_end = Some(i)
                    }

                    if i == text.len() - 1 && found_match {
                        break;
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

    pub fn find_all_matches<'a>(&self, input: &'a str) -> Vec<&'a str> {
        let mut matches: Vec<&str> = Vec::new();

        let mut start_pos = 0;
        while start_pos < input.len() {
            let mut current_state = 0;
            let mut match_start: Option<usize> = None;
            let mut match_end: Option<usize> = None;
            let mut found_match = false;

            for (i, c) in input.chars().enumerate().skip(start_pos) {
                if let Some(&next_state) = self.transitions.get(&(current_state, Some(c))) {
                    current_state = next_state;
                    match_start = match_start.or(Some(start_pos));

                    if self.accepting_states.contains(&current_state) {
                        match_end = Some(i);
                        found_match = true;
                    }

                    if i == input.len() - 1 && found_match {
                        break;
                    }
                } else {
                    break;
                }
            }

            if let (Some(start), Some(end)) = (match_start, match_end) {
                matches.push(&input[start..=end]);
                start_pos = end;
            } else {
                start_pos += 1;
            }
        }

        matches
    }
}
```

# NFA

A **N**ondeterministic **F**inite **A**utomaton (or NFA for short) is also an automaton, that can check if words are part of a language by accepting them. They are formally defined as a 5-tuple.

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
> The difference between a DFA and a NFA is that a NFA supports three kinds of transitions:
>
> `Deterministic transitions`: From a given state and a specific input character, there is exactly one possible next state
>
> `Nondeterministic transitions`: From a given state and a specific input character, there can be multiple possible next states
>
> $\epsilon$ transitions: These are spontaneous transitions that do not require an input character to transition to another state

The NFA can also be displayed in a visual manner. The symbols are the same as when working with a DFA.

## Implementation

The NFA is currently (as of 23.04.2025) defined as a struct with no further implementation.
> [!NOTE]
> I define the finite state as an integer here, as the Thompson construction only creates NFAs with one
>
> The start state will always be 0, therefore we can define a NFA from only transitions and one finite state
```rust
struct NFA {
    transitions: HashMap<(u32, Option<char>), Vec<u32>>,
    accepting_state: u32,
}
```