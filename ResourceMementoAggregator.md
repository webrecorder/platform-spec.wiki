## Resource / Memento Aggregator

The resource / memento aggregator component will serve raw resources (usually HTTP responses) from different sources, both local and remote. This component will be able to load resources given a URI from a variety of sources, including.

* Resources stored in local WARC/ARC files
* Remote WARC/ARC files fetched over via HTTP range
* Web resources from live servers
* Web resources from other archives, including via Memento API

Note that this component is not designed as an end-user API, but rather the lowest level component interacting with various archival sources and indexes.

### Theory of Operation

In the most general sense, web archiving involves mapping an HTTP request to an appropriate HTTP response to be played back. A successful process of finding such a response is as follows:

    Receive HTTP Request -> Lookup Request in an Index -> Fetch Response -> Send HTTP Response


#### Receive HTTP Request

As input, the system can take a full http request, either sent per-formed the body of a `POST` command to the `<endpoint>/postreq` path or proxied explicitly, where the verb and current headers are assumed to be part of the request.

The pre-formed method allows for sending existing requests (essentially as WARC request records) and is recommended, but the direct method allows for more easier direct access and testing.

#### Index Lookup

When mapping a request to a response, the most common approach is to lookup an HTTP response by request url.
Thus, it is common for url based indexes to exist. (However, a different lookup system could also be implemented).

The resource aggregator supports the following index sources:
  * Local file-based CDX index
  * Redis zset index (in CDXJ format)
  * Memento TimeGate and TimeMap based indexes
  * Live Web (no index needed, implicit)

The aggregation aspect of this component can query multiple index sources to find the results and return a merged result.

If a desired timestamp is provided, the result is sorted in order closest to desired timestamp.

In the case of the 'live web', an 'identity index' entry is created, pointing to the original URI requested.

#### Fetch Resource

The fetching resource stage uses the index to map an HTTP request to a URI which represents the response to be loaded.

Currently, two loaders are supported:

* WARC/ARC loader, which given a filename or URI and range, will attempt to load the HTTP response from WARC/ARC record.

* Live Web loader, which loads a response from a URL and returns it (proxies) it back as the desired response.

The Live web loader is used to load both 'live' original resources, as well as archived 'mementos' from an upstream archive.


#### Sending HTTP Response

Once it has been identified, the full HTTP response is sent back in the body of the response from the resource / memento aggregator. This is to ensure that any HTTP headers are transmitted to the caller as is (and not interpreted by the resource aggregator), and any metadata about the response can be included separately. When the response was loaded from a WARC, the WARC record header are sent in the HTTP headers, and WARC payload is sent as the body. When response is from a live web source, the same format is used, and the `WARC-Target-URI` and `WARC-Date` headers are added.


The resource retrieval system would therefore accept a full HTTP request in order to produce an appropriate HTTP response resource.

To that end, it would receive a full HTTP request in the body of a POST request and return a full HTTP response in its response. This would allow for any metadata, such as WARC headers, do be included as needed.

### Example Request / Response

The following demonstrates a possible request and response to a `/live` endpoint.


*Option 1: Direct Request -- GET is sent to http://example.com/ *
```
GET /live?url=http://example.com/&closest=2016
```

The same request, but in pre-made request mode:

*Option 2: Pre-Made request -- Actual request is read form the body of the POST *
```
POST /live/postreq&closest=2016
Content-Length: ...
...
GET /
Host: example.com
```

The second method is preferred when sending a pre-made request from downstream user.

The response to both of these might be:

Response Headers:
```
WARC-Target-URI: http://example.com/
WARC-Target-Date: ...
WARC-Coll: live
Content-Length: ...
Content-Size: ...
```

Response Body:
```
HTTP/1.0
Content-Type: text/html
...
<!doctype>
```


Assuming the end-point was `/coll1` and represented an archive of WARCs, the response would be of
the same format, but contain actual WARC headers

Response Headers:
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
WARC-Coll: coll1
```

Response Body:
```
HTTP/1.0
Content-Type: text/html
...
<!doctype>
```

This approach allows the full HTTP response to be transmitted via a WARC record, either actual or implicitly created, without any loss of fidelity.

### Example Configurations

The following provides some example use cases which are covered by this system. The configuration are based on the reference implementation (Python) but can of course be created as needed.

#### Load WARCs stored locally in a single directory

This configures route `/local` to lookup CDX index from `/indexs/myindex.cdx` and lookup WARCs in `/mywarcs/`
If there is a match for `filename.warc.gz`, it will be loaded from `/mywarcs/filename.warc.gz`
```
add_route('/local', 
          DefaultResourceHandler(
               SimpleAggregator(
                   FileIndexSource('/indexes/myindex.cdxj')),
                   '/mywarcs/'))
```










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
