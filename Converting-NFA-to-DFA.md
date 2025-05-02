# Powerset Construction

# Example of the powerset construction
Now lets take a look at an example. We want to convert the following DFA to a NFA by using the powerset construction.

<div align=center>

<img width="471" alt="image" src="https://github.com/user-attachments/assets/03dacd20-f895-4e77-92ba-0d3eb2abe31b" />

[Source](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/NFA-powerset-construction-example.svg/760px-NFA-powerset-construction-example.svg.png)

</div>

First let us construct the transition table for the given NFA, while keeping in mind the epsilon closures. 

After that we can see that we have a new state we need to take a look at ($\\{s_2, s_4\\}$).

Following this step we can take a look at which states can not be reached from the start state $\\{s_1, s_2, s_3\\}$.

In this case we can remove state $\\{s_2\\}$.

Lastly we can construct the newly created DFA by making every state finite that contains a finite state of the old NFA.

<div align=center>

<img width="358" alt="image" src="https://github.com/user-attachments/assets/2d11c5bd-8f5d-43df-b93d-d21c5375b65d" />

<br>
</div>

Then we can visualise the DFA as follows: 

<div align=center>

<img width="421" alt="image" src="https://github.com/user-attachments/assets/412805bf-cc44-4d8d-a324-f4e12cf45c74" />

[Source](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b3/DFA-powerset-construction-example.svg/760px-DFA-powerset-construction-example.svg.png)

</div>

# Rust implementation
