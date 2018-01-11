Following the instructions below you will install and run the RSK node and it will work connected to **RSK MaiNnet** (by default).

Then, you can:
- [Switch from MaiNnet to TestNet](Switch-your-MainNet-RSK-node-to-TestNet)
- [Get your Standalone (RegTest) node](Get-your-Standalone-RSK-Node-(RegTest))


## Install the node using Docker containers

This only can be done in a machine that is already [running Docker](https://docs.docker.com/engine/installation/).

First of all, download the RSK `Dockerfile` and `supervisord.conf` from [artifacts repo](https://github.com/rsksmart/artifacts/tree/master/Dockerfiles/RSK-Node).

Then build the container by running:
```bash
docker build -t rsk-node .
```

When the build finish, you have a container ready to run RSK. 

To run the container, execute:
```bash
docker run -d --name rsk-node-01  -p 4444:4444 -p 50505:50505 rsk-node
```

# Any problems?
We hope our [Troubleshooting section](Troubleshooting) can help you!

