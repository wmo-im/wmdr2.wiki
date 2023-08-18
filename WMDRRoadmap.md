# WMDR Roadmap

Authors: Tom Kralidis (Chair ET-Metadata, Chair TT-WISMD), Jörg Klausen (co-Chair ET-Metadata, Chair TT-WIGOSMD, Chair ET-ACDM)

## Stakeholders
As per the WIGOS Manual, all Members are required to document their surface-based assets used for international exchange of data in OSCAR/Surface. In addition, the space-based segment operated by Members and multi-lateral organizations is also in scope for the WIGOS metadata standard. The list of stakeholders is extensive and includes inter alia the organizations and bodies represented by members of the TT-WIGOSMD, TT-CDM, TT-WIS, ET-ACDM, WIGOS RRR (OSCAR/Requirements and OSCAR/Space).


## Overview

This document provides a current status, issues and opportunities for WMDR.

## Concept Note
...include options with tradeoffs

## Current status

WMDR implements the [WIGOS Metadata Standard](https://library.wmo.int/index.php?lvl=notice_display&id=19925#.X7J1UtNKi3I)
and was approved as part of the 
[Manual on Codes, Volume I.3 Part D – Representations derived from data models, Chapter FM 241: WMDR](https://library.wmo.int/index.php?lvl=notice_display&id=19508#.X7J48NNKi3J) in 2015. It has been in use by WMO OSCAR/Surface since its launch in 2016. Specifically, OSCAR/Surface offers an API endpoint to upload WMDR-compliant XML files and allows users to download station reports as WMDR-compliant XML files. Figure 1 shows the number of XML files uploaded through the API. The statistics on the downloads of XML files via OSCAR/Surface and/or the dedicated OAI-PMH provider is rather limited. Figure 2 shows daily downloads of XML station reports through the OSCAR/Surface API for December and December 2022. 

![image](https://user-images.githubusercontent.com/34302947/215817554-016cc816-932d-4c36-ace5-eaf8158bc948.png)

Figure 1 (courtesy of Franziska Stürzl, Lucia Cappelletti)

![image](https://user-images.githubusercontent.com/34302947/215860456-03757745-1368-47d9-8362-299f4531ab68.png)

Figure 2 (courtesy of Lucia Cappelletti)

- TODO Tom/Thinesh: TT-WT survey results

## Issues with WMDR 1.0

### Model
- supports one schedule, which leads to confusion and does not permit to distinguish between schedule of observation, schedule for national reporting and schedule or international reporting
  - https://github.com/wmo-im/wmdr/issues/39
  - https://github.com/wmo-im/wmdr/issues/48
- The specification of time zone of observations is not supported in schedule (diurnalBaseTime), and the OSCAR/Surface element TimeZone (part of station characteristics) cannot be encoded [>> to be verified <<].
  - https://github.com/wmo-im/wmdr/issues/23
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
- Cardinality of wmdr:dataGeneration should be updated to be [0...n] (currently [1...n])
  - https://github.com/wmo-im/wmdr/issues/21 (Issue to be reviewed)
- The specification of quality-related information is very limited and not satisfactory. For example, one cannot specify how uncertainty statements were derived. Suggestion to include element in "Equipment" for the uncertainty evaluation procedure.
  - https://github.com/wmo-im/wmdr/issues/16
- Related to the above, the uncertainty of observations cannot be specified at all. The requirement should be reviewed by ET-ACQM and others.
  - https://github.com/wmo-im/wmdr/issues/13
- Only one "distance from reference surface" (=heightAboveLocalReferenceSurface) allowed per instrument instance, specification of several sampling heights for sensor arrays cannot be specified.
  - https://github.com/wmo-im/wmdr/issues/15
- The possibilities for extensions are not well defined and should be reviewed.
  - https://github.com/wmo-im/wmdr/issues/8
- Issues with element 'Exposure of instrument', as well as concept of 'Deployment'
  - https://github.com/wmo-im/wmdr/issues/55

### Representation

The current WMDR1.0 specification is modeled using UML with a resulting W3C XML Schema (XSD).  WMDR1.0 documents are realized using eXtensible Markup Language (XML).  The XML representation of WMDR 1.0 is very complex with numerous levels of nesting.  This has proven difficult and confusing to understand/learn, as well as implement (parsers, encoders, etc.) by data producers and downstream applications.

Current international standards, industry best practices and technologies have moved to JavaScript Object Notation (JSON) as a representation.  JSON is compact/less verbose and the lingua franca for current software development in web and mobile applications.  Contrary to XML, JSON is extensible by default (allows for 'foreign' members/additional object properties).

The standard underpinning of WMDR1.0 is ISO 19156:2011 (OGC Observations and Measurements), which is superseded by ISO19156:2022 (OGC Observations, Measurements and Samples).  It is not impossible to continue with OM for now, but it is unclear how long the relevant XSD for OM will be maintained. Moreover, it is poor practice to rely on a superseded standard for an international exchange encodings.

## Opportunities

To lower the barrier to WMDR implementation, we propose an interim step of implementing an optional GeoJSON representation of WMDR 1.x in support of OSCAR/Surface nextgen and WIS2 interoperability.  WMO-No. 1192 and the WMDR code tables will not be impacted or only slightly.  Implementing WMDR 1.0 in GeoJSON will simplify the representation and guide future development in the context of current technology best practices.  Putting forth this approach will allow for iterative evolution of WMDR without breaking backwards compatibility for users. 


## Next steps
- Discuss with relevant stakeholders
  - TT-WIGOSMD
  - ET-WTR
  - OSCAR NextGen
  - ET-Metadata
    - TT-WISMD
    - TT-CDM
  - WMO Secretariat
  - SC-IMT
  - WIS2 Architecture and Transition
- Write a concept note for INFCOM-3 with rationale, overview of types of changes and transition plan
- implement and test prototype representation, gather community feedback
- provide assessment and recommendations