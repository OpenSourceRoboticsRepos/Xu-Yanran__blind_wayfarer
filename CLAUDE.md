# CLAUDE.md

Blind-Wayfarer (IROS 2025): a robot crosses a forest with a compass and a "stuck" detector only. The Forest-Pledge
algorithm is a variant of the Pledge maze algorithm.

## Layout

- `simulator/sim_main.py`: entry point with a window. Makes a random map with matplotlib (`maze_generator.py`), saves it as
  `simulator/customized_maze.png`, loads it into `RobotSimulation` and runs one agent.
- `simulator/abstract_forest_simulation.py`: map, trees, robot motion, noise, collisions, drawing. 1000 x 1000 px = 50 x 50 m.
- `simulator/forest_pledge.py`, `simulator/levy_walk.py`: the two agents. The other eight algorithms of the paper are not here.
- `robot_deployment/`: ROS 2 node and hardware layer for the real rover (CMPS14 compass, PMW3901 optical flow). Not a package.

## Run

    pip install -r simulator/requirements.txt          # Python 3.10 or later
    python simulator/sim_main.py --alg=forest_pledge --env_seed=2 --noise_seed=2025
    python simulator/sim_main.py --manual=True         # arrow keys

The README's `--alg=manual` and `--alg=forest_Pledge` are refused by the argument parser.

## Things to know

- `env_seed` fixes the fallen branches; the 20 trees are placed with `noise_seed`.
- The agents' loops stop only at `robot_y < 0` or on flags that nothing sets for them: a trapped robot runs for ever.
  The limits (20000 px, 90 s, outside the area) are only in `RobotSimulation.run()`, which is the manual mode.
- `clock.tick(90)` limits the loop to 90 steps per second.

## Docker

`Dockerfile` (python:3.10-slim-bookworm, CPU only) runs `docker/run_trials.py`, which imports the authors' files unchanged,
replaces the clock (no waiting, applies the limits above) and speeds up the pixel lookup.

    docker build -t osrr/xu-yanran__blind_wayfarer:demo .
    docker run --rm osrr/xu-yanran__blind_wayfarer:demo            # 20 environments, both algorithms
    docker run --rm osrr/xu-yanran__blind_wayfarer:demo --full     # 1000 trials per algorithm
    docker run --rm osrr/xu-yanran__blind_wayfarer:demo --verify   # trajectories against the unmodified sim_main.py
    # other options: --first_env N, --noise_seeds N ..., --slip_mean PX (authors: 200), --jobs N

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/xu-yanran__blind_wayfarer:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/xu-yanran__blind_wayfarer:demo osrr/xu-yanran__blind_wayfarer:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
