# Starting P2Pool

The shell script below can be used to start the P2Pool daemon. A few points about the startup script:

* **The script is not run directly, it's used by a systemd service**
* It is configured to mine on the mini sidechain
* Substitute your own Monero wallet address for the *WALLET* variable
* The *MONERO_NODE* is the IP of a machine that hosts the Monero Blockchain i.e. runs the *monerod* daemon
* The *ZMQ_PORT* and *RPC_PORT* need to match what the *monerod* daemon's configuration
* The *P2P_DIR* is the directory where you have the P2Pool software installed

```
#!/bin/bash

# Monero daemon settings
MONERO_NODE="192.168.0.176"
ZMQ_PORT="20083"
RPC_PORT="20081"

# P2Pool settings
ANY_IP="0.0.0.0"
STRATUM_PORT=3333
P2P_PORT=37889
P2P_DIR="/opt/prod/p2pool"
WALLET="48wY74LjoNnvT8ZWJFHi6U6G3X5dCtk1YsQNSw7v9zcijE7JN2ucDEG"
LOG_LEVEL=0
IN_PEERS=10
OUT_PEERS=10
DATA_API_DIR="${P2P_DIR}/json"
P2P_LOG="${P2P_DIR}/p2pool.log"

USER=$(whoami)
if [ "$USER" != "root" ]; then
	echo "ERROR: Run the p2pool daemon as root, exiting.."
	exit 1
fi

./p2pool \
	--host ${MONERO_NODE} \
	--wallet ${WALLET} \
	--mini \
	--stratum ${ANY_IP}:${STRATUM_PORT} \
	--p2p ${ANY_IP}:${P2P_PORT} \
	--loglevel ${LOG_LEVEL} \
	--zmq-port ${ZMQ_PORT} \
	--rpc-port ${RPC_PORT} \
	--in-peers ${IN_PEERS} \
	--out-peers ${OUT_PEERS} \
	--data-api ${DATA_API_DIR} | tee -a ${P2P_LOG}
```

# Links

* [P2Pool on GitHub](https://github.com/SChernykh/p2pool/blob/master/README.md)