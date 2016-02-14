## Resource / Memento Aggregator

The resource / memento aggregator component will serve raw resources from different sources, both local and remote. The aggregator will be able to load resources given a URI from a variety of sources, including but not limited to:

* Resources stored in local WARC/ARC files
* Remote WARC/ARC files fetched over via HTTP range
* Live Web Resources
* Memento API resources


### Resource API

The resource API would follow the familiar pattern of:

`/<collection name>/<timestamp>/<url>`

where `<collection name>` is pre-configured path for a collection, the `<url>` being the url to load, and the `<timestamp>` being the desired timestamp to load.

The response would be the full HTTP headers + payload returned as the HTTP response, with any metadata, such as WARC headers served in the HTTP headers.

For example, given a `coll1` defined to read from a WARC file, a resource request may appear as follows:

```
GET /coll1/http://example.com/

HTTP/1.0 200 OK
WARC-Version: 1.0
WARC-Type: response
WARC-Record-ID: <urn:uuid:6d058047-ede2-4a13-be79-90c17c631dd4>
WARC-Date: 2014-01-03T03:03:21Z
Content-Length: 1610
Content-Type: application/http; msgtype=response
WARC-Payload-Digest: sha1:B2LTWWPUOYAH7UIPQ7ZUPQ4VMBSVC36A
WARC-Target-URI: http://example.com?example=1
WARC-Warcinfo-ID: <urn:uuid:fbd6cf0a-6160-4550-b343-12188dc05234>
Link: <...>
Memento-Datetime: <...>


HTTP/1.1 200 OK
...
Content-Length: 1270
Connection: close
...

<!doctype html>
```

Note that the WARC headers would be served as the HTTP headers from the aggregator, and the appropriate Memento headers can also be added.

If the response is coming from the live web, then there would be no WARC headers. The live HTTP headers and response are still served as the HTTP response, which avoids any issues of header interpretation (such as restrictions to hop-by-hop headers).




### Failover and Timeouts

The aggregator will include a flexible config for specifying multiple archive sources, timeouts and fallback sources.

For example, a configuration might include the following setup:

- Try ArchiveA and ArchiveB, with max timeout of X seconds
- Try ArchiveC, with max timeout of Y seconds

This would allow for several tiers of archives to be tried. If any or all archives in first tier fail, the next tier is tried, and so forth. This can allow for sophisticated configurations with different cacheing mechanisms to be used.
A very simple example would involve a single archive and failover to live web, eg.

- Try ArchiveA with max time out of X seconds
- Try Live Web with max timeout of Y seconds

