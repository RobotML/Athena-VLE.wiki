# **VLE** specification

The specification of the **VLE** generation is twofold. The first part is to define the logic that allows translating the model into a **DEVS** specification then to transform this **DEVS** specification into the corresponding **VLE** _C++ code_. The second part of the work is to ease the creation of the VLE application itself onto the three considered platform: *macos*, *linux* and *windows*.

**[[source code management and location|Source Code Management]]**: before going into the different details, it is important to understand how to manage the source code that will be created here. Follow the references page to know what is to be done.

## Specification of *RML* part
The specification we are speaking of concerns two aspects of the generation. On one hand, there is a need to know what parts of the **RML** model will be used, on the other hand, there is the need to know what templates will be necessary in the *VLE* environment. In between, there is the specification on how the interactions will occur when working on the models and what will be the specific starting points on the models that the user will be able to use. This part will specify interactions with the *RML* DSL ("Domain Specific Language", see documentation, )

1. **RML models**: The specification has two impacts. It is necessary to complete the meta-model with the information to be present concerning *DEVS* (that is the theorical basis of *VLE*). This means that the ontology must be completed (see https://github.com/RobotML/RobotML).
2. **Interactions with the DSL**: The above basis is useful for all generators to be able to generate simulator as it allows to express time relationships between systems. The interaction means to be able to implement in the DSL the concept expressed in the ontology...
  1. [[Deployement plan as the starting point for generation|Deployement plan as the starting point]]
  2. Specific Classifier(s) as the starting point for generation: TBD

## Specification of *VLE* part