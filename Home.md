Welcome to the Deep-Learning-ALN wiki!

I have a list of things I would like to do using this project as a jumping-off place.
These are, in no particular order:

1. I would like to try the double-inverted-pendulum task using a large ALN to do value iteration.  I have some code that I can insert as a sample. I believe other machine learning systems have problems learning a value function, but because the ALN tree can grow without limit depending on the task, it should be possible to do the task without other "trickery" even for very challenging problems. Since I developed a recursive method for solving chain-linkages, I can provide code for the mechanics once I adapt it for this situation.  Maybe others have code too that could be used.  Maybe it could also be done with a cart that travels in two dimensions. I'm optimistic.
 
2. The libaln library could be parallelized.  If you consider just a simple ALN with no smoothing, all you have are affine functions like y = a1*(x1-c1)+a2*(x2-c2)+...and maximum and minimum operations in a binary tree.  
 * the affine functions can have unimportant variables eliminated (as in ALNfitDeep, but for subtrees of the ALN)  
 * the ai*(xi - ci) can be evaluated in parallel for several affine function leaves of the ALN  
 * adding them to get y-values can be done in parallel, tree-wise  
 * evaluation of the maximum and minimum operators in the branches of the ALN-tree can be done in parallel  
 * how does alpha-beta pruning fit in with parallelism? I don't know.

3.  I would like to have a version of ALNfitDeep that doesn't involve MFC.  If one can move code from the ALNfitDeep project to the libaln library, and drive that with a smaller MFC version that just gets the inputs for a run, then one
could drive an ALNfitDeep version using Qt or just an input command file.

4. There could be a program made for using the R statistical language based on ALNs. This should include the possibility of automatic deep learning as in ALNfitDeep. The construction of a pure C++ library as in 3 above is a start.

5. One can try predictive learning.  If one can learn a function to predict reinforcements, then to plan future actions, one needs to maximize the reinforcement over a sequence of steps. Maximizing the predicted reward may be possible using the simple structure of the ALN-computed function surface -- traverse flat pieces along a path of increasing reward by changing the effector actions in the plan.



