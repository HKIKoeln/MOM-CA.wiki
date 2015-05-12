## Introduction

### MOM-CA
The _Monasterium Collaborative Archive_, in short _MOM-CA_, is a digital archive platform for a specific kind of archival sources that is historically closely related to the monastic environment, for medieval charters. This is why the platform is called _Monasterium_ Collaborative Archive.

### History
The MOM-CA platform from the outset of the year 2006 was intended to be a [Wiki-like collaborative system integrating a domain specific charter editor and an appropriate redactory system](http://old.hki.uni-koeln.de/studium/MA/MA_burkard.pdf). Later on, MOM-CA was influenced by the upcoming paradigm of so called [Virtual Research Environments](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.404.6517&rep=rep1&type=pdf). Besides the more crowdsourcing oriented ductus of Wiki systems, the focus here was on [doing research about charters with MOM-CA](https://github.com/HKIKoeln/MOM-CA/raw/master/wiki/VirtualGermanCharterNetwork.pdf). The community behind the Monasterium platform and also the charter repository over the years became larger and larger so that MOM-CA in the meantime can be also called an overall european digital library similar to [Europeana](http://www.europeana.eu/) or [Archives Portal Europe](https://www.archivesportaleurope.net/), besides that MOM-CA until today is a repository for a very specific resource only, for medieval charters.

### Preliminary Decision
Since the development of MOM-CA besides others took place within the EU-funded project _European Network on Archival Cooperation (ENArC)_, in the following, also a [EU-funded Digital Library Reference Model (2011)](http://bscw.research-infrastructures.eu/pub/bscw.cgi/d222816/D3.2b%20Digital%20Library%20Reference%20Model.pdf) is used to describe the overall architecture of the MOM-CA software. To use a digital library model for the description of the software architecture is a pragmatic choice, since the theoretical discourse about digital libraries is older and more extensive than the one about digital archives or virtual research environments and thus, so to say, is most helpful to describe a collaborative repository system. The difference between a digital library, a digital archive and a virtual research environment anyway is seen as blurry [in the relevant theoretical discourse](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.404.6517&rep=rep1&type=pdf).

The choosen [digital library reference model](http://bscw.research-infrastructures.eu/pub/bscw.cgi/d222816/D3.2b%20Digital%20Library%20Reference%20Model.pdf), _DLRM_ called from now on, uses three overall concepts to describe systems such as MOM-CA:
+ Digital Library (DL)
+ Digital Library System (DLS)
+ Digital Library Framework (DLF)

## Digital Library Reference Model (DLRM)

### Digital Library (DL)

The concept _Digital Library (DL)_ stands for the community and the people behind a digital library. According to the _DLRM_, it is a real or virtual organization that comprehensively collects, manages and preserves rich digital content of defined quality for the long depth of time, analyzes user requirements and offers specialised functionality on the provided content to its targeted user community.

In the case of MOM-CA, the organization behind is [International Centre for Archival Research (ICARUS)](http://icar-us.eu/). The targeted user community consists of archivists, historians and family researchers mainly and is called [Monasterium.net](http://www.monasterium.net). The developer community so far is located at Universities of Cologne, Graz and Vienna.

### Digital Library System (DLS)

According to the _DLRM_, the digital library system (DLS) is the deployed software system through which the users interact with the digital library. The _MOM-CA DLS_ in contrast to the _MOM-CA DL_ can be reached under the following URL: http://www.monasterium.net/mom/home. The _MOM-CA DLS_ in the meantime provides a rich set of functionalities. In the following, the links point to the GitHub source code directory where the functionality is implemented.

* A publication platform to browse and search archival description, charter fonds and charter collections and individual charters. The public area of MOM-CA besides HTML includes interfaces for data export in OAI, PDF and XML.
* An import environment for the ingestion of several file formats and data formats such as XML, Excel or SQL-enabled databases. The archival import environment includes an EAG and EAD editor for the handling of institutional metadata and archival finding aid descriptions.
* An environment for the creation of private charter collections []. The collection environment integrates an XML WYSIWYM editor and a palaeographic image annotation tool.

All presentation pages and all collaborative tools are connected to a uniform collaborative internationalisation system. All application messages can be translated online in MOM-CA and are immediately visible. The tools and pages are also embedded in a uniform user and role management system and a redactory system that can be administered with MOM-CA.

The source code of the MOM-CA DLS can be found here: ???

### Digital Library Framework (DLF)

The digital library framework (DLF) is a generic software system providing the appropriate software framework that, on the one hand, offers fundamental facilities to produce and administer a digital library system; and on the other hand offers some kind of plug-in system to integrate additional specialized facilities into a digital library system.
	MOM-CA implements such a framework by firstly using a native XML database, the so called eXist Native XML Database, and by secondly . As fundamental facilities, MOM-CA offers. The XRX represents the that serves as
	The source code of the digital library framework implemented by MOM-CA can be found here: 

### Summary

The following summary is the shortest possible way to describe what the MOM-CA software is:

```
DL = 
  Administrative Organization (ICARUS)
  User Community (Monasterium.net)
  Developer Community (CCeH, ZIM, HKI)
DLS = 
  Monasterium Collaborative Archive (MOM-CA)
  Virtuelles deutsches Urkundennetzwerk (VdU)
  Itinera Nova (IN)
DLF =
  eXist Native XML Database
  XRX, XRX++
```

MOM-CA is a DL supported by the ICARUS organization, targeted to the Monasterium.net user community and developed by HKI, CCeH and ZIM; MOM-CA is a DLF based on the eXist Native XML Database, following the XRX architecture and adding XRX++ extensions to this architecture. MOM-CA is itself also a deployed collaborative archive system, which has two sibling platforms, VdU and IN.

## Practical Challenges

Digital archive systems can theoretically be explained with the DELOS reference model, although, each system also has its special characteristics and challenges in practice. For MOM-CA, special challenges lie (1) in the data model behind the platform, which is relatively complex and differentiated with respect to the size of the charter repository. (2) The wins from the usage, but also has to deal with modularization problems, since the XML technology stack, in contrast to object-oriented programming languages, is document-centric and offers less powerful modularization possibilities. (3) The XRX architecture is a relatively young architecture, thus there are less conventions how to in the XRX developer community. This is especially for a “living” portal like MOM-CA with partly fast changing user and project needs.
Challenge 1: Size of the Database and Complexity of the Data Model

Challenge 2: Modularization of Larger-Scale Web Platforms within the Framework of the XML Technology Stack

Challenge 3: Code Evolution within a “Living” Archival Platform

eXist as a Digital Library Framework (DLF)