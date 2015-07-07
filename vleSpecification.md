# **VLE** code creation specification

**[[source code management and location|Source Code Management]]**: before going into the different details, it is important to understand how to manage the source code that will be created here. Follow the references page to know what is to be done.

The specification of the **VLE** generation is twofold. The first part is to define the logic that allows translating the model into a **DEVS** specification (this means the creation of a transformation from one model to another one) then to transform this **DEVS** specification into the corresponding **VLE** _C++ code_. The second part of the work is to ease the creation of the VLE application itself onto the three considered platform: *macos*, *linux* and *windows* (this means the generation of the C/C++ code from the model including the **DEVS** characteristics).

## Specification of Model-to-Model transformation

There is two steps to consider:

1. **DEVS profile**: In order to apply a Model-to-Model transformation, there is a need to create a meta-model thus a profile. This means before that the ontology must be completed (see https://github.com/RobotML/RobotML). Then a specific profile will be extracted using whole or part of the properties defined in the ontology.
2. **Transformation from a RobotML model to a DEVS model**: The modelling work is done using the RobotML DSL. Then there is a need to update this model into one other DEVS model. The candidate technology is the QVTo tool. There are two starting points in the models for this transformation:

  1. [[Deployement plan as the starting point for generation|Deployement plan as the starting point]]
  2. [[System definition as the starting point|System as the starting point]]: TBD

## Specification of Model-to-Code generation

Considering the **DEVS** model, it must be projected onto a code to be executed when compiled onto the VLE infrastructure (see https://www.vle