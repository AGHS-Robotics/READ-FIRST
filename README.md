# READ-FIRST
# ⚠️ READ FIRST — Before Touching Anything

**AGHS Robotics · FRC Team 11366**

Welcome to the AGHS Robotics software organization. Whether you are a new member or a returning one, please read this document in full before cloning, editing, or deploying any code. It takes about five minutes and keeps the robot, the codebase, and the team safe.

---

## Core Rules

**1. Do not push directly to `main`.**
The `main` branch holds competition-ready code. All changes, no matter how small, must go through a feature branch and a pull request.

**2. Do not deploy to the robot without notice.**
Before deploying, announce "Deploying" clearly to everyone nearby and confirm that no one is within reach of the robot or its mechanisms. Treat an enabled robot as dangerous at all times.

**3. Ask before you assume.**
If you are unsure how something works or whether a change is safe, ask. Questions are always welcome; untested guesses on competition code are not.

**4. Do not delete code you did not write.**
Code that appears unused may support other subsystems. Confirm with the author or the Lead Programmer before removing anything.

---

## Development Workflow

1. **Sync first.** Run `git pull` on `main` before starting any work.
2. **Create a branch** using the format `name/short-description`.
   - Example: `amitra/intake-speed-tuning`
3. **Develop and test.** Use WPILib simulation wherever possible before testing on hardware.
4. **Commit clearly.** Write messages that describe what changed and why.
   - Example: `Reduce intake motor speed to prevent game piece jams`
5. **Push your branch and open a pull request** against `main`.
6. **Request a review.** At least one approval is required before merging.

---

## Required Software

- [WPILib](https://docs.wpilib.org) (the current season's release, including WPILib VS Code)
- Git
- FRC Game Tools / Driver Station (Windows only, required for driving the robot)
- REV Hardware Client and/or Phoenix Tuner X, depending on the motor controllers in use

Exact versions are listed in each season repository's README. If setup problems take more than a few minutes, ask for help rather than working around them.

---

## Standards and Expectations

- **Never commit secrets.** Do not commit passwords, API keys, or account credentials. If you do so by accident, notify the Lead Programmer immediately so they can be rotated.
- **Document your code.** Comment any logic that is not self-explanatory, and keep subsystem and command names descriptive.
- **Competition code freeze.** During competition week, only tested and merged code goes on the robot. Changes in the pits require approval from the Lead Programmer.
- **Professional code reviews.** Keep feedback specific, constructive, and respectful.

---

## Contact

**Lead Programmer:** Aryan Mitra

If the Lead Programmer is unavailable, contact a team mentor before making any changes.

---

> **Please check in with lead programmer before pushing anything.**
>
> **Use a PR first.**
