# Training data storage

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Storage that keeps video, actions and sensors aligned and streams only the needed seconds to world-model training.

## Has anyone done it?
Taken. Yes: LanceDB, LatentWorlds and Rerun offer it, NVIDIA's Cosmos technical lead says the team curated about a million hours of video with LanceDB's open format and is moving to train directly from it, and the open JEPA toolkit stable-worldmodel uses that format by default.

## What is still missing
No independent comparison of these products on a large world-model training run was found. LatentWorlds names no customers. I did not search separately for services that move training jobs to where the data sits.

## The simplest thing people would do instead
Cut clips once and keep them beside the GPUs, use a free loader such as Lance or LeRobot streaming, or save a fixed encoder's outputs once and train on those.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
