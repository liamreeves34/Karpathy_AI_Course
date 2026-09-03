# Micro Grad

Micro Grad stands for Micro Gradient, and is a library Karpathy developed that "is essentially an automatic gradient" engine, that automates back propagation. 

- backpropogation allows us to tune the weights of a NN to minimize a loss function.
    -Mechanically, for each node in the forwardmost layer, you take the derivative of that outer node (g), with respect to all the inner nodes (a, b, c, d, e, f), which effectively applies the chainrule down the network:

dg