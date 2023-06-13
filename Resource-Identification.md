The FAIR principles, under the Findability and the Accessibility chapters respectively, state that:

* F1. (Meta)data are assigned a globally unique and persistent identifier

* A1. (Meta)data are retrievable by their identifier using a standardized communications protocol

## Generating Resolvable URLs

In the context of FAIR data, resources on the web must have **unique**, **persistent**, and **resolvable** identifiers. In order to achieve the capability of persistence, it is necessary for the resource identifiers to comply to the [RFC 3986 IETF](https://datatracker.ietf.org/doc/html/rfc3986) standard for URIs (and IRIs, which are URI extended to cope with unicode). This means that it must comprise the following components:

* **scheme**: https
* **an authority**: [www.example.com](http://www.example.com/)
* **optionally a path**: /dataset-name/
* **a local identifier** (such as database accession number, such as P12133 from uniprot) or a globally unique identifier (such as a UUID or hash code).

##  Identifier Resolution - Enabling persistence through indirection