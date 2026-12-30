![Juan David Rodríguez Hernández, applied AI for manufacturing](assets/banner.png)

I connect artificial intelligence with real manufacturing. I am a final-year Mechatronics Engineering student at Universidad Nacional de Colombia, based in Mexico City. This year I assembled an industrial machine almost entirely on my own, and I extended an open-source MCP server so an LLM can draw electrical schematics in AutoCAD Electrical.

I want to turn specs into machines, and data into business decisions.

## Artificial intelligence

### [Reinforcement learning that designs circuits](https://github.com/Miguel-Alvarado7/RL-for-Digital-Multipliers)

Agents learn to design digital multipliers by trial and error. Each design is exported to Verilog and checked against every possible input. I wrote the n-step SARSA agent for GPU, which gave the best of our 4-bit designs.

Team project with my university's Microelectronics Research Group, paper in preparation. [See my commits](https://github.com/Miguel-Alvarado7/RL-for-Digital-Multipliers/commits?author=JU4NR0D).

### [Deep learning and reinforcement learning experiments](https://github.com/JU4NR0D/deep-learning-and-rl-experiments)

Which network sees better, and does size matter? On the same images, our CNN gets 78.7% right. A plain network with four times more parameters gets 59.2%. The repository also compares seven agents that learn tic-tac-toe. Team course work.

### Machine Builder

Private for now. I direct AI agents; their software turns a specification into 3D machine models and passes 375 automated tests.

## Hardware that moves

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/JU4NR0D/Electronic-Lock-with-Matrix-Keypad-on-FPGA"><img src="https://raw.githubusercontent.com/JU4NR0D/Electronic-Lock-with-Matrix-Keypad-on-FPGA/master/Imagenes/demo.gif" alt="A hand types the password on a keypad and the servo turns"></a>
      <br><b><a href="https://github.com/JU4NR0D/Electronic-Lock-with-Matrix-Keypad-on-FPGA">Electronic lock</a></b>
      <br>Type the password and a servo opens the lock. Verilog on an FPGA.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JU4NR0D/16x2-LCD-Controller-on-FPGA"><img src="https://raw.githubusercontent.com/JU4NR0D/16x2-LCD-Controller-on-FPGA/master/img/demo.gif" alt="An LCD changes its message as the switches move"></a>
      <br><b><a href="https://github.com/JU4NR0D/16x2-LCD-Controller-on-FPGA">LCD controller</a></b>
      <br>A display driven from scratch, with no libraries. Verilog on an FPGA.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/JU4NR0D/PWM-Generator-and-Servo-Control-on-FPGA"><img src="https://raw.githubusercontent.com/JU4NR0D/PWM-Generator-and-Servo-Control-on-FPGA/master/img/pwm.png" alt="LED on-time at 25, 50 and 75 percent"></a>
      <br><b><a href="https://github.com/JU4NR0D/PWM-Generator-and-Servo-Control-on-FPGA">PWM and servo control</a></b>
      <br>Light and motion controlled by pulses, measured in simulation.
    </td>
  </tr>
</table>

**[Kalman filter for a motion sensor](https://github.com/JU4NR0D/Kalman-Filter-for-IMU-BMI160).** It estimates tilt in real time on an ESP32 and corrects the drift of the gyroscope. C++ and MATLAB, with the full derivation.

## Tools

| | |
|---|---|
| **AI and data** | Python, PyTorch, pandas, scikit-learn, CUDA |
| **Agents and software** | Coding agents, LLM, MCP, Git, pytest, Linux |
| **Manufacturing** | Allen-Bradley and Siemens PLCs, HMI, Fusion, AutoCAD Electrical, MQTT |
| **Embedded** | Verilog, C++, MATLAB |

## Contact

[LinkedIn](https://www.linkedin.com/in/juan-david-rodriguez-a9b9a5278) or [juarodriguezhe@gmail.com](mailto:juarodriguezhe@gmail.com)
