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

****URI resolution**** is a fundamental process that involves directing requests to the appropriate identified entity. The standard approach typically entails resolving an **HTTP GET** request through content negotiation, enabling the selection of different representations of the desired resource.

A **PURL**, or persistent URL, serves as a permanent address for accessing web resources. To grasp the concept of PURLs, it's essential to first understand the concept of URL indirection (also known as URL redirect or URL forwarding). This practice involves providing a stable and fixed web address/URL that is configured to point to different content, which might undergo periodic modifications.

When a user accesses a PURL, they are automatically redirected to the current location of the resource. This means that when an author decides to relocate a page, they can easily update the PURL to direct it to the new location.
