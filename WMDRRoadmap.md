# WMDR Roadmap

## Overview

This document provides a current status, issues and opportunities for WMDR.

## Current status

WMDR was approved in 2015 and has been in use by WMO OSCAR/Surface since its launch in 2016.

- TODO Jorg: provide summary of current uptake / metrics (12 months should be enough)
  - how many are using the M2M API?
  - how many are downloading WMDR as XML?

- TODO Tom/Thinesh: TT-WT survey results

## Issues with WMDR 1.0

### Model
- supports one schedule, which leads to confusion and does not permit to distinguish between schedule of observation, schedule for national reporting and schedule or international reporting
  - https://github.com/wmo-im/wmdr/issues/39
  - https://github.com/wmo-im/wmdr/issues/48
- use of ObservedLayer codelist currently not possible
  - https://github.com/wmo-im/wmdr/issues/44
- specification of wavelengths similarly to frequencies for remote sensing instruments
  - https://github.com/wmo-im/wmdr/issues/43
- specification of WMO RA for contacts not possible but useful / necessary for further downstream services
  - https://github.com/wmo-im/wmdr/issues/38
- Specification of instrumentation is relatively basic on not formalized at present. This will present a road block for gap analysis in future applications of metadata.
  - https://github.com/wmo-im/wmdr/issues/37 (issue deals specifically with vertical extent of observation and related instrument capabilities)
- Cardinality for GeopositioningMethodType is 0..1 at present, ignoring the possibility of using several. Cardinality needs to be extended to 0..*
  - https://github.com/wmo-im/wmdr/issues/32
- The element `officialStatus`, presently under 'Reporting' in WMDR1.0 is inconsistent with WMDS element 5-14 (ObservationStatus). A solution has been proposed by the former TT-WMD to create an element observationStatus under 'Deployment' of type ObservationStatusType (existing http://codes.wmo.int/wmdr/ObservationStatus) but this also requires a change of the model
  - https://github.com/wmo-im/wmdr/issues/31

### Representation

The current WMDR1.0 specification is modeled using UML with a resulting W3C XML Schema (XSD).  WMDR1.0 documents are realized using eXtensible Markup Language (XML).

Current international standards, industry best practices and technologies have moved to JavaScript Object Notation (JSON) as a representation.  JSON is compact/less verbose and the lingua franca for current software development in web and mobile applications.  Contrary to XML, JSON is extensible by default (allows for 'foreign' members/additional object properties).

## Opportunities

To lower the barrier to WMDR implementation, the following opportunities exist:

- implement a GeoJSON representation of WMDR 1.x for review and evaluation
- provide a crosswalk / gap analysis


## Next steps

The standard underpinning WMDR1.0 is ISO 19156:2011/OGC O&M. This standard is superseded by ISO19156:2022/OGC OMS. It is not impossible to continue with O&M for now, but it is unclear, how long the relevant XSD for O&M will still be maintained. Moreover, it is poor practice to rely on a canceled standard for an international exchange format.
