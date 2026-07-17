## 🔬 Benchmark: OpenLDAP vs OpenDJ

Reference links:
* [The latest benchmark run](https://github.com/OpenIdentityPlatform/OpenDJ/actions/runs/28785164583)
* [Online benchmark history](https://github.com/OpenIdentityPlatform/OpenDJ/actions/workflows/benchmark.yml)
* [GitHub Actions workflow definition](https://github.com/OpenIdentityPlatform/OpenDJ/blob/master/.github/workflows/benchmark.yml)
* [JMeter load profile & data](https://github.com/OpenIdentityPlatform/OpenDJ/tree/master/.github/benchmark)

> [!NOTE]
> you need to be signed in to GitHub

## 🔬 Benchmark: OpenLDAP vs OpenDJ

### Versions

| Server | Version | Image |
|---|---|---|
| **OpenLDAP** | `@(#) $OpenLDAP: slapd 2.6.10+dfsg-1 (May 29 2025 23:41:48) $` | `vegardit/openldap:latest` |
| **OpenDJ** | `5.1.2.0802aa4081e1c175c40bde1af59439a20fcc5670` | `openidentityplatform/opendj:latest` |

### Totals (all operations, ADMIN_CONNECT excluded by the plan label)

| Server | Throughput (tests/s) | Mean (ms) | Samples | Errors |
|---|--:|--:|--:|--:|
| **OpenLDAP** | 1183.2 | 168.7 | 354870 | 0 |
| **OpenDJ** | 3124.3 | 63.7 | 940370 | 0 |

### Per-operation latency

| Operation | mean ms OpenLDAP | mean ms OpenDJ | p99 ms OpenLDAP | p99 ms OpenDJ | err OpenLDAP | err OpenDJ |
|---|--:|--:|--:|--:|--:|--:|
| ADD | 52 | 62.6 | 350 | 132 | 0 | 0 |
| SEARCH | 20.5 | 55.4 | 259 | 123 | 0 | 0 |
| COMPARE | 12.1 | 53.8 | 105 | 121 | 0 | 0 |
| MODIFY | 33.2 | 54.5 | 129 | 122 | 0 | 0 |
| BIND | 973.6 | 86.1 | 1144 | 219 | 0 | 0 |
| DELETE | 37.9 | 65.9 | 254 | 141 | 0 | 0 |
| READD | 51.1 | 67.7 | 353 | 138 | 0 | 0 |

### Total throughput (tests/s, higher is better)

_Per-operation throughput is not charted: every op runs once per loop iteration, so each
op's throughput just equals the loop rate. The meaningful throughput is the aggregate._

![Total throughput (tests/s)](https://quickchart.io/chart?w=500&h=320&c=%7B%22type%22%3A%22bar%22%2C%22data%22%3A%7B%22labels%22%3A%5B%22OpenLDAP%22%2C%22OpenDJ%22%5D%2C%22datasets%22%3A%5B%7B%22label%22%3A%22tests%2Fs%22%2C%22backgroundColor%22%3A%5B%22%234e79a7%22%2C%22%23f28e2b%22%5D%2C%22data%22%3A%5B1183.2%2C3124.3%5D%7D%5D%7D%2C%22options%22%3A%7B%22legend%22%3A%7B%22display%22%3Afalse%7D%2C%22title%22%3A%7B%22display%22%3Atrue%2C%22text%22%3A%22Total%20throughput%20%28tests%2Fs%29%22%7D%7D%7D)

### p99 latency per operation (ms, lower is better)

_🟦 OpenLDAP · 🟧 OpenDJ — grouped bars per operation._

![p99 latency per operation (ms)](https://quickchart.io/chart?w=900&h=400&c=%7B%22type%22%3A%22bar%22%2C%22data%22%3A%7B%22labels%22%3A%5B%22ADD%22%2C%22SEARCH%22%2C%22COMPARE%22%2C%22MODIFY%22%2C%22BIND%22%2C%22DELETE%22%2C%22READD%22%5D%2C%22datasets%22%3A%5B%7B%22label%22%3A%22OpenLDAP%22%2C%22backgroundColor%22%3A%22%234e79a7%22%2C%22data%22%3A%5B350%2C259%2C105%2C129%2C1144%2C254%2C353%5D%7D%2C%7B%22label%22%3A%22OpenDJ%22%2C%22backgroundColor%22%3A%22%23f28e2b%22%2C%22data%22%3A%5B132%2C123%2C121%2C122%2C219%2C141%2C138%5D%7D%5D%7D%2C%22options%22%3A%7B%22title%22%3A%7B%22display%22%3Atrue%2C%22text%22%3A%22p99%20latency%20per%20operation%20%28ms%29%22%7D%7D%7D)


### Notes

- `BIND` is the measured **user authentication** (`test=sbind`, single bind/unbind on its
  own connection) as `mail=u_<n>,ou=People` with the password set by `MODIFY`. The admin
  connection bind (`ADMIN_CONNECT`) is cached once per thread and excluded from these results.
- `MODIFY` sends the password in cleartext; each server hashes it on write with the **same
  scheme (`{SSHA}`, Salted SHA-1)** — OpenLDAP via the ppolicy hash-cleartext overlay, OpenDJ
  via its Salted SHA-1 default scheme — so `BIND` authentication is compared on equal footing.
- Full interactive JMeter HTML dashboards are attached as the `jmeter-reports` artifact.