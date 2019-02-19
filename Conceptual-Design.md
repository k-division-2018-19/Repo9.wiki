# Problem definition
Design a castle building robot which builds legoblocks,papers or cups in a definite manner such that the machine is portable,compact and stable.Weight of the machine should not exceed 3 kg and size of the machine should be 10cmX10cmX30cm in dimension and cost of the machine should not exceed Rs.4000 and the machine should place 2-3 blocks in 1 minute and the size of the block used for building castle should be maintained in 2cmX2cmX2cm dimension.The mode of operation of the machine should be automatic and the machine should detect the type of object in such a way that the machine should place blocks one after the other and it should make a signal after the completion of its task.

## Black Box Representation

![](https://user-images.githubusercontent.com/47050009/52966856-5db60400-33ce-11e9-9323-37b5a5b6e5d9.png)
Functions

1.Mode of operation of the machine should be automatic.

2.It should place the block one after the other.

3.Detect the type of object used to build a castle

4.Must signal after completion of the task of building castle.

## Functional Tree

![](https://user-images.githubusercontent.com/47050009/52967108-09f7ea80-33cf-11e9-82ce-6456b142a34f.png)

## Glass box representation

![](https://user-images.githubusercontent.com/47050009/52968102-40833480-33d2-11e9-98eb-90408755393e.png)
## Morphological Chart
Function|Mean 1|Mean 2|Mean3|Mean 4
-|-|-|-|-
Controlling mode|Bluetooth(app)|IR sensor|Remote controller|Joystick
Grasp the block|Robotic arm|Suction mechanism|Shifter mechanism|Lifting mechanism
Movement|Conveyor belt|Hexa walking system|wheels
Indication of task completed|Beep sound||LED display

Concepts




