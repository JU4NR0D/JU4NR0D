# Juan David Rodríguez Hernández

Final-year Mechatronics Engineering student at Universidad Nacional de Colombia, based in Mexico City. I bring AI to industrial processes I know from the shop floor: I have assembled machines, corrected control panels and connected an AI agent to AutoCAD Electrical.

## Featured work

### Reinforcement learning that designs circuits

An agent designs approximate digital multipliers on a GPU, exports them to Verilog and checks them against every possible input. I wrote the SARSA agent, including the n-step version, and the Q-learning agent.

- n-step SARSA gave the best 4-bit design: 4.29% mean relative error and a worst-case error of 4.
- Still open: that design takes 5% more area than an exact multiplier, because the reward only measured error.

[Code](https://github.com/Miguel-Alvarado7/RL-for-Digital-Multipliers) and [my commits](https://github.com/Miguel-Alvarado7/RL-for-Digital-Multipliers/commits?author=JU4NR0D). Team project with the Microelectronics Research Group. Paper in preparation.

### Deep learning and RL experiments

CNN, GNN and MLP on the same data, plus seven agents playing tic-tac-toe. The CNN reached 78.7% against 59.2% for the MLP with a quarter of the parameters, confirmed with McNemar's test.

[Notebooks and results](https://github.com/JU4NR0D/deep-learning-and-rl-experiments). Team course work.

### Kalman filter for an IMU

Six-state filter in C++ that estimates roll and pitch from a BMI160 sensor and corrects gyroscope bias in real time. I measured the noise in MATLAB instead of guessing it.

[Code and derivation](https://github.com/JU4NR0D/Kalman-Filter-for-IMU-BMI160)

### Machine Builder (private)

I direct AI agents that design industrial machines in Python and CadQuery. Coded rules, not the model, decide whether a design passes. Five concept machines and 375 automated tests so far.

## Digital hardware

- [LCD controller on FPGA](https://github.com/JU4NR0D/16x2-LCD-Controller-on-FPGA)
- [Electronic lock with matrix keypad](https://github.com/JU4NR0D/Electronic-Lock-with-Matrix-Keypad-on-FPGA)
- [PWM generator and servo control](https://github.com/JU4NR0D/PWM-Generator-and-Servo-Control-on-FPGA)

## Tools

Python, PyTorch, scikit-learn, pandas, R, CUDA, C++, MATLAB, Verilog, Git, pytest, MCP, Siemens and Allen-Bradley PLCs, AutoCAD Electrical.

## Contact

[LinkedIn](https://www.linkedin.com/in/juan-david-rodriguez-a9b9a5278) or [juarodriguezhe@gmail.com](mailto:juarodriguezhe@gmail.com)
