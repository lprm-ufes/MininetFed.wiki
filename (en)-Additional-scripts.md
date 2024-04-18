# MiniNetFED Support Scripts

MiniNetFED comes with several support scripts. Below, the function of each one will be explained.

## clean.sh

```bash
scripts/clean.sh
```

If the execution of MiniNetFED is improperly interrupted, Containernet or Docker may leave instances of network elements or Docker containers behind, respectively. If another execution of MiniNetFED is started, there may be errors or warnings. In this case, the clean.sh script deletes all active Docker containers and cleans up Containernet.

**Attention**: The script will delete all instantiated Docker containers, so if there is another application on the machine that uses Docker containers, it may be affected. In this case, it is recommended to manually delete the containers instantiated by MiniNetFED, and then use the following command to clean up Containernet.

```bash
sudo mn -c
```

## create_env.py

```bash
sudo python3 scripts/create_env.py <docker image used for the client> <requirements.txt>
```

The create_env.py script creates the environment by instantiating a Docker container using the MiniNetFED client image so that the clients are compatible with the created environment. Since the environment is created from a container, it is not necessary to have python's venv installed on the machine. The script also takes the requirements.txt file, which is also in the /scripts folder.

## env_analysis.sh

Similar to the previous script, this script creates a python environment, but there are some differences. In it, the environment is created by and for the machine itself, and no additional information needs to be provided. It automatically searches for the requirements file.

An important point is that this script requires python's venv, and if it is not available, it will be automatically installed.

```bash
./scripts/env_analysis.sh
```