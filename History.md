#### v0.3.0 (Sep-2015)
- Split Polaris Health and Polaris PowerDNS into two individual packages
- Polaris Health will now expose the internal health state table in a generic format(an addition to the Polaris PDNS distribution format), available in memcache under "polaris_health:generic_state" key
- Collapsed "tcp_connect" and "tcp_content" into a unified "tcp" monitor
- Collapsed "http_status" and "https_status" into a unified "http" monitor
- Added a new pool fallback option "nodata" - return a NOERROR response with no answer section data
- Improved Polaris Health shutdown mechanism  
- Improved logging, Polaris PDNS will now log into PowerDNS instead of syslog  
- Improved the configuration handling logic
  
#### v0.2.1 (June-2015)
- New optional pool parameter "max_addrs_returned" allows multiple A records to be returned in a DNS response
- New monitor "tcp_content" allows to [optionally]send text to a TCP socket, read response and perform regular expression matching
- Renamed monitor param "frequency" to "interval"

#### v0.1.0 (May-2015)
- Initial release