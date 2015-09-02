The solution is implemented in a form of PowerDNS Authoritative Server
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
pools:
    www-example:
        monitor: http
        monitor_params:
            use_ssl: true
            hostname: www.example.com
            url_path: /healthcheck?check_all=true
        lb_method: twrr 
        fallback: any
        max_addrs_returned: 2
        members:
            10.1.1.2:
                name: www1-dc1
                weight: 1
            10.1.1.3:
                name: www2-dc1
                weight: 1
            192.168.1.2:
                name: www3-dc2
                weight: 1
            192.168.1.3:
                name: www4-dc2
                weight: 1

globalnames:
    www.example.com:
        pool: www-example
        ttl: 1
```

polaris-topology.yaml
```yaml
datacenter1:
    - 172.16.1.0/24
datacenter2:
    - 10.1.1.0/16
```

Updating the configuration(involves the health tracker restart) does not impact the front-end DNS resolution and is seamless to the clients.
