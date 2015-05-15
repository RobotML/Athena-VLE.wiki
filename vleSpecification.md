# **VLE** specification

The specification of the **VLE** generation is twofold. The first part is to define the logic that allows translating the model into a **DEVS** specification then to transform this **DEVS** specification into the corresponding **VLE** _C++ code_. The second part of the work is to ease the creation of the VLE application itself onto the three considered platform: *macos*, *linux* and *windows*.

## [[source code management and location|Source Code Management]]
before going into the different details, it is important to understand how to manage the source code that will be created here. Follow the references page to know what is to be done.

## Specification
The specification we are speaking of concerns two aspects of the generation. On one hand, there is a need to know what parts of the **RML** model will be used, on the other hand, there is the need to know what templates will be necessary in the *VLE* environment.

### RML models
The specification hereafter will have two impacts. First it will be necessary to complete the meta-model with the information to be present concerning *DEVS* (that is the theorical basis of *VLE*). This part will have impacts on the ontology (see https://github.com/RobotML/RobotML). This common basis will be useful for all generators towards simulator as it allows to express time relationships between components. 

#### [[Deployement plan as the starting point for generation|Deployement plan as the starting point]]
  3. Specific Classifier(s) as the starting point for generation: TBD

### VLE templates