Task: DNA sample analysis
Five samples were examined in the laboratory. The number of mutations detected was recorded for each sample.

Initial data:
samples = {    "sample_A": 3,    "sample_B": 0,    "sample_C": 5,    "sample_D": 2,    "sample_E": 0}

You need to write code that performs several actions.

Your tasks:
1. Create a list called `control_samples` and add to it the names of the samples that have 0 mutations.
2. Create a variable called `removed_mutations` and store the number of mutations from "sample_C" in it.
3. Remove "sample_C" from the `samples` dictionary.
4. Add a new sample, "sample_F", to the dictionary with 1 mutation.
5. Print:
- the updated `samples` dictionary; 
- the list of control samples; 
- the number of mutations from the removed sample.
