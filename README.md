<a className="gh-badge" href="https://datahub.io/core/media-types"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Super Nintendo games have an official media type, just as PDFs and JPEGs do. About 2,400 media types are registered, and three in four are 'application' formats; more than half are vendor-specific (the vnd. types). The official IANA list of media types (MIME types) with their registration pages and common file extensions, refreshed weekly.

## Data

The details of the Media Types and Media Subtypes are taken from the [official registry of Media Types](http://www.iana.org/assignments/media-types/media-types.xhtml) maintained by IANA. The file extensions come from the [list](https://github.com/apache/httpd/blob/trunk/docs/conf/mime.types) that the Apache web server uses, with a space between them where a type has several (`doc dot`). Until December 2026 this file showed only the last one.

## Preparation

The `media-types.csv` is processed using `scripts/process.py` script.

```
    pip install -r scripts/requirements.txt
    python scripts/process.py
```

## Automation

Up-to-date (auto-updates on weekly basis) media-types dataset could be found on the datahub.io:
https://datahub.io/core/media-types

## License

These data are made available under the Public Domain Dedication and License v1.0 whose full text can be found at: http://www.opendatacommons.org/licenses/pddl/1.0/
