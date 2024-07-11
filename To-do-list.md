1. Add comments at top of header files/source file to explain. Check which one will have the detailed explanation.
2. Find better rewards to encourage snake to move towards food: distance from food, if move closer, give reward, if move away, give penalty, distance from edge - perhaps may work but need to be careful as this may cause issues when the snake gets really long.
3. Add human intervention mode >> human plays for number of episodes and then swaps to agent training
4. Reorganise code to fit in read_in_weights/read_in_biases (in neural network), switching between different modes (maybe put this one into dqn files) - because a lot of code pollutes the main.cpp with repeats, exporting weights and biases (at the bottom this code should moved away maybe to a file), output values as well.
5. The comments for new functions load_in_params in neural_network and layer.
6. Check through and update all comments.
