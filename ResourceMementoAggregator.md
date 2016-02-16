## Resource / Memento Aggregator

The resource / memento aggregator component will serve raw resources from different sources, both local and remote. The aggregator will be able to load resources given a URI from a variety of sources, including but not limited to:

* Resources stored in local WARC/ARC files
* Remote WARC/ARC files fetched over via HTTP range
* Live Web Resources
* Memento API resources


The aggregator will receive as input an HTTP request and return the most appropriate HTTP response for that input.

### Resource API

The resource retrieval API would allow a flexible system for mapping an HTTP request to an HTTP response.

To that end, it would receive a full HTTP request in the body of a POST request and return a full HTTP response in its response. This would allow for any metadata, such as WARC headers, do be included as needed.

The end-point would be a pre-defined collection path, which would be set as part of the config for this component.
For example, with a `coll1` path configured, a request might be sent as follows:

```
POST /coll1
WARC-Target-URI: http://example.com/
Content-Length: ...
Content-Size: ...

GET / HTTP/1.0
Host: example.com
....
```


The response received might be:

```
HTTP/1.0 200 OK
WARC-Version: 1.0
WARC-Type: response
WARC-Record-ID: <urn:uuid:6d058047-ede2-4a13-be79-90c17c631dd4>
WARC-Date: 2014-01-03T03:03:21Z
Content-Length: 1610
Content-Type: application/http; msgtype=response
WARC-Payload-Digest: sha1:B2LTWWPUOYAH7UIPQ7ZUPQ4VMBSVC36A
WARC-Target-URI: http://example.com
WARC-Warcinfo-ID: <urn:uuid:fbd6cf0a-6160-4550-b343-12188dc05234>


HTTP/1.1 200 OK
...
Content-Length: 1270
Connection: close
...

<!doctype html>
...
```

Note that the standard WARC headers would be served as the HTTP headers from the aggregator, and HTTP headers as part of the POST request.

If the response is coming from the live web, the WARC headers can be generated on the fly, or there can be no WARC headers at this stage. The live HTTP headers and response are still served as the HTTP response, which avoids any issues of header interpretation (such as restrictions to hop-by-hop headers).

### Url Index API/CDX Server API

In addition to the resources API, the system will also include an index API for retrieving information about resources, but not actual resources. This API has been traditional known as the 'CDX server API' but will include any url index listing, such as Memento TimeMap sources. The Resource API may use this API internally to perform the lookup.

Examples:

`GET /coll1/index?url=http://example.com/`

Return a listing sorted by closest date:

`GET /coll1/index?url=http://example.com/&closest=2015`

*TODO: add more formal definition based on previous work in this area*


### Failover and Timeouts

The aggregator will include a flexible config for specifying multiple archive sources, timeouts and fallback sources.

For example, a configuration might include the following setup:

- Try ArchiveA and ArchiveB, with max timeout of X seconds
- Try ArchiveC, with max timeout of Y seconds

This would allow for several tiers of archives to be tried. If any or all archives in first tier fail, the next tier is tried, and so forth. This can allow for sophisticated configurations with different cacheing mechanisms to be used.
A very simple example would involve a single archive and failover to live web, eg.

- Try ArchiveA with max time out of X seconds
- Try Live Web with max timeout of Y seconds

