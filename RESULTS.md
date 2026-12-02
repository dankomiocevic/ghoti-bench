# Ghoti Benchmarks

These are the results of benchmarking Ghoti v0.4.0 on AWS EC2 with [ghoti-bench](README.md). Ghoti ran on a t4g.micro, a small Graviton instance with 2 cores and 1 GiB of memory, in **standard CPU credit mode**. The server was held at its baseline CPU for every measured second, so these are the numbers it can keep up for as long as it runs, not a burst. Every number on this page can be reproduced with the commands in [How to reproduce](#how-to-reproduce).

An earlier version of this page reported Ghoti v0.3.0 on a t4g.micro with unlimited CPU credits. Those runs let the server burst at full speed for the whole run, which a t4g.micro cannot sustain without paying for surplus credits, so they were removed.

## Summary

- **About 13,000 requests per second, sustained.** With 100 connections Ghoti served 13,221 memory reads and 13,600 counter increments per second, at 10-11% CPU, the most a t4g.micro gets without credits. Throughput stayed flat for all 30 minutes of every run.
- **Most answers in well under a millisecond.** With one connection, 99% of the requests got their answer in under 0.45 ms, and with 100 connections half of them in under 0.63 ms, measured on the client and including the network.
- **The CPU cap shows in the slowest requests.** About 1 request in 100 waited close to 80 ms at 100 connections. The cap pauses the server for short stretches, and a request that arrives during one waits for it to end.
- **Counters are as fast as memory reads.** An atomic counter that every connection shares sustained the same rate as reading a memory slot.
- **Every answer was right.** All 6 runs reported here finished with 0 errors over 80,013,127 requests, and every counter held exactly the increments it had to.

## How the setup works

Every session uses two EC2 instances that `scripts/ec2-bench.sh` creates for it and deletes when it is done. Ghoti runs alone on the small one. ghoti-bench, the load generator, runs on a much bigger one, so that the generator never runs out of CPU and the numbers are about Ghoti.

```mermaid
flowchart LR
    you["Your machine<br/>scripts/ec2-bench.sh"]
    subgraph aws["AWS us-west-2, one subnet in one availability zone"]
        gen["Generator<br/>c7g.xlarge, 4 cores<br/>ghoti-bench"]
        srv["Server<br/>t4g.micro, 2 cores, 1 GiB<br/>standard credits<br/>Ghoti v0.4.0"]
    end
    you -- "SSH: start the run, stream the log,<br/>download the results" --> gen
    you -- "SSH: install and start Ghoti" --> srv
    gen -- "1, 100 or 1000 TCP connections<br/>port 9090" --> srv
    gen -. "metrics every second<br/>port 9100" .-> srv
```

A session goes like this:

1. **Build.** The script builds ghoti-bench for the generator and downloads the released Ghoti binary for the server, checked against the release checksums.
2. **Launch.** It creates both instances in the same subnet, with a temporary key pair and a firewall that only lets your machine in over SSH and only lets the generator reach Ghoti. Keeping both in one zone means the network between them is as short as EC2 offers. The server starts in standard credit mode.
3. **Start Ghoti.** Ghoti starts on the server with the slots every scenario needs and its Prometheus metrics enabled.
4. **Run the matrix.** On the generator, ghoti-bench runs each scenario with 1, 100 and 1000 connections. Every connection is opened first and stays open. Each one sends a request, waits for the whole answer, checks it and only then sends the next one, so a connection never has more than one request in flight. A 30 second warm-up runs before every measurement and is not counted.
5. **Measure both sides.** The generator times every round trip, from sending a request until its whole answer is back, which includes the network. Every second it also reads Ghoti's metrics for the server CPU, memory and connected clients. Ghoti times every request it handles too, and those times are in the metrics the script downloads at the end.
6. **Collect and clean up.** The script downloads the results, Ghoti's log and the final metrics to your machine, then deletes both instances, the key pair and the firewall, also when the run fails.

## Why standard credits

A t4g.micro is a burstable instance. Its baseline is 10% of each of its 2 cores, and it earns 12 CPU credits an hour to run above that. In standard mode a new t4g starts with no credits, so once the few it earns during setup are spent, it runs at its baseline. In unlimited mode it can run at full speed for as long as it likes and the extra time is billed as surplus credits.

Benchmarking in standard mode measures what a t4g.micro can do for its normal price, all day. The burst is visible only in the first seconds of a warm-up, at up to 91,000 requests per second, and is over before the measurement starts.

## What was measured

Each connection waits for the answer to its request before it sends the next one, so the benchmark measures both how many requests per second Ghoti sustains and how long each request takes.

|Scenario |What every request does |Runs |
|---|---|---|
|memory-read |Reads a 36 byte value from a simple memory slot. |1 run of 30 minutes per connection count |
|counter-hot |Increments one atomic counter that every connection shares. |1 run of 30 minutes per connection count |
|counter-spread |Increments one of 100 atomic counters, chosen at random. |1 run of 30 minutes, 1 connection only |

Latency is given as percentiles: p50 is the time half of the requests stay under, p99 the time 99% of them stay under, and p99.9 the time all but one in a thousand stay under.

Not reported yet:

- **counter-hot with 1000 connections.** It ran for 30 minutes at 9,815 requests per second, but 1 of its 17,666,657 requests got no answer within the 5 second timeout, so the run does not count. Ghoti's own timer shows no request slower than 0.5 s in that session, so the wait happened outside the part of the request Ghoti times. It is being investigated.
- **counter-spread with 100 and 1000 connections.** The session was stopped during the 100 connection run.

## Throughput over time

Every run lasted 30 minutes. The average of each 5 minute stretch stays within a few percent of the run's average, so the throughput below is not an early burst followed by a decline.

|Run |0-5 min |5-10 |10-15 |15-20 |20-25 |25-30 |
|---|--:|--:|--:|--:|--:|--:|
|memory-read, 1 connection |2,025 |2,040 |1,972 |2,030 |1,850 |2,094 |
|memory-read, 100 connections |13,259 |13,183 |13,240 |13,187 |13,326 |13,131 |
|memory-read, 1000 connections |9,790 |9,763 |9,683 |9,730 |9,732 |9,785 |
|counter-hot, 1 connection |2,824 |2,903 |3,023 |2,925 |2,858 |2,712 |
|counter-hot, 100 connections |13,397 |13,653 |13,661 |13,661 |13,580 |13,647 |
|counter-spread, 1 connection |2,932 |2,979 |3,105 |3,014 |3,061 |2,959 |

Requests per second. The server CPU stayed at its 10% baseline from the first measured second to the last.

## Latency with one connection

With one connection Ghoti answers each request as soon as it arrives, so this is the fastest a client can get an answer. The times are measured on the client and include the network round trip between the two instances.

|Scenario |Requests per second |p50 ms |p90 ms |p99 ms |p99.9 ms |
|---|--:|--:|--:|--:|--:|
|memory-read |2,002 |0.313 |0.350 |0.442 |36.504 |
|counter-hot |2,874 |0.098 |0.202 |0.357 |58.622 |
|counter-spread |3,008 |0.083 |0.134 |0.283 |59.736 |

The two sessions got different pairs of instances, and the network between them sets most of the one connection round trip. That, not the slot type, is why the counter runs show a shorter median than the memory reads. The p99.9 of 36 to 60 ms is the CPU cap: about 1 request in 1000 arrives while the server is paused.

## Latency under load

With 100 connections the median answer still comes back in about 0.6 ms. Above the 90th percentile the CPU cap takes over: the requests that arrive while the server is paused wait for the pause to end, close to 80 ms.

|Scenario |Requests per second |p50 ms |p90 ms |p99 ms |p99.9 ms |Server CPU |
|---|--:|--:|--:|--:|--:|--:|
|memory-read |13,221 |0.626 |5.505 |77.660 |81.592 |10.5% |
|counter-hot |13,600 |0.528 |3.557 |78.184 |149.815 |11.3% |

## Many connections

With 1000 connections the median round trip is 82 ms. Ghoti is not slower per request, the server is at its CPU limit. It serves 9,747 memory reads per second, so 1000 clients that each keep one request waiting share that rate. Each one waits about 1000 / 9,747 = 103 ms for its turn, which matches the measured average of 102.6 ms.

|Scenario |Requests per second |p50 ms |p90 ms |p99 ms |p99.9 ms |Server CPU |
|---|--:|--:|--:|--:|--:|--:|
|memory-read |9,747 |82.379 |157.549 |238.551 |320.864 |10.3% |

Throughput with 1000 connections is lower than with 100, because the server spends part of its small CPU allowance on handling ten times as many connections.

## Time inside Ghoti

Ghoti measures every request itself, from the moment it has the complete request until the answer is written to the connection. That leaves out the network and the client, so it shows how much of the round trip is Ghoti. The numbers cover every request of each session: warm-ups, every connection count, and for the counter session also the 1000 connection run that did not count and the counter-spread run that was stopped.

|Session |Requests |Average |Under 50 µs |Under 1 ms |Under 50 ms |Under 100 ms |
|---|--:|--:|--:|--:|--:|--:|
|Memory reads |45,830,290 |148 µs |99.54% |99.74% |99.84% |99.98% |
|Counters |57,388,646 |792 µs |98.68% |99.04% |99.20% |99.83% |

Almost every request takes Ghoti less than 50 µs. Most of the rest land between 50 and 100 ms: the CPU cap paused the server while it was handling them, and those pauses make up most of the average. Pauses catch more counter requests than memory reads. A likely reason is that every counter-hot request waits for the same slot, so a pause that hits one request also holds up the ones queued behind it.

## Correctness checks

A fast answer only counts if it is right. Every memory read is compared byte by byte with the value the slot holds, and all of them matched. The value of a counter changes on every request, so counters are checked after the run: a counter has to hold exactly the number of increments the benchmark counted, warm-up included, otherwise some were lost or applied twice.

|Scenario |Connections |Result |
|---|--:|---|
|counter-hot |1 |Passed. The counter matched all 5,465,442 increments. |
|counter-hot |100 |Passed. The counter matched all 24,966,273 increments. |
|counter-spread |1 |Passed. The counters matched all 5,504,151 increments. |

## How to reproduce

1. Install the AWS CLI v2 with credentials for an account that has a default VPC in the region, plus Go, ssh, scp and curl.
2. Clone ghoti-bench and run the command of the session you want to repeat from its root. The script benchmarks Ghoti v0.4.0 on a t4g.micro in standard credit mode by default.
3. The script creates both instances, runs the benchmark, downloads everything to `results/ec2-<timestamp>/` and deletes every resource it created, also when it fails. The memory session takes about 1 hour 40 minutes, the counter session about 3 hours 20 minutes.
4. Compare your `summary.csv` with [All results](#all-results). The time inside Ghoti is in `server/metrics-final.txt`, under `ghoti_request_duration_seconds`.

|Session |Command |
|---|---|
|Memory reads |`AWS_REGION=us-west-2 scripts/ec2-bench.sh --repetitions 1 --duration 30m` |
|Counters |`AWS_REGION=us-west-2 scripts/ec2-counter-bench.sh --repetitions 1 --duration 30m` |

Both run one repetition of 30 minutes after a 30 second warm-up for every connection count. Both sessions used a build of ghoti-bench from commit eb4ec52 with the changes to `scripts/ec2-bench.sh` that made standard credits and v0.4.0 the defaults.

Latency with one connection depends on the network between the two instances you get, so expect a different round trip than the one here. The time inside Ghoti does not depend on it.

## How the results were obtained

- **Hosts.** Two instances in the same subnet of us-west-2a, on Amazon Linux 2023. The server is a t4g.micro (2 Graviton2 cores, 1 GiB) in standard CPU credit mode, so it runs at its baseline of 10% per core once its few credits are spent. The load comes from a c7g.xlarge (4 Graviton3 cores), much bigger than the server so the benchmark is not what is being measured.
- **Server.** The released Ghoti v0.4.0 binary for linux/arm64, checked against the release checksums, with log level warn and metrics enabled. It has simple memory slots 000-099, atomic counters 100-199 and token buckets 200 and 300-399.
- **Load.** Every connection is opened before the run and stays open. Requests and their expected answers are prepared before the run, so the benchmark does no work per request beyond sending it and checking the answer. A 30 second warm-up runs first and is not measured. It also uses up the credits the server earned during setup.
- **Latency.** Every round trip is recorded on the client in a histogram with 3 significant digits. The maximum is exact. The time inside Ghoti comes from Ghoti's Prometheus histogram, whose buckets start at 50 µs.
- **Validity.** A run only counts if every connection stayed open for the whole run, there were no errors at all, the correctness checks passed and the benchmark used less than 80% of its CPU.

## All results

Ghoti v0.4.0 on a t4g.micro in standard credit mode. One run of 30 minutes for every case. Memory reads are from session `ec2-20261201T011954Z`, counters from `ec2-20261202T042720Z`.

|Scenario |Connections |Requests |Requests per second |p50 ms |p90 ms |p99 ms |p99.9 ms |max ms |Server CPU |Errors |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
|memory-read |1 |3,603,765 |2,002 |0.313 |0.350 |0.442 |36.504 |77.605 |4.1% |0 |
|memory-read |100 |23,797,867 |13,221 |0.626 |5.505 |77.660 |81.592 |401.361 |10.5% |0 |
|memory-read |1,000 |17,543,977 |9,747 |82.379 |157.549 |238.551 |320.864 |561.161 |10.3% |0 |
|counter-hot |1 |5,173,353 |2,874 |0.098 |0.202 |0.357 |58.622 |148.231 |4.2% |0 |
|counter-hot |100 |24,479,436 |13,600 |0.528 |3.557 |78.184 |149.815 |397.140 |11.3% |0 |
|counter-spread |1 |5,414,729 |3,008 |0.083 |0.134 |0.283 |59.736 |76.239 |4.1% |0 |
