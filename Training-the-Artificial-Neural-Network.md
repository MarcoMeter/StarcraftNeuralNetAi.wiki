For now this page describes my most recent thoughts about how to accomplish the training procedure.

## Summary of the approach used by Supreme Commander 2

### References

Michael Robbins presents the usage of Artificial Neural Networks in Supreme Commander 2:<br>[GDC Vault - Off the Beaten Path: Non-Traditional Uses of Ai](http://www.gdcvault.com/play/1015667/Off-the-Beaten-Path-Non)

He is also the author of chapter 30 (p. 391) "Using Neural Networks to Control Agent Threat Response" printed in the book:<br>
Rabin, Steven (Ed.): **Game AI Pro: Collected Wisdom of Game AI Professionals**. 1. CRC Press, 2013.<br>
[Game Ai Pro](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter30_Using_Neural_Networks_to_Control_Agent_Threat_Response.pdf)

### Summary chapter 30.04. Training a Neural Network

The developers of Supreme Commander 2 decided not to gather training examples. The decision was made on dynamically generating that data by making the AI play against itself. They put two combat units on a map in order to have them fight each other. While the battle is on, the neural networks make their decisions based on the data gathered as inputs. Instead of actually executing that decision, a random action is being performed. After that "a measure of utility" gets derived using a fitness function. "The utility measure then formed the target output for the output node corresponding to the random action, and the target outputs for all the output node corresponding to the random action. and the target outputs for all other output nodes were set to each node's current level of excitation; in this way, the network updated its weights and biases to improve its estimate of the utility of the random action but didn't attempt to change any other outputs."