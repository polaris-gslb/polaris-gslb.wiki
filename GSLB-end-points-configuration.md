## /opt/polaris/etc/polaris-lb.yaml

### Monitors

Synopsis:
```yaml
pools:
  test_pool1:
    monitor: http
    monitor_params: 
      path: /health.html 
      interval: 30
```

Monitors can have parameters:
```yaml
monitor_params: 
  key1: value1 
  key2: value2
```  

Common optional params:
- interval: how often perform a probe, seconds, min: 1, max: 3600
- timeout: timeout to set on a socket, seconds, min: 0.1, max: 5
- retries: how many times to retry before declaring the member DOWN, min: 0, max: 5

#### http
Perform HTTP(S) GET, succeeds if response HTTP status is 200

monitor_params:
- optional:
 - interval: default 10
 - timeout: default 2
 - retires: default 2
 - use_ssl: whether to use SSL, default is `false`
 - url_path: url path to request, appended after the member's IP address, default is `/`.
 - hostname: hostname to supply in HTTP `Host:` header, when using SSL this will also be supplied in SNI, default is none.
 - port: port number to use, integer between 1 and 65535, if value is not provided, port 80 will be used with `use_ssl` set to `false`, port 443 will be used with `use_ssl` set to 'true'

Example:
```yaml
pools:
  example1:
    monitor: http
    monitor_params:
      use_ssl: true
      hostname: www.example.com
      url_path: /health.html
      interval: 30
```

#### tcp
Perform a TCP connect, [optionally]send text, read response, succeeds if a reg exp pattern match occurs. 

monitor_params:
- optional:
 - interval: default 10
 - timeout: default 1
 - retires: default 2
 - send_string: a string to send after connecting a socket
 - match_re: a reg exp to match in response (the reg exp compiles with re.IGNORECASE flag set)
- required:
 - port: port number, integer between 1 and 65535

Example:
```yaml
pools:
  example1:
    monitor: tcp
    monitor_params:
      port: 2222
      timeout: 0.1
      match_re: up
```
