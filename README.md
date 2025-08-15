# Anemone+ Improved Framework for Coordination Language Experiments
Thesis of Corentin Reuther - Anemone+ Improved Framework for Coordination Language Experiments

This extension of the Anemone tool is based on the tool originally developed by J.-M. Jacquet and Manel Barkallah: [Anemone repository](https://github.com/UNamurCSFaculty/anemone/).
Anemone+ adds a series of enhancements to make the tool and the Bach language more practical for reasoning about models.

---


## Tool Enhancements

These refinements strengthen Anemone's capabilities for modeling and verifying microservice interactions, focusing on **usability, execution stability, resource management, and model checking**.



### Usability Improvements

#### Placeholder Text
A `PlaceholderTextArea` class (in `src/main/scala/utils/`) provides placeholder text in input fields, giving clearer guidance when defining Bach processes and rules.

![Placeholder image](images/placeholder.png)

#### Responsive Windows
Window management was enhanced to ensure robust behavior regardless of screen dimensions.

#### Automatic Refresh & Issue Fix
An observer/observable mechanism was added for the interactive blackboard and agents.  
**Issue**: `[get(x) -> tell(y)]` did not work if `x` was added later to the blackboard; the refresh button was also ineffective.  
This has now been fixed.

### Thread Management Improvements
- Only one thread can be started per agent (prevents button spam).  
- Threads stop when the agent window is closed.  
- Auto agents can wait when idle.  
- Threads can be stopped using the run/stop button.

### Conditional Constructs
`ifthen` and `ifthenelse` now support `ask` and `nask` as conditions for more expressive modeling.

### Fix for Generalized Choice Operator
The `sum` operator previously produced incorrect tuples when multiple variables were defined (e.g., `sum ids in ID, payload in Payload : tell(m(payload, ids))` produced `tell(m(ids, payload))`). This has been corrected.

---

## Model Checker Enhancements

### Node Comparison Fix
`nodes_share_agent` now compares both agents and their stores to determine state equality, avoiding false positives.

### Improved Output Readability
Model checker outputs are now **human-readable** and aligned with Bach syntax. Example:

```text
=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-
           MODEL CHECKING STARTING
          LIMITED BREADTH-FIRST SEARCH
=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

ag = [ tell(a) ] + [ [ tell(b) ] ; [ tell(c) ] ]
ltl_form = Reach (#c=1)
```

## Automated Testing

A testing framework validates Anemone and model checker improvements, for instance, to ensure that basic properties are correctly established.

Note: current tests do not cover the entire codebase but significantly improve verification reliability.


