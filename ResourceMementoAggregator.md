# Resource / Memento Aggregator

The resource / memento aggregator component will serve raw resources (usually HTTP responses) from different sources, both local and remote. This component will be able to load resources given a URI from a variety of sources, including.

* Resources stored in local WARC/ARC files
* Remote WARC/ARC files fetched over via HTTP range
* Web resources from live servers
* Web resources from other archives, including via Memento API

Note that this component is not designed as an end-user API, but rather the lowest level component interacting with various archival sources and indexes.

## Theory of Operation

In the most general sense, web archiving involves mapping an HTTP request to an appropriate HTTP response to be played back. A successful process of finding such a response is as follows:

    Receive HTTP Request -> Lookup Request in an Index -> Fetch Response -> Send HTTP Response


### Receive HTTP Request

As input, the system can take a full http request, either sent per-formed the body of a `POST` command to the `<endpoint>/postreq` path or proxied explicitly, where the verb and current headers are assumed to be part of the request.

The pre-formed method allows for sending existing requests (essentially as WARC request records) and is recommended, but the direct method allows for more easier direct access and testing.

### Index Lookup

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

### Fetch Resource

The fetching resource stage uses the index to map an HTTP request to a URI which represents the response to be loaded.

Currently, two loaders are supported:

* WARC/ARC loader, which given a filename or URI and range, will attempt to load the HTTP response from WARC/ARC record.

* Live Web loader, which loads a response from a URL and returns it (proxies) it back as the desired response.

The Live web loader is used to load both 'live' original resources, as well as archived 'mementos' from an upstream archive.


### Sending HTTP Response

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

## Failovers and Timeouts

The resource aggregator also includes a flexible config for specifying multiple archive sources, timeouts and fallback sources.

For example, a configuration might include the following setup:

- Try ArchiveA and ArchiveB, with max timeout of X seconds
- Try ArchiveC, with max timeout of Y seconds

This would allow for several tiers of archives to be tried. If any or all archives in first tier fail, the next tier is tried, and so forth. This can allow for sophisticated configurations with different cacheing mechanisms to be used.
A very simple example would involve a single archive and failover to live web, eg.

- Try ArchiveA with max time out of X seconds
- Try Live Web with max timeout of Y seconds

## Example Configurations

The resource aggregator provides an extremely flexible config system, allowing different
aggregation handlers to be configured on different endpoints, as needed.

The following provides some example aggregation options which are covered by this system. The configuration are based on the reference implementation (Python) but can of course be created as needed.
The ``add_route`` function is used to add an aggregation handler to a specific route.

### Load WARCs stored locally in a single directory

Configure `/local` to lookup indexes in ``/myindexes/index.cdxj`` and load warcs from ``/mywarcs/``.

If a CDX line points to ``filename.warc.gz``, ``/mywarcs/filename.warc.gz`` is loaded

```
add_route('/local',
    DefaultResourceHandler(
        index_source=SimpleAggregator(
                        {'source': FileIndexSource('/myindexes/index.cdxj')}
                     ),
        warc_paths='/mywarcs/'
    )
)
```

### Multiple CDX and WARC Paths

Configure `/dirlocal` to lookup indexes in all cdx files in ``/myindexes/``, if not, found try
all cdx files in ``/myindexes2/``

If a match is found and there is a WARC ``filename.warc.gz``,
attempt to load warc from either
``/mywarcsA/filename.warc.gz`` then
``/mywarcsB/filename.warc.gz`` then from
``http://localhost:9000/warcserv/filename.warc.gz``
until one succeeds.


```
add_route('/dirlocal',
    DefaultResourceHandler(
        index_source=SimpleAggregator(
                        {'dir1': DirectoryIndexSource('/myindexes/'),
                         'dir2': DirectoryIndexSource('/myindexes2/'),
                        }
                     ),
        warc_paths=['/mywarcsA/', '/mywarcsB/', 'http://localhost:9000/warcproxy/']
    )
)
```

### Parameteric CDX and WARC lookup

Custom user-provided params can be used to select where to load the data.
In this example, ``user`` and ``coll`` params are used to select the directories
to use for CDX and WARC lookup.

Ex: `/userarchive?url=http://example.com/&closest=2016&param.source.user=foo&param.source.coll=bar`

Will result in a CDX search in directory ``/myindexes/foo/bar/`` and
WARC lookup in ``/mywarcs/foo/bar/``


```
add_route('/userarchive',
    DefaultResourceHandler(
        index_source=SimpleAggregator(
                        {'source': DirectoryIndexSource('/myindexes/{user}/{coll}/')}
                     ),
        warc_paths=['/mywarcs/{user}/{coll}/']
    )
)
```


### Memento Aggregation across several remote archives simultaneously

The archives specified are queried, and must return with a timeout of 5.0 secs
If an archives failes more than 3 times in 30 secs, it is skipped

Ex: /memento-archives?url=http://example.com/&closest=20140201

will lookup the closest resource to '20140201' in the 3 archives

```
add_route('/memento-archives',
    DefaultResourceHandler(
        index_source=GeventTimeoutAggregator(
            {'ia': MementoIndexSource.from_timegate_url('http://web.archive.org/web/'),
             'rhiz': MementoIndexSource.from_timegate_url('http://webenact.rhizome.org/vvork/', path='*'),
             'swa': MementoIndexSource.from_timegate_url('https://swap.stanford.edu/')
            },
            timeout=5.0, t_count=3, t_duration=30.0,
        )
    )
)
```

### Simultaneous Memento Aggregation across several remote archives

The archives specified are queried, and must return with a timeout of 5.0 secs
If an archives fails more than 3 times in 30 secs, it is skipped

Ex: ``/memento-archives?url=http://example.com/&closest=20140201``

will lookup the closest resource to '20140201' in the 3 archives


```
add_route('/memento-archives',
    DefaultResourceHandler(
        index_source=GeventTimeoutAggregator(
            {'ia': MementoIndexSource.from_timegate_url('http://web.archive.org/web/'),
             'rhiz': MementoIndexSource.from_timegate_url('http://webenact.rhizome.org/vvork/', path='*'),
             'swa': MementoIndexSource.from_timegate_url('https://swap.stanford.edu/')
            },
            timeout=5.0, t_count=3, t_duration=30.0,
        )
    )
)
```


### Complex Parametric Memento and Remote CDX Aggregation

Aggregate an IA web archive, as well as certain Archive-It collections based on specified user-defined parameters.

Ex: ``/ia-ait?url=http://example.com/&param.air.colls=1068|194&closest=20140201``

should find the closest copy of 'http://example.com/' in IA wayback, or AIT wayback collections 1068 or 194.

This uses the parametric capability of the resource aggregator as well as the filtering capability of the remote CDX server.

```
add_route('/ia-ait',
    DefaultResourceHandler(
        index_source=GeventTimeoutAggregator(
            {'ait': RemoteIndexSource('http://wayback.archive-it.org/cdx/search/cdx?url={url}&filter=filename:ARCHIVEIT-({colls})-.*',
                                      'http://wayback.archive-it.org/all/{timestamp}id_/{url}'),
             'ia': MementoIndexSource.from_timegate_url('http://web.archive.org/web/')
            },
            timeout=10.0,
        )
    )
)
```


### Sequential Lookup

In addition to concurrent lookups, it is possible to perform sequential lookup,
such that other sources are tried only if the first one fails.
An example for such a ``/failover`` route is below.

First, try the local archive (/myindexes/ and /mywarcs/) -- timeout after 1.0 second
Then, try a remote archive -- timeout after 5.0 seconds
Finally, attempt to load copy from live web -- timeout after 10.0 seconds

(Note that live web lookup can still fail if the remote server doesn't exist, or doesn't respond,
so it need not be the last entry in a fallback sequence)

```
add_route('/failover',
    HandlerSeq([
        DefaultResourceHandler(
            GeventTimeoutAggregator({'local': DirectoryIndexSource('/myindexes/')}, timeout=1.0),
            '/mywarcs/'
        ),

        DefaultResourceHandler(
            GeventTimeoutAggregator({'ia': MementoIndexSource.from_timegate_url('http://web.archive.org/web/')}, timeout=3.0)
        ),

        DefaultResourceHandler(
            GeventTimeoutAggregator({'live': LiveIndexSource()})
        )
    ])
)
```


### Index API Mode

While the default mode (``mode=resource``) in the above examples is to return the resource from the first index line, or a subsequent index line, until one succeeds, it is also possible to retrieve the underlying index used to load the resources.

This can be done by using the ``mode=index`` query param. For example, given the following configuration:

For example, given a sample configuration (with a local index at `testdata/iana.cdxj`)

```
sources = {
    'local': FileIndexSource(to_path('testdata/iana.cdxj')),
    'ia': MementoIndexSource.from_timegate_url('http://web.archive.org/web/'),
    'ait': MementoIndexSource.from_timegate_url('http://wayback.archive-it.org/all/'),
    'bl': MementoIndexSource.from_timegate_url('http://www.webarchive.org.uk/wayback/archive/'),
    'rhiz': MementoIndexSource.from_timegate_url('http://webenact.rhizome.org/vvork/', path='*')
}

add_route('/agg-index', DefaultResourceHanlder(GeventTimeoutAggregator(sources, timeout=5.0)))
```

Running the following query: 

`/agg-index?url=http://iana.org/&closest=20140126000000&limit=5&output=link`

could result in the following Memento TimeMap output (set by `output=link`)

```
<http://web.archive.org/web/20140126093743id_/http://iana.org/>; rel="memento"; datetime="Sun, 26 Jan 2014 09:37:43 GMT"; src="ia",
<file://iana.warc.gz:334:2258>; rel="memento"; datetime="Sun, 26 Jan 2014 20:06:24 GMT"; src="local",
<http://web.archive.org/web/20140123034755id_/http://iana.org/>; rel="memento"; datetime="Thu, 23 Jan 2014 03:47:55 GMT"; src="ia",
<http://web.archive.org/web/20140129175203id_/http://iana.org/>; rel="memento"; datetime="Wed, 29 Jan 2014 17:52:03 GMT"; src="ia",
<http://wayback.archive-it.org/all/20140107040552id_/http://iana.org/>; rel="memento"; datetime="Tue, 07 Jan 2014 04:05:52 GMT"; src="ait"
```

The same query with `output=cdxj` (the default):

```
org,iana)/ 20140126093743 {"url": "http://iana.org/", "mem_rel": "memento", "memento_url": "http://web.archive.org/web/20140126093743/http://iana.org/", "load_url": "http://web.archive.org/web/20140126093743id_/http://iana.org/", "source": "ia"}
org,iana)/ 20140126200624 {"offset": "334", "digest": "OSSAPWJ23L56IYVRW3GFEAR4MCJMGPTB", "status": "200", "url": "http://www.iana.org/", "length": "2258", "filename": "iana.warc.gz", "mime": "text/html", "source": "local"}
org,iana)/ 20140123034755 {"url": "http://iana.org/", "mem_rel": "prev memento", "memento_url": "http://web.archive.org/web/20140123034755/http://iana.org/", "load_url": "http://web.archive.org/web/20140123034755id_/http://iana.org/", "source": "ia"}
org,iana)/ 20140129175203 {"url": "http://iana.org/", "mem_rel": "next memento", "memento_url": "http://web.archive.org/web/20140129175203/http://iana.org/", "load_url": "http://web.archive.org/web/20140129175203id_/http://iana.org/", "source": "ia"}
org,iana)/ 20140107040552 {"url": "http://iana.org/", "mem_rel": "memento", "memento_url": "http://wayback.archive-it.org/all/20140107040552/http://iana.org/", "load_url": "http://wayback.archive-it.org/all/20140107040552id_/http://iana.org/", "source": "ait"}
```

This combines both local and remote resources. Of course, the local resource is only accessible via WARC.
In the timemap output, which requires a URL, this is reflected by setting the url to `file://iana.warc.gz:334:2258`
representing *file://filename:offset:length* from the CDX. This is experimental.

When not in index mode, this query would result in first attempting to load the first index line, then the next, etc.. until a resource succeeds.