> [!CAUTION]
> The following wiki is mostly AI generated and may be reworked later on

## Overview

DFA minimization is an essential process in computer science for enhancing the efficiency of finite automata used in applications like pattern matching, lexical analysis, and compiler design. The primary objective is to reduce the number of states in the DFA while preserving its computational behavior. The algorithm for DFA minimization described here focuses on partition refinement.

## Algorithm: Partition Refinement for DFA Minimization

> [!NOTE]
> The algorithm in question is the **Hopcroft's Algorithm**

Partition refinement systematically merges equivalent states by grouping them into partitions, ensuring fewer states without altering the DFA's language acceptance. Below is a detailed Rust implementation based on this methodology.

## Implementation in Rust

Before explaining the implementation of the main function:
```rust
fn optimise_dfa(dfa: &DFA) -> DFA
```
I first want to detail how the partition refinement rules are implemented by showcasing the main partition refinement loop.

The following code snippet is the current implementation (as of 30.04.2025) of the partition refinement process. It receives a reference to the DFA to be minimized. After processing, it returns the new DFA with a reduced number of states.

```rust
fn optimise_dfa(dfa: &DFA) -> DFA {
    // Initialize mappings for state partitions
    let mut partition: HashMap<u32, usize> = HashMap::new();
    let mut accepting_states_set: HashSet<u32> = dfa.accepting_states.clone();
    let mut non_accepting_states: HashSet<u32> = HashSet::new();
    let mut all_states: HashSet<u32> = HashSet::new();

    // Determine all states and categorize them into accepting and non-accepting states
    for (&(state, _), _) in &dfa.transitions {
        all_states.insert(state);
        if dfa.accepting_states.contains(&state) {
            accepting_states_set.insert(state);
        } else {
            non_accepting_states.insert(state);
        }
    }
    for state in dfa.accepting_states.iter() {
        all_states.insert(*state);
    }

    // Initially partition the states into accepting and non-accepting sets
    for state in all_states.iter() {
        partition.insert(*state, if dfa.accepting_states.contains(state) { 0 } else { 1 });
    }

    let mut partition_list: Vec<HashSet<u32>> = vec![accepting_states_set, non_accepting_states];

    // Set up the worklist for processing by partition index
    let mut worklist: VecDeque<usize> = VecDeque::new();
    if partition_list[0].len() > 0 { worklist.push_back(0); }
    if partition_list.len() > 1 && partition_list[1].len() > 0 { worklist.push_back(1); }

    // Refine partitions until no further refinement is possible
    while let Some(current_partition_index) = worklist.pop_front() {
        let mut states_to_check: HashMap<Option<char>, HashSet<u32>> = HashMap::new();
        for (&(source_state, symbol), &target_state) in &dfa.transitions {
            if partition[&target_state] == current_partition_index {
                states_to_check.entry(symbol)
                    .or_insert_with(HashSet::new)
                    .insert(source_state);
            }
        }

        for (_, states_to_split) in &states_to_check {
            let mut partitions_to_split: HashSet<usize> = HashSet::new();
            for &state in states_to_split.iter() {
                let partition_index = partition[&state];
                if partition_list[partition_index].len() > 1 {
                    partitions_to_split.insert(partition_index);
                }
            }

            for &partition_index_to_split in &partitions_to_split {
                let mut intersection: HashSet<u32> = HashSet::new();
                let mut difference: HashSet<u32> = HashSet::new();

                for &state in partition_list[partition_index_to_split].iter() {
                    if states_to_split.contains(&state) {
                        intersection.insert(state);
                    } else {
                        difference.insert(state);
                    }
                }

                if !intersection.is_empty() && !difference.is_empty() {
                    let new_partition_index = partition_list.len();

                    for &state in &intersection {
                        partition.insert(state, new_partition_index);
                    }
                    partition_list.push(intersection);

                    for &state in &difference {
                        partition.insert(state, partition_index_to_split);
                    }
                    partition_list[partition_index_to_split] = difference;

                    worklist.push_back(if partition_list[new_partition_index].len() < partition_list[partition_index_to_split].len() {
                        new_partition_index
                    } else {
                        partition_index_to_split
                    });
                }
            }
        }
    }

    // Ensure minimal transitions creation after partitioning
    let mut minimal_transitions: HashMap<(u32, Option<char>), u32> = HashMap::new();
    let mut minimal_accepting_states: HashSet<u32> = HashSet::new();
    let mut new_state_map: HashMap<usize, u32> = HashMap::new();

    let mut next_state_id: u32 = 0;
    if let Some(partition_index) = partition.get(&0) {
        new_state_map.insert(*partition_index, next_state_id);
        next_state_id += 1;
    }

    // Map each partition index to a new state ID
    for &partition_index in partition.values() {
        if !new_state_map.contains_key(&partition_index) {
            new_state_map.insert(partition_index, next_state_id);
            next_state_id += 1;
        }
    }

    // Identify accepting states in the minimized DFA form
    for (original_state, &partition_index) in partition.iter() {
        let new_state_id = new_state_map[&partition_index];
        if dfa.accepting_states.contains(original_state) {
            minimal_accepting_states.insert(new_state_id);
        }
    }

    // Reconstruct transitions in the minimized DFA
    for (&(source_state, symbol), &target_state) in &dfa.transitions {
        let new_source_state = new_state_map[&partition[&source_state]];
        let new_target_state = new_state_map[&partition[&target_state]];
        minimal_transitions.insert((new_source_state, symbol), new_target_state);
    }

    DFA {
        transitions: minimal_transitions,
        accepting_states: minimal_accepting_states,
    }
}
```

## Function Breakdown

**Partition Initialization**: The algorithm begins by categorizing states into accepting and non-accepting, creating initial partitions.

**Partition Refinement**: States are refined through a worklist approach, splitting partitions based on transition behavior, until no further partitions can be split.

**Mapping and Reconstruction**: After partition refinement, states are mapped to new indices, and the new minimized DFA is constructed with updated transitions.

This comprehensive algorithm allows the DFA to be minimized effectively, reducing state complexity while maintaining function equivalence, enhancing performance for automata-driven applications.