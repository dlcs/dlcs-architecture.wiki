# Services

In no particular order. Fix it up.

## Presley

Language: Python (Django + PostgreSQL)

Contact: John Root

### Summary: 

IIIF Presentation API CRUD server.

## Starsky

Language: Python

Contact: John Root

### Summary: 

OCR normalisation and OCR creation. Takes existing hOCR, METS-Alto, or Google Vision OCR data, and transforms into simple JSON format with words and coordinates on S3. Can create new OCR via Google Vision. Provides APIs to return coordinates and plaintext.

## Montague

https://github.com/digirati-co-uk/montague_processor

https://github.com/digirati-co-uk/montague_listener

Language: Python 3.x (with Spacy 2.x)

Contact: Matt

### Summary: 

Natural language processing. Montague takes IIIF canvases as input and outputs tagging W3C Web Annotations with Named Entities. Can optionally use custom vocabulary/patterns for matching.