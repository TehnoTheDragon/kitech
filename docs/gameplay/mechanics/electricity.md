# Electricity
Many machines requires electricity to function.

One of the methods to move electricity is use wires

Electricity based on real life properties (as much as long it does not take too much to compute on your CPU)  

Wire Properties:
+ **A - Ampere**: How much **Voltage** of current wire tier can go through. If limit exceeded wire will heat up and might burn
+ **V - Voltage**: How much power carried by one **Ampere**
+ **Ω - Resistance**: Increase of energy demand, it all got calculated whenever it's local network get updated

Network Behavior:
+ If the total electricity demanded by machines exceeds what all suppliers in the network can provide, the network will **power-fail**, and no machines will operate until the supply meets the demand.
+ Based on total **Ω** in network, electricity extra demand will be calculated.
    + $`P base = V voltage * A ampere`$
    + $`P loss = k factor * A^j * Ω resistance`$ where $j$ is $exponent factor$
    + $`P effective = P base - P loss`$