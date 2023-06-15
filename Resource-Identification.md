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

The practice of indirection proves beneficial as it ensures a consistent URL address for resources that are prone to change, such as due to version updates or ownership changes.

A concrete example of this practice can be observed in the utilization of purl.org URLs for identifying OBO Foundry resources. For instance, the URL "http://purl.obolibrary.org/obo/stato.owl" redirects to the latest release of the file, which can be found at "https://raw.githubusercontent.com/ISA-tools/stato/dev/releases/latest_release/stato.owl".

PURLs sharing a common prefix are organized into **domains**, each managed by a single maintainer. The maintainer has the authority to add new PURLs to the domain and make modifications to existing PURLs within that domain.

According to FAIR Principle A1, it is essential for (meta)data to be retrievable using its identifier. When the identifier itself is not a resolvable URL, **Identifier Resolution Services** are required. These services possess the capability to map an Internationalized Resource Identifier (IRI) to a specific location where the corresponding data can be accessed.


## Identifier Resolution services

### [purl.org](https://archive.org/services/purl/)

The PURL system is a service of the Internet Archive, which provides an interface to administer domain. For more information about the service, visit https://archive.org/services/purl/help

### [w3ids](https://w3id.org/)

W3IDs.org provides persistent identifiers for Linked Data resources. These identifiers can be used in DCAT to uniquely identify datasets and data services. This can help to improve the discoverability and interoperability of datasets and data services. W3IDs.org is an important part of the Linked Data ecosystem and plays a key role in making data more discoverable and interoperable.

Send a request to add a redirect to the [public-perma-id@w3.org](mailto:public-perma-id%40w3.org) mailing list. Make sure to include the URL that you want on [w3id.org](http://w3id.org/), the URL that you want to redirect to, and the HTTP code that you want to use when redirecting. An administrator will then create the redirect for you.

### [doi.org](https://doi.org/)

DOI.org is a digital identifier system that assigns unique and persistent identifiers to digital objects. These identifiers can be used to cite, share, and track digital objects across different platforms and systems. DOI.org identifiers can be used in DCAT to uniquely identify datasets and data services. This can help to improve the discoverability and interoperability of datasets and data services.

### [orcid.org](https://orcid.org)

ORCID (Open Researcher and Contributor ID) is a global, non-profit organization that provides a unique and persistent identifier for researchers. ORCID IDs are used to link researchers to their professional activities, such as publications, grants, and affiliations. This helps to ensure that researchers are properly credited for their work and that their work is more easily discoverable. ORCID is a valuable tool for researchers, and it is becoming increasingly important as the research landscape becomes more complex.

### [arxiv.org](https://info.arxiv.org/help/arxiv_identifier.html)

ArXiv identifiers are globally unique identifiers (GUIDs) assigned to scholarly articles submitted to the arXiv preprint server. These identifiers can be used in DCAT (Data Catalog Vocabulary) to uniquely identify authors and their publications. This can help to improve the discoverability and interoperability of research data.


### [Identifiers.org](https://identifiers.org]

The Identifiers.org Resolution Service provides consistent access to life science data using Compact Identifiers. Compact Identifiers consist of an assigned unique prefix and a local provider designated accession number (prefix:accession). The resolving location of Compact Identifiers is determined using information that is stored in the Identifiers.org [Registry](https://registry.identifiers.org/).