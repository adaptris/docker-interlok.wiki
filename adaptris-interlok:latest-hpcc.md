## Running

```
docker run --rm -it -p 8080:8080 -p 7100:7100 adaptris/interlok:latest-hpcc
```
see https://github.com/adaptris-labs/interlok-hpcc-docker for a full self-contained example.

## Config

```
<standalone-producer>
  <unique-id>spray-to-thor</unique-id>
  <connection class="dfuplus-connection">
    <unique-id>dfuplus-connection</unique-id>
    <dfuplus-command>/usr/bin/dfuplus</dfuplus-command>
    <server>http://${server.ip}:8010</server>
    <source-ip>${source.ip}:7100</source-ip>
  </connection>
  <producer class="spray-to-thor">
    <destination class="configured-produce-destination">
      <destination>interlok::csv::data</destination>
    </destination>
    <cluster>mythor</cluster>
    <format>CSV</format>
    <max-record-size>8192</max-record-size>
  </producer>
</standalone-producer>
```
