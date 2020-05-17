Contributing author: @shubhankarsharma00

Different properties of a project added onto the JSON for saving it are:

1. name: name of the project
2. timePeriod: time period after which `clockTick` function is called.
3. clockEnabled: If the clock is enabled or not
4. projectId: A unique random alphanumeric string
5. focussedCircuit: the current circuit in focus
6. scopes: After this, an array of scopes begin and have the following info:
    1. layout: This defines how the SubCircuit for a circuit will look if included in some other file and can be modified in layout mode.
    2. allNodes: This is an array of Nodes. Has x, y, type, bitwidth, label, and an array of connections.
    3. id: Id of the circuit
    4. name: name of the circuit.
    5. An array of all the elements included with the name of the element as key for it. For eg: data["NotGate"] will have an array of all not gates as a NotGate object. This is where SubCircuits are included too as they are also CircuitElements.
7. nodes: An array of intermediatory node Id's.