#How is a control system?

We can use [Wikipedia](https://en.wikipedia.org/wiki/Control_engineering), but to sum up, the control must obtain the measure of the system ( like the angle of position at this case ), after the control calculates the action that has to be aplied on the actuators (The motors at this case).

#What does PID mean?
The PID is a system control topology, it is a way to calculate the action, it is very used at industrial processes as is very easy to adjust and you do not need know the process with precission.

PID only has 3 parameters to adjust, Proportional, Derivative and Integral.

#How does PID work?
The first concept is "Error", which is the difference between the Reference (The value that we want) and the measure exit (The value that the system has)     

The PID works using this Error, it does: 
Proportional: Multiply the Error by a constant, we call it Kp.
Derivative: Multiply the derivative of Error by a constant, we call it Kv.
Integral: Multiply the integral of Error by a constant, we call it Ki.

The action is the add of these operations.

#Why PID?
Proportional is the most common technique to correct the Error, if Kp has an high value, the system will have a fast response, but if the control have a too high value the system will have a [damping response](https://en.wikipedia.org/wiki/Transient_response)

To avoid this, the Derivative brakes the system if the system have a high Error difference between two measures.
It means that if the system has an high velocity (velocity is the derivative of the error) and the error is low, the system will brake.

The integral is used to compensate the error caused by perturbations, the Integral solves the problem of the small errors that the Proportional can not solve it.

More information at [Wikipedia](https://en.wikipedia.org/wiki/PID_controller)

#PI-D
We are going to use a variant of the classical PID, We are not going to derivate the error, we are going to use the derivate of the angular position, (the angular velocity).

The reason is the next, if the reference changes, the derivate of the error will show an spike. This spike can cause problems at controlling, using the derivate of position we can avoid these problems.

#Digital implementation
Building...