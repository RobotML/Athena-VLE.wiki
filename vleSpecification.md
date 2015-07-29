# **VLE** code creation specification

The code creation is only one part of the global work to be done. The global process is indicated in the following picture indicating which part is under the responsibility of the Athéna-VLE project.

![global process and Athéna-VLE project](./resources/sourceImages-5.png)

**[[source code management and location|Source Code Management]]**: before going into the different details, it is important to understand how to manage the source code that will be created here. Follow the references page to know what is to be done.

The specification of the **VLE** generation is twofold. The first part is to define the logic that allows translating the model into a **DEVS** specification (this means the creation of a transformation from one model to another one) then to transform this **DEVS** specification into the corresponding **VLE** _C++ code_. The second part of the work is to ease the creation of the VLE application itself onto the three considered platform: *macos*, *linux* and *windows* (this means the generation of the C/C++ code from the model including the **DEVS** characteristics).

## Specification of Model-to-Code generation

Considering the **DEVS** model, it must be projected onto a code to be executed when compiled onto the VLE infrastructure (see https://www.vle-project.org). There are two steps here again:

   1. It is necessary to define the different patterns corresponding to the different types / stereotypes.
   2. It is necessary to define the different way of merging this above patterns in order to create either a complete application or a library to be used by others.