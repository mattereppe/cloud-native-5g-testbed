# 5G testbed with otupy Connectors

This example shows how to embed monitoring agents in the 5G service and control them remotely while the service is running. An operator can start collecting traffic flows at the User Plane Function (UPF) and access logs at the HTTP server, then stop either monitor independently without interrupting the service.

Remote control makes use of OpenC2, a standard language for issuing commands to cybersecurity tools. We used our refenrence implementation [otupy](https://otupy.readthedocs.io/en/stable/), which includes the definition of actuator profiles for both network and file monitoring.

The 5G templates were enriched with the [Connector](https://otupy.readthedocs.io/en/stable/_autosummary/otupy.apps.connector.html), which is included in the UPF or HTTP deployment manifests. The Connector routes the command to the local actuator, which controls the monitoring agent. Additionally, we show how the remote controller (the **Producer**) send  commands to such Connectors. For specific configuration and deployment of the 5G testbed, see the [main branch README](https://github.com/mattereppe/cloud-native-5g-testbed/blob/main/README.md).

## Integrated actuators

| Testbed function | Actuator | What it monitors | Example Connector endpoint |
| --- | --- | --- | --- |
| UPF in the 5G core | [NFM – NetFlow Monitor](https://otupy.readthedocs.io/en/stable/profiles/nfm/index.html) | Traffic flows on a selected UPF interface | `testbed.example.org:30180` |
| HTTP server | [FCLM – File Collection Log Monitoring](https://otupy.readthedocs.io/en/stable/profiles/fclm/index.html) | HTTP access log entries | `testbed.example.org:30280` |

These examples assume that each Connector is exposed through a Kubernetes [NodePort Service](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport). Replace `testbed.example.org` with the DNS name or IP address of a cluster node reachable from the Producer. Replace `30180` and `30280` with the respective Services’ `nodePort` values.

## Start and stop monitoring

Once the Connectors are running, you can control both monitors without access to the Kubernetes API. Use the [NFM Producer](https://github.com/mattereppe/otupy/blob/main/examples/nfm_producer.py) and [FCLM Producer](https://github.com/mattereppe/otupy/blob/main/examples/fclm_producer.py) from the `main` branch of [otupy](https://github.com/mattereppe/otupy). Run the commands below from the **otupy repository root** with otupy installed.

```bash
python3 examples/nfm_producer.py --help
python3 examples/fclm_producer.py --help
```

To export monitoring data to an external [Logstash](https://www.elastic.co/logstash) instance, edit the `Collector` settings in each Producer script before starting the monitors. Replace `127.0.0.1` with the Logstash address reachable from the monitors and set each port to the corresponding Logstash input (NetFlow for `fprobe`, HTTP access logs for Filebeat). Keep `--server` and `--port` pointed at the Connector that receives the OpenC2 commands.

Start the monitors independently. The UPF example assumes the `fprobe` actuator and interface `eth0`. Use the probe deployed on your UPF and the interface carrying the traffic of interest.

```bash
# UPF traffic flows
python3 examples/nfm_producer.py --server testbed.example.org --port 30180 --probe fprobe --iface eth0 --start

# HTTP access logs
python3 examples/fclm_producer.py --server testbed.example.org --port 30280 --start
```

Each successful start prints `Started process:` followed by a monitor ID. Save both IDs. To stop a monitor, use the same Connector and probe, replacing the corresponding placeholder with its ID.

```bash
python3 examples/nfm_producer.py --server testbed.example.org --port 30180 --probe fprobe --stop "NFM_ID"
python3 examples/fclm_producer.py --server testbed.example.org --port 30280 --stop "FCLM_ID"
```

Stopping a monitor leaves the Connector running.

## Customise the monitoring configuration

The example Producers use a basic configuration. They expose a few options on the command line and set the remaining parameters in the Python code that builds the OpenC2 `start` command. To adapt the examples, edit that command in the relevant script.

For the full set of configuration options, see the profile definitions. Section 2 of each profile lists the targets and arguments available for each action.

- [NFM profile](https://otupy.readthedocs.io/en/stable/profiles/nfm/index.html) — See [Command Components](https://otupy.readthedocs.io/en/stable/profiles/nfm/2__command_components.html) to select interfaces, choose which flow fields to collect and configure the exporter.
- [FCLM profile](https://otupy.readthedocs.io/en/stable/profiles/fclm/index.html) — See [Command Components](https://otupy.readthedocs.io/en/stable/profiles/fclm/2__command_components.html) to select a log file, control how it is read and choose which fields to export.

To write your own Producer, see Section 6 of the [NFM](https://otupy.readthedocs.io/en/stable/profiles/nfm/6__examples.html) and [FCLM](https://otupy.readthedocs.io/en/stable/profiles/fclm/6__examples.html) profiles.
