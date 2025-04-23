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

The start state:

The end state:

State transitions:

## Implementation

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

The NFA can also be displayed in a visual manner. Therefore we have these symbols:

The start state:

The end state:

State transitions:

## Implementation

The NFA is currently (as of 23.04.2025) defined as a struct with no further implementation.
> [!NOTE]
> I define the finite state as an integer here, as the Thompson construction only creates NFAs with one
> The start state will always be 0, therefore we can define a NFA from only transitions and one finite state
```rust
struct NFA {
    transitions: HashMap<(u32, Option<char>), Vec<u32>>,
    accepting_state: u32,
}
```