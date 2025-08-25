> [!CAUTION]
> The following wiki page is mostly AI generated and may be reworked later on

## Overview

DFA minimization is an essential process in computer science for enhancing the efficiency of finite automata used in applications like pattern matching, lexical analysis, and compiler design.
The primary objective is to reduce the number of states in the DFA while preserving its computational behavior.
The algorithm for DFA minimization described here focuses on partition refinement.

## Algorithm: Partition Refinement for DFA Minimization

> [!NOTE]
> The algorithm in question is the **Hopcroft's Algorithm**

Partition refinement systematically merges equivalent states by grouping them into partitions, ensuring fewer states without altering the DFA's language acceptance.
Below is a detailed Rust implementation based on this methodology.

## Implementation in Rust

Before explaining the implementation of the main function
```rust
fn optimise_dfa(&mut self)
```
, which is defined in the `Dfa` trait.
I first want to detail how the partition refinement rules are implemented by showcasing the main partition refinement loop.

The following code snippet is the implementation of the partition refinement process. It receives a reference to the DFA to be minimized.
After processing, it returns the new DFA with a reduced number of states.

```rust
fn optimise_dfa(&mut self) {
    let mut partition: HashMap<u32, usize> = HashMap::new();
    let mut accepting_states_set: HashSet<u32> = self.get_accepting_states().clone();
    let mut non_accepting_states: HashSet<u32> = HashSet::new();
    let mut all_states: HashSet<u32> = HashSet::new();

    for &(state, _) in self.get_transitions().keys() {
        all_states.insert(state);
        if self.get_accepting_states().contains(&state) {
            accepting_states_set.insert(state);
        } else {
            non_accepting_states.insert(state);
        }
    }

    for state in self.get_accepting_states().iter() {
        all_states.insert(*state);
    }

    for state in all_states.iter() {
        if self.get_accepting_states().contains(state) {
            partition.insert(*state, 0);
        } else {
            partition.insert(*state, 1);
        }
    }

    let mut partition_list: Vec<HashSet<u32>> = Vec::new();
    partition_list.push(accepting_states_set);
    partition_list.push(non_accepting_states);

    let mut worklist: VecDeque<usize> = VecDeque::new();
    if !partition_list[0].is_empty() {
        worklist.push_back(0);
    }
    if partition_list.len() > 1 && !partition_list[1].is_empty() {
        worklist.push_back(1);
    }

    while let Some(current_partition_index) = worklist.pop_front() {
        let mut states_to_check: HashMap<char, HashSet<u32>> = HashMap::new();
        for (&(source_state, symbol), &target_state) in self.get_transitions() {
            if partition[&target_state] == current_partition_index {
                states_to_check
                    .entry(symbol)
                    .or_default()
                    .insert(source_state);
            }
        }

        for (_, states_to_split) in states_to_check.iter() {
            let mut partitions_to_split: HashSet<usize> = HashSet::new();

            for &state in states_to_split.iter() {
                let partition_index = partition[&state];
                if partition_list[partition_index].len() > 1 {
                    partitions_to_split.insert(partition_index);
                }
            }

            for &partition_index_to_split in partitions_to_split.iter() {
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

                    for &state in intersection.iter() {
                        partition.insert(state, new_partition_index);
                    }

                    partition_list.push(intersection);

                    for &state in &difference {
                        partition.insert(state, partition_index_to_split);
                    }
                    partition_list[partition_index_to_split] = difference;

                    if partition_list[new_partition_index].len()
                        < partition_list[partition_index_to_split].len()
                    {
                        worklist.push_back(new_partition_index);
                    } else {
                        worklist.push_back(partition_index_to_split);
                    }
                }
            }
        }
    }

    // Build new transitions and accepting states
    let mut minimal_transitions: HashMap<(u32, char), u32> = HashMap::new();
    let mut minimal_accepting_states: HashSet<u32> = HashSet::new();
    let mut new_state_map: HashMap<usize, u32> = HashMap::new();

    let mut next_state_id: u32 = 0;

    if let Some(partition_index) = partition.get(&0) {
        new_state_map.insert(*partition_index, next_state_id);
        next_state_id += 1;
    }

    for (_, &partition_index) in partition.iter() {
        if let std::collections::hash_map::Entry::Vacant(e) =
            new_state_map.entry(partition_index)
        {
            e.insert(next_state_id);
            next_state_id += 1;
        }
    }

    for (original_state, &partition_index) in partition.iter() {
        let new_state_id = new_state_map[&partition_index];
        if self.get_accepting_states().contains(original_state) {
            minimal_accepting_states.insert(new_state_id);
        }
    }

    for (&(source_state, symbol), &target_state) in self.get_transitions() {
        let source_partition = partition[&source_state];
        let target_partition = partition[&target_state];

        let new_source_state = new_state_map[&source_partition];
        let new_target_state = new_state_map[&target_partition];

        minimal_transitions.insert((new_source_state, symbol), new_target_state);
    }

    // Modify the existing DFA in-place
    *self.get_transitions_mut() = minimal_transitions;
    *self.get_accepting_states_mut() = minimal_accepting_states;
}
```

## Function Breakdown
**Partition Initialization:**
- The algorithm starts by dividing the DFA states into two initial partitions: accepting states and non-accepting states.
  This serves as the primary classification that drives further refinement.

**Partition Refinement:**
- The heart of the minimization process involves refining these partitions using a worklist-based approach.
  The worklist contains indices of partitions that need checking.
- States are categorized based on their transitions and then further split based on the behavior observed from partitioned states transitions.
  This iterative process continues until a stable partitioning is achieved (no further partitions can be split).

**States Mapping and Reconstruction:**
- Once the refinement is complete, the states are mapped to new indices creating a new minimized DFA.
  Transitions are reconstructed for the new set of states.
  The minimized DFA retains all original accepting conditions but with fewer states, thus enhancing efficiency.

This sophisticated algorithm allows for DFA state minimization, boosting performance and computational efficiency in applications requiring automata processing.