# Services

In no particular order, and a work in progress.

## DLCS Imagey / Orchestrator

Language: .NET

Contact: Adam Christie

### Summary

Provides image ingest, image conversion, thumbnail generation, 'named query' manifests, orchestration and caching of images, etc. IIIF Image API services on all DLCS projects are provided by Imagey/Orchestrator. Uses jp2iser (https://github.com/john-root/jp2iser) for image conversion.

Original documentation, now in need of an update:
https://dlcs.gitbooks.io/book/content/

## Iris

https://github.com/digirati-co-uk/iris4j  (Java)

https://github.com/john-root/iris (Python)

Contact: John Root / Daniel Grant

### Summary

Iris is not a service as such, but rather an AWS SNS topic, and multiple subscribed SQS queues. Services on the DLCS use one of two libraries (above) to pull messages/jobs from the queue. Service integration between DLCS services is driven by Iris as message bus.

Iris codebase recently enhanced to provide more granular configuration information that can be used to configure DLCS services on a per-canvas or per-session basis.

## Presley

https://github.com/john-root/presley

Language: Python (Django + PostgreSQL)

Contact: John Root

### Summary: 

IIIF Presentation API CRUD server.

Recent updated include JWT for auth, and a new non-RESTful API to enable enriching of IIIF Presentation API resources that the DLCS does not 'own'.

## Starsky

https://github.com/dlcs/starsky

Language: Python

Contact: John Root

### Summary: 

OCR normalisation and OCR creation. Takes existing hOCR, METS-Alto, or Google Vision OCR data, and transforms into simple JSON format with words and coordinates on S3. Can create new OCR via Google Vision. Provides APIs to return XYWH bounding boxes (when provided with a list of character offsets) and plaintext.

Recent enhancements include support for new Presley APIs and auth model.

## Montague

https://github.com/digirati-co-uk/montague_processor

https://github.com/digirati-co-uk/montague_listener

Language: Python 3.x (with Spacy 2.x)

Contact: Matt

### Summary: 

Natural language processing. Montague takes IIIF canvases as input and outputs tagging W3C Web Annotations with Named Entities. Can optionally use custom vocabulary/patterns for matching. Uses Starsky to provide bounding boxes for search hits.

Recent updates include much more granular configuration, support for the new Presley APIs, and extensive use of Spacy 2.x pipelines for internal processing workflow.


## Mathmos

https://github.com/dlcs/the-mathmos-server

Language: Java (with ElasticSearch)

Contact: Sarah Cox

### Summary

IIIF Content Search API and autocomplete. Indexes annotations and plaintext, via Pygar and Barbarella (see below). Uses Starsky to provide bounding boxes for search hits.

Updated for new Presley APIs.

## Barbarella and Pygar

https://github.com/digirati-co-uk/mathmos-iris-integration

Language: Java

Contact: Sarah Cox

Parse plaintext (Barbarella) and W3C Web Annotations (Pygar) -- triggered via IRIS messages and then fetched from Starsky, and Elucidate respectively -- for indexing into Mathmos. Barbarella also posts a new search service to a manifest once every canvas in that manifest has been indexed by Mathmos.

## Elucidate

https://github.com/dlcs/elucidate-server

Language: Java (with PostgreSQL)

Contact: Daniel Grant

### Summary

W3C and OA annotation server. Provides an extensive range of additional service API endpoints that go beyond the W3C Web Annotation Protocol. See: https://github.com/dlcs/elucidate-server/blob/master/USAGE.md

Getty funded work has added support for an authentication and authorisation model.

## Tacsi

https://github.com/john-root/tacsi

Language: Python (ElasticSearch)

Contact: John Root

### Summary

Manages 'topics' on IDA. Has API operations to create new topics, merge existing topics, delete existing topics,  bulk update existing annotations in Elucidate, and export rules (as a CSV in S3) for Montague to use in tagging new canvases. Topic index also used by Omeka S (for IDA) for topic class/topic types pages.

A lightweight non-hierarchical taxonomy manager.

## Tacsi-UI

https://github.com/digirati-co-uk/tacsi-ui

Language: JS

Contact: Adam M

### Summary

Provides user interface for Tacsi, and calls Tacsi APIs for topic management.

## Winston

https://github.com/digirati-co-uk/winston

Language: Python

Contact: John Root

### Redaction service

Remove or reinstate annotations or IIIF content. Provides APIs for FE applications to enqueue moderation items, or to act upon moderation items (via Winston-UI). See: https://github.com/digirati-co-uk/winston/wiki

Can automatically redact content in response to queue messages, or await human moderation.

## Winston-UI

https://github.com/digirati-co-uk/winston-ui

Language: Javascript

Contact: Adam M

### Summary

Front end management interface for working with items in Winston's queue. Primary user-facing tool for admins to redact or reinstate content.

## Sorting Room

https://github.com/dlcs/sorting-room

N.B. Branch deployed is based on the alpha-mint branch, _not_ master.

Language: Javascript

Contact: Adam M

### Summary

The Sorting Room takes a IIIF manifest and provides a UI to cut that manifest up into smaller manifests and POST those Manifests to Presley. Can also POST to Omeka S.

Updated with support for new Presley API and JWT for auth.

## IDA Manifest Proxy

https://github.com/digirati-co-uk/ida-manifest-proxy

Language: Python (Flask)

Contact: Matt

### Summary:

Proxies the 'named query' manifests provided by DLCS Orchestrator, decorates with some IDA specific metadata (taken from a CSV), and returns the manifests as a collection that is used by Sorting Room (https://manifests.dlcs-ida.org/rollcollection). Also has endpoints for cached top level IIIF Collection for all manifests in Presley (https://manifests.dlcs-ida.org/top) and cache bypassing/cache refreshing top level IIIF Collection (https://manifests.dlcs-ida.org/refreshtop).

Updated with Dynamo DB and enhancements to support user driven upload of content for IDA.

## Brilleaux

https://github.com/digirati-co-uk/brilleaux

Language: Python (Flask)

Contact: Matt

### Summary:

Proxies W3C Web Annotations from Elucidate, and returns them as basic OpenAnnotation annotation lists that can be embedded in IIIF Presentation API 2.x manifests as otherContent, and which have been tested to work with Mirador. Montague POSTs Brilleaux URIs as otherContent to IIIF Canvases when each canvas has been tagged during named entity recognition.

Recent updates for latest Mirador, with support for multi-target OA annotations, and a wider range of W3C input formats.

## IDA Mirador Proxy

https://github.com/digirati-co-uk/ida-mirador-proxy

Language: Python (Flask) 

Contact: Matt

### Summary

Provides a containerised instance of Mirador on IDA which can accept manifest and canvas URIs as URI parameters and render Mirador with the relevant manifest and canvas loaded.

## IDA IIIF Bookmarks

https://github.com/digirati-co-uk/ida-iiif-bookmarks

Language: Python (Flask)

Contact: Matt

### Summary

Returns user bookmarking annotations (in Elucidate) as a IIIF Collection. Deployed on IDA, but not linked anywhere from Omeka site UI pending UX work.


## IDA Annotation Listener

https://github.com/digirati-co-uk/ida-annotation-topics

Language: Python

Contact: Matt

## Summary

Decorates Elucidate annotations (via Iris listening) with IDA topic uris which are inferred from the annotation JSON body. N.B. deploy status unclear, this was only a stop-gap temporary service.

## Trolls (IDA)

https://github.com/john-root/trolls

Language: Python

Contact: John Root

## Summary

Annotates IIIF Presentation API contact (created via the Sorting Room) with their Microfilm Series and Microfilm Roll, so that Roll and Series are available (as topics) in IDA for aggregation of manifests by source.

Lightweight metadata-to-annotation proof of concept.

## IDA Topic Collection

https://github.com/digirati-co-uk/ida-topic-collection

Language: Python (Flask)

Contact: Matt

### Summary

Lightweight proxy (on the Brilleaux model) that returns IDA Topics as IIIF Collections. Uses asynchronous code for efficient use of Elucidate backend.


## IDA Activity Streams

https://github.com/digirati-co-uk/ida-activity-streams

Language: Python (Flask + Redis) 

Contact: Matt

### Summary

Provides IIIIF Collections (e.g. from the IDA Manifest Proxy) as Activity Streams for IIIF Discovery. _Not deployed on IDA yet._

## Omeka-S Modules

https://github.com/digirati-co-uk/omeka-modules

Language: PHP

Contact: Gary Tierney / Stephen Fraser

### Summary:

Assorted Omeka S modules for interaction with Elucidate, import of IIIF content, import of capture modules, rendering of Omeka front-end/themes, etc.


## Meros

Language: Python

Contact: Matt

### Summary

Still proof of concept, and not deployed anywhere. Indexes IIIF Presentation API objects (Collections, Manifests) and builds a graph of their structure. Provides a 'within' service that can tell for any given point in the graph which objects are 'within' that object. Intended to be used to provide IIIF Content Search services on objects at a level higher than Manifest.
