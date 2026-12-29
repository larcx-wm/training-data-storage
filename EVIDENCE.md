# What was found: Training data storage

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Strong, and already being served. LatentWorlds raised $31M and reports paid pilots and annual licences (https://robotsbeat.com/latentworlds-31m-seed-northzone-robotics-data-infrastructure/). LanceDB raised $57.5M and names Runway, Luma AI and Midjourney as customers (https://www.lancedb.com/blog/lancedb-series-b-funding). Evidence against the speed pain: LatentWorlds' own table shows a 6-billion-parameter world model needing only about 15 samples a second per GPU, among the lowest it measured.

## Who might pay
World-model labs, robot companies and self-driving companies with very large recordings. The first two groups are already named customers or targets of these vendors.

## What the second check changed
The status and the low promise both survive. I opened all three vendors' pages and the toolkit page, and each does what was claimed. Three details needed correcting. First, NVIDIA is described as an open-source user and partner of LanceDB, not a paying customer, and LanceDB's large loader contribution to NVIDIA's public Cosmos code was closed without being merged on 9 December 2026; a smaller one is open. Second, LatentWorlds' Cosmos3-Nano result was measured with the GPU next to the data; its tests from another continent covered only two robot-control models. Third, there is new evidence that faster loading often does not help large models: the test log in that same Cosmos contribution reports no speed-up when fine-tuning a 3-billion-parameter vision-language model, because only 1.1% of the time was spent waiting for data. LanceDB gives a contrary example, 37.4% of each step spent waiting in a run on eight GPUs, but that is the vendor's own figure.

## Closest matches
- [LanceDB loader contribution to NVIDIA's cosmos-framework (#100)](https://github.com/NVIDIA/cosmos-framework/pull/100) (open source, same): Proposed loaders for Cosmos training that read 2.6 to 4.2 times faster in its own tests, but gave no faster training on a heavy model; it was closed unmerged on 9 December 2026.
- [Smaller LanceDB image loader for cosmos-framework (#532)](https://github.com/NVIDIA/cosmos-framework/pull/532) (open source, near): An open follow-up that adds an optional LanceDB image loader beside a Lance image loader the Cosmos code already has.
- [LanceDB Series B post](https://www.lancedb.com/blog/lancedb-series-b-funding) (company, same): Quotes the NVIDIA Cosmos technical lead on using Lance for about a million hours of video, and names Runway, Luma AI and Midjourney as customers.
- [LanceDB](https://www.lancedb.com/lp/robotics) (company, same): Keeps sensor logs, video, demonstrations and labels in one table in the customer's own storage and reads single frames or clips straight into training; it says NVIDIA builds Cosmos 3 on one of its tables.
- [LatentWorlds](https://latentworlds.ai/blog/robot-training-moves-to-streaming/) (company, same): Streams the needed moments from original robot recordings to GPUs anywhere; it reports the Cosmos3-Nano video world model trained within half a percent of the speed reached with data already in GPU memory.
- [Rerun (SDK 0.32 and Rerun DB)](https://rerun.com/blog/data-layer-for-robot-learning) (company, same): Open-source tools and a paid database, in public beta, for robot data recorded at different rates, with an experimental loader that trains directly from recordings.
- [stable-worldmodel](https://raw.githubusercontent.com/galilai-group/stable-worldmodel/main/README.md) (open source, same): Open toolkit that trains JEPA-type world models such as LeWorldModel, stores data in the Lance format by default and can train from remote storage without a local copy.
- [Uranus](https://arxiv.org/html/2609.24815) (in house, same): A robot world-model team built its own version: cheap object storage plus a fast local cache, cutting batch loading time to about one fifth of the uncached level.
- [An Empirical Study of Data-Loading Bottlenecks (and Non-Bottlenecks) in Robotic Imitation Learning](https://arxiv.org/abs/2611.40047) (paper, near): Measured robot policy training on consumer hardware and found data loading took only 1.0 to 3.5% of each step, so much faster loaders gave no measurable overall speed-up.

## Turned out not to match
- LanceDB's headline that NVIDIA builds Cosmos 3 on a single LanceDB table: the quoted NVIDIA lead says the video was curated with Lance and that training directly from it is the next step, so it is not proof that Cosmos 3 was trained that way.
- LatentWorlds as proof of streaming a world model to GPUs anywhere: the Cosmos3-Nano test had the GPU next to the data.

## World model companies whose pages mention it
- [Inverse Matrix Technology (Physis)](https://physis.inc/blog/article-c0c5ae6c) (does it in house): Its internal data lake keeps video, action and sensor records, geometry and notes tied together by clip and time, with versions, and training reads only the time spans it needs.
- [Perceptron (vision-language lab)](https://arxiv.org/abs/2612.07098) (does it in house): The paper describes a system that keeps video, robot state and actions as time-stamped events and plans cloud downloads ahead so a million-hour video mixture reaches the GPUs without stalls; it is internal training plumbing, not a storage product.
- [LatentWorlds](https://latentworlds.ai/blog/robot-training-moves-to-streaming/) (sells it): It keeps video, robot state and actions on one shared clock and sends only the needed moments to the GPU, reporting that the Cosmos3-Nano world model trained within half a percent of its in-memory speed and that two robot models kept 98 percent or more even across continents.
- [LanceDB](https://www.lancedb.com/blog/lancedb-series-b-funding) (sells it): It says model builders, including world-model and robot-action teams, store, curate, enrich and train from one system in object storage, and NVIDIA's Cosmos technical lead says his team curated about a million hours of video with it and is moving to train directly from it.

## LLM companies it came from
LanceDB, Space, Delos Data, Keewano, SkyPilot
