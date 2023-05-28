In this project, the aim is to explore the potential of quantum computers for
simple machine learning tasks. A key focus should be on comparing the per-
formance of classical machine learning algorithms with available approaches to
quantum machine learning. The goal is to devise ways to benchmark quantum
machine learning models and to understand how they compare to classical algo-
rithms in terms of cost, performance, speed, interpretability, and reproducibility.
This projects should focuses on an infrastructure to meaningfully compare
approaches: classical, simulated, and deployed across different quantum archi-
tectures. The project doesn’t strictly need models to perform “well”. A poten-
tial objective could be to build upon the findings of previous research [11] and
investigate whether the results and observations generated in simulation can be
replicated on a real quantum device via platforms like Azure Quantum.
The project should have the following properties (in addition to the module
project requirements):
1. Visualised - serve findings using a smooth interactive UI / dashboard
2. Automated - have an appropriate tool chain for the training and testing
of different models with results stored persistently
3. Plugable - able to incorporate (using a specification defined by the team)
to incorporate new / different ML models
4. Composable - allow for different ML pipeline compositions in response
to user input, e.g. change the (hyper)parameters, optimisation routines,
in a coherent and easy to use manner
