# vivarium_research_alzheimers
Research repository for the Alzheimer's CSU project. Includes data generation tasks, V&amp;V, etc. 

## Contents

- [Installation](#installation)

## Installation

All code in this repository runs in the `artifact` environment of the model
repository, [vivarium_csu_alzheimers](https://github.com/ihmeuw/vivarium_csu_alzheimers).
This environment includes the
[vivarium_helpers](https://github.com/ihmeuw/vivarium_helpers) version that
the project used, which is the `alzheimers_phase_2` tag.

You will need `conda` to create the environment.

First, clone the model repository:

```
:~$ git clone https://github.com/ihmeuw/vivarium_csu_alzheimers.git
...git will copy the repository from github and place it in your current directory...
:~$ cd vivarium_csu_alzheimers
```

Then create and activate the environment:

```
:~$ source environment.sh -t artifact
...creates/activates the vivarium_csu_alzheimers_artifact conda environment...
```

To deactivate the environment, run `conda deactivate`.
