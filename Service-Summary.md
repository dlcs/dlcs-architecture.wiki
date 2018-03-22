# Services

In no particular order. Fix it up. Services should link to more detailed pages about each service.

## Presley

https://github.com/john-root/presley

Language: Python (Django + PostgreSQL)

Contact: John Root

### Summary: 

IIIF Presentation API CRUD server.

## Starsky

https://github.com/dlcs/starsky

Language: Python

Contact: John Root

### Summary: 

OCR normalisation and OCR creation. Takes existing hOCR, METS-Alto, or Google Vision OCR data, and transforms into simple JSON format with words and coordinates on S3. Can create new OCR via Google Vision. Provides APIs to return XYWH bounding boxes (when provided with a list of character offsets) and plaintext.

## Montague

https://github.com/digirati-co-uk/montague_processor

https://github.com/digirati-co-uk/montague_listener

Language: Python 3.x (with Spacy 2.x)

Contact: Matt

### Summary: 

Natural language processing. Montague takes IIIF canvases as input and outputs tagging W3C Web Annotations with Named Entities. Can optionally use custom vocabulary/patterns for matching. Uses Starsky to provide bounding boxes for search hits.

## Mathmos

https://github.com/dlcs/the-mathmos-server

Language: Java (with ElasticSearch)

Contact: Sarah Cox

### Summary

IIIF Content Search API and autocomplete. Indexes annotations and plaintext, via Pygar and Barbarella (see below). Uses Starsky to provide bounding boxes for search hits.

## Barbarella and Pygar

https://github.com/digirati-co-uk/mathmos-iris-integration

Language: Java

Contact: Sarah Cox

Parse plaintext (Barbarella) and W3C Web Annotations (Pygar) -- triggered via IRIS messages and then fetched from Starsky, and Elucidate respectively -- for indexing into Mathmos.

## Elucidate

https://github.com/dlcs/elucidate-server

Language: Java (with PostgreSQL)

Contact: Daniel Grant

### Summary

W3C and OA annotation server. Provides an extensive range of additional service API endpoints that go beyond the W3C Web Annotation Protocol.

## Tacsi

## Tacsi-UI

## Winston

Language: Python

Contact: John Root

### Redaction service

Remove or reinstate annotations or IIIF content. Provides APIs for FE applications to enqueue moderation items, or to act upon moderation items (via Winston-UI).

## Winston-UI

Language: Javascript

Contact: Adam M

### Summary

Front end management interface for working with items in Winston's queue. Primary user-facing tool for admins to redact or reinstate content.

## Sorting Room

Language: Javascript

Contact: Adam M

### Summary

The Sorting Room takes a IIIF manifest and provides a UI to cut that manifest up into smaller manifests and POST those Manifests to Presley. Can also POST to Omeka S.

## Meros

Language: Python

Contact: Matt

### Summary

Still proof of concept, and not deployed anywhere. Indexes IIIF Presentation API objects (Collections, Manifests) and builds a graph of their structure. Provides a 'within' service that can tell for any given point in the graph which objects are 'within' that object. Intended to be used to provide IIIF Content Search services on objects at a level higher than Manifest.
