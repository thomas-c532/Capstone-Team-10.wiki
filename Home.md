Welcome to the Capstone-Team-10 repository.

We are 4 Seniors at Auburn University, and for our senior design project, we are designing and building a robotic hand with haptic feedback. Documented in this repository is the firmware associated with the project. We are using a STM32F401RE microcontroller, and the code is written in C. The project website can be found [here](https://tomm35515.wixsite.com/robotic-hand-with-ha).

A basic overview of the project:
1. Inputs from flexible resistive sensors will come from a glove controller. These inputs will be processed by an ADC on the microcontroller. 
2. These values will be processed into usable data, and then continuously sent to the respective timer channels as scaling factors for the duty cycle.
3. As the timer channel's duty cycle updates, the output PWM signal will adjust to the proper duty cycle, and input into a set of servo motors on the robotic hand. 
4. The feedback of the servos will be fed into the microcontroller and used to adjust the duty cycle until the desired position has been reached. 





