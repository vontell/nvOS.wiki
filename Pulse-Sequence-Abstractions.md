The **Pulse Sequence Abstractions** part of the library will feature an interface and implementation for executing pulse sequences from various FPGA boards (currently restricted to those supported by ARTIQ). This library has the following (MVP) requirements:

* Output and input ports should be configurable, for adaption to different FPGAs.
* Ability to output a pulse sequence for the desired length at a desired time.
* The desired time to output a pulse can be indicated through absolute time or relative time.
* The desired time to execute has the ability to be conditional (i.e. classical control flow).
* A common file format should be created for saving and loading pulse sequences by specification.

Although out of scope of this project, the items below would be additional, nice to have features:

* Ability to determine the optimal FPGA settings, such as the fastest pulse that can be created.
* Should support arbitrarily-long pulse sequences.