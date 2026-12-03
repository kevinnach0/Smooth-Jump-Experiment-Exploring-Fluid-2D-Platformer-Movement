# 2D Jump Feel Lab

A small experimental project focused on exploring and improving jump feel in 2D platformers using **C++ and Raylib**.

The goal is to understand how different physics parameters and movement mechanics affect the player's perception of a jump, particularly its responsiveness, consistency, and overall fluidity.

## Current Features

- **Variable Jump Height:** Holding the jump button maintains upward velocity until the configured jump target is reached.
- **Coyote Time:** Allows the player to jump shortly after leaving a platform.
- **Jump Buffering:** Registers jump inputs shortly before landing, allowing the jump to execute once the player becomes grounded.
- **Delta Time Movement:** Uses frame-independent movement and physics calculations.
- **Basic Gravity and Ground Collision:** Implements vertical acceleration and ground detection.

## Controls

| Action     | Input                |
| ---------- | -------------------- |
| Move left  | A / Left Arrow       |
| Move right | D / Right Arrow      |
| Jump       | Space / W / Up Arrow |

## Current Configuration

The project currently uses the following initial parameters:

| Parameter      |      Value |
| -------------- | ---------: |
| Movement speed |   260 px/s |
| Jump force     |   520 px/s |
| Gravity        | 1200 px/s² |
| Coyote time    |     0.12 s |
| Jump buffer    |     0.12 s |
| Target FPS     |         60 |

These values are experimental and may change as the project evolves.

## Technologies

- C++
- [Raylib](https://www.raylib.com/)

## Project Goals

This project is an opportunity to experiment with different aspects of platformer movement:

- Understand what makes a jump feel fluid and responsive.
- Experiment with gravity, jump force, and movement parameters.
- Explore the relationship between player input and jump behavior.
- Study how mechanics such as coyote time and jump buffering improve the overall experience.
- Gradually refine the movement system through testing and iteration.

## Current Status

This is an early prototype. The current implementation provides a basic environment for testing jump mechanics. More experiments, adjustments, and improvements will be added as development progresses.

## Feedback

I'm interested in hearing how other developers approach jump feel in 2D platformers.

What makes a jump feel fluid to you? Is it mainly the physics, input responsiveness, animations, or a combination of these elements?

Suggestions and feedback are welcome!
