# Research ideas 

Giguru: (_edited by Damiaan_)
* Instead of having sparse linear explanations, try sparse polynomial explanation. <s>The formula now is something of the form y=Ax. Maybe try something y = Ax + Bxx.</s> _The formula now is t(x) = x + δ, which causes problems for clusters with differing varias, we can possibly try t(x) = λx + δ (scalar multiplication, possibly correctly enlarging/shrinking variance) and t(x) = Mx + δ (matrix-vector multiplication resulting in a mapped vector)_ This could give explanations with better coverage and correctness. But how does this affect the goal of the paper: explainability? Sparse linear explanations are comprehensible for most people, but sparse polynomials become more "complex"/unexplainable. 
