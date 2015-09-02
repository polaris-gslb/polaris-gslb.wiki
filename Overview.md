The solution is implemented in a form of PowerDNS authoritative server
enhancement and consists of:

1) Polaris health - takes in a configuration dictionary specifying pools
of backend servers, associated health checks etc., builds a health state
table, iterates over it periodically and issues health probes that get
processed asynchronously by a pool of worker processes, communication
between the central synchronization process and the workers is
via multiprocessing.Queue(). State information is propagated into a shared
memory(memcache). Runs as a daemon.

2) Polaris PDNS - PowerDNS Remote Backend JSON-API plugin, performs DNS
query distribution according to the health state(sync-ed periodically from
memcache) and the load balancing algorithm selected.

![](overview.jpg)

Configuration example:

polaris-lb.yaml
```yaml
globalnames:
    www.example.com:
        pool: www
        ttl: 1

pools:
    www:
        fallback: any
        lb_method: twrr
        max_addrs_returned: 2
        members:
            172.16.1.1:
                name: www1-dc1
                weight: 3
            10.1.1.2:
                name: www2-dc2
                weight: 2
            10.1.1.1:
                name: www3-dc2
                weight: 3
        monitor: http
        monitor_params:
            hostname: www.example.com
            url_path: /healthcheck?check_all=1
            port: 81
            frequency: 5
            timeout: 1
```

polaris-topology.yaml
```yaml
datacenter1:
    - 172.16.1.0/24
datacenter2:
    - 10.1.1.0/16
```

Updating the configuration(involves the health tracker restart) does not impact the front-end DNS resolution and is seamless to the clients.
