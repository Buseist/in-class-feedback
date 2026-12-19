# Hidden Reservoir

## Project Overview
Hidden Reservoir is an interactive experiment based on the concept of feedback. The user controls a draining reservoir and tries to stop it close to 50 units. The project explores how the information available to users can influence their decisions and actions.

## What I Created
I created an interactive reservoir simulation with two feedback modes:

- **Full Feedback:** The user can see the live reservoir level while the system is running.
- **Acknowledgement Only:** The live reservoir level is hidden. The user only receives confirmation that an action has been received.

The simulation includes the following controls:

- **Add 10:** Adds 10 units while the reservoir is paused.
- **Start Draining:** Starts draining the reservoir.
- **Pause:** Stops the draining process immediately.
- **Reset:** Restarts the simulation.
- **Reveal Result:** Reveals the result after the attempt.

## User Testing
The project was tested with one participant. The participant found the interface easy to understand and use. 

## System Rules
- Reservoir capacity: 100 units.
- Starting level: 80 units.
- Drain rate: 5 units per second.
- Add 10 works only while the reservoir is paused.
- Pause stops draining immediately.
- The task is to stop the reservoir between 40 and 60 units.

## Feedback Comparison
In Full Feedback mode, users can observe the current reservoir level and use this information to decide when to pause the system.

In Acknowledgement Only mode, users cannot see the live level. They must make decisions with less information because the interface only confirms that their actions have been received.

This comparison demonstrates how visible feedback can support more informed decisions, while limited feedback makes it harder to estimate the system's current state.

## How to Use
1. Open the project in a web browser.
2. Choose either **Full Feedback** or **Acknowledgement Only**.
3. Start the draining process.
4. Use **Pause** to stop the reservoir.
5. In Full Feedback mode, observe the live level while making your decision.
6. In Acknowledgement Only mode, make your decision without seeing the live level.
7. Use **Reveal Result** to see the outcome.
8. Use **Reset** to try again.

## AI Use
ChatGPT was used during the development process to generate ideas, improve the project structure and assist with the written documentation. Some AI-generated suggestions were reviewed and adapted to fit the project concept. The final design decisions and project implementation were checked and adjusted by the student.
