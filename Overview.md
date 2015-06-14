## 1. Overview
The _Monasterium Collaborative Archive_, in short _MOM-CA_, is a digital archive software for the handling of medieval charters.

## 2. History
The MOM-CA platform from the outset of the year 2006 was intended to be a [wiki-like collaborative system integrating a domain specific charter editor and an appropriate redactory system](http://old.hki.uni-koeln.de/studium/MA/MA_burkard.pdf). Later on, MOM-CA was influenced by the upcoming paradigm of so called [Virtual Research Environments](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.404.6517&rep=rep1&type=pdf). Besides the more crowdsourcing oriented ductus of wiki systems, the focus here was on [doing research with charters in MOM-CA](https://github.com/HKIKoeln/MOM-CA/raw/master/wiki/VirtualGermanCharterNetwork.pdf). The community behind the Monasterium platform and also the charter repository over the years became larger and larger so that MOM-CA in the meantime can be also called an overall european digital archive similar to [Archives Portal Europe](https://www.archivesportaleurope.net/), besides that MOM-CA until today is a repository for a very specific resource only, for medieval charters.

## 3. Digital Archive Software
The MOM-CA software consists of two logical components:

1. The _MOM-CA Digital Archive System (DAS)_
2. The _MOM-CA Digital Archive Framework (DAF)_

The _MOM-CA Digital Archive System (DAS)_ implements a rich set of functionalities specialized for the handling of medieval charters. It realizes the [deployed software system](http://monasterium.net/mom/home) through which the users of MOM-CA can interact with.

The _MOM-CA Digital Archive Framework (DAF)_ is intended to be a generic software system that, on the one hand, offers fundamental facilities to produce and administer a _Digital Archive System (DAS)_ and, on the other hand, provides a plug-in system to integrate additional, specialized facilities into a _DAS_.

The _DAF_ is used by the _MOM-CA DAS_ itself and by two other platforms:
* Itinera Nova ([https://github.com/HKIKoeln/ItineraNova](https://github.com/HKIKoeln/ItineraNova))
* Virtual German Charter Network ([https://github.com/HKIKoeln/VdU](https://github.com/HKIKoeln/VdU))

### 3.1 Digital Archive System (DAS)

The MOM-CA Digital Archive System (DAS) [(http://www.monasterium.net/mom/home)](http://www.monasterium.net/mom/home) provides a rich set of functionalities for the handling of medieval charters. The functionalities are organized in the form of _applications (app)_ where each application has its own source code directory. The currently more than 20 applications can be grouped by four different types of applications:
* Publication platform applications 
* Metadata repository applications
* Collaborative tools
* Basic functionalities

The links below point to the GitHub source code directory where the functionality is implemented. The root directory of all applications is [/my/XRX/src/mom/app](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app).

#### 3.1.1 Publication Platform
The publication platform applications contain widgets, services and resources to browse and search the MOM-CA charter repository. They also provide basic form-like widgets to edit repository entries and to create new entries, thus, basic functionalities to administer the publication platform.

What is not visible in the structure of the source code is that some applications of the publication platform are  hierarchically organized actually:

![Publication Platform](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/software-architecture-publication-platform.png)

* The topmost level is the MOM-CA level to be found in the _mom_ application.
* The second level is the _archive_ level that corresponds to the organizational unit of archival institutions.
* The third level is the level of archival _fonds_, a central unit used by archival institutions to organize large amounts of charters.
* The undermost level is the _charter_ level, which corresponds to a single charter and its description.
* An additional side level, the _collection_ level, is introduced to handle charters that are not part of an archival fond or charters that have, for example in a cartualary.

The terms "collection" and "fonds" roughly correspond to the _LEVEL attribute_ values as defined in the EAD standard, see [http://www.loc.gov/ead/tglib/elements/c.html](http://www.loc.gov/ead/tglib/elements/c.html). Whilst browsing and searching is allowed for the public without restrictions, edition and creation of repository entries is restricted to authenticated users only with special roles attached.

[\[/my/XRX/src/mom/app/mom\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/mom) The _mom_ application implements the topmost hierarchival level.

[\[/my/XRX/src/mom/app/archive\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/archive) The _archive_ application . The application uses the [Encoded Archival Guide (EAG)](http://www.bundesarchiv.de/archivgut_online/standards_werkzeuge/02255/index.html) standard for data encoding.

[\[/my/XRX/src/mom/app/charter\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/charter)

[\[/my/XRX/src/mom/app/charters\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/charters)

[\[/my/XRX/src/mom/app/collection\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/collection)

[\[/my/XRX/src/mom/app/fond\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/fond)

[\[/my/XRX/src/mom/app/htdoc\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/htdoc)

[\[/my/XRX/src/mom/app/search\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/search)

#### 3.1.2 Metadata Repository
MOM-CA provides all functionalities needed to handle the metadata of charter collections. This includes several XML Schemas: the [Charter Encoding Initiative (CEI)](http://www.cei.lmu.de/index.php) for the description of charters, the [Encoded Archival Description (EAD)](http://www.loc.gov/ead/) for the description of archival fonds and [Encoded Archival Guide (EAG)](http://www.bundesarchiv.de/archivgut_online/standards_werkzeuge/02255/index.html) for the encoding of information about archival institutions. Besides that, an OAI interface is provided for metadata exchange and an import environment for metadata ingest.

[\[/my/XRX/src/mom/app/cei\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/cei) The _cei_ application includes the _CEI Schema_ only. It does not provide any further functionalities. It is treated as an own application, though, since the number of multi-lingual application messages is very high. Each concept contained in the CEI Schema has a multi-lingual label and a multi-lingual description attached. The translation of the messages is organized application-wise in MOM-CA, which is why it is treated separately.

[\[/my/XRX/src/mom/app/ead\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/ead) The _ead_ application includes the EAD Schema only. It provides no further functionalities but builds an own application for the same reasons as with the _cei_ application.

[\[/my/XRX/src/mom/app/metadata\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/metadata) The _metadata_ application provides basic metadata functionalities such as the handling of protected draft documents or the organization of different metadata objects. It is completely inherited from the _MOM-CA DLF_. See the description below.

[\[/my/XRX/src/mom/app/migrate\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/migrate) The _migrate_ application contains XQuery scripts and services for database migration. Metadata migrations are necessary from time to time, for example, if one of the XML Schemas changes and all documents in the database have to be trasnformed accordingly to be valid again against the Schema.

[\[/my/XRX/src/mom/app/oaiinterface\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/oaiinterface) The _oaiinterface_ application provides an interface for data exchange according to the OAI specification. In . It also contains a MOM-CA specific widget and service, though, to provide individual archival institutions the possibility to activate and deactivate the OAI interface for specific fonds individually.

[\[/my/XRX/src/mom/app/ingest\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/ingest) The _ingest_ application provides a larger set of widgets and services for metadata import. Several initial formats such as XML, Excel or SQL-enabled databases can be automtically tranformed into collections of CEI documents.

#### 3.1.3 Collaborative Tools
An environment for the creation of private charter collections []. The collection environment integrates an XML WYSIWYM editor and a palaeographic image annotation tool.
* [\[/my/XRX/src/mom/app/portal\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/portal)
* [\[/my/XRX/src/mom/app/annotation\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/annotation)
* [\[/my/XRX/src/mom/app/crop\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/crop)
* [\[/my/XRX/src/mom/app/demo-annotation\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/demo-annotation)
* [\[/my/XRX/src/mom/app/EditMOM\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/EditMOM)
* [\[/my/XRX/src/mom/app/bookmark\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/bookmark)
* [\[/my/XRX/src/mom/app/publication\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/publication)

#### 3.1.4 Basic Functionalities
All basic functionalities listed here are not implemented by the _MOM-CA DAS_ itself, but are inherited by the _MOM-CA DAF_.

**auth** [\[/my/XRX/src/mom/app/auth\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/auth) The authentication application _auth_ inherits and [configures](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/auth/auth.app.xml) the auth application of the MOM-CA DAF. Currently there are five roles configured:
* moderator
* translator
* html-author
* user-administrator
* metadata-manager

**data** [\[/my/XRX/src/mom/app/data\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/data) The _data_ application inherits and [configures](https://github.com/HKIKoeln/MOM-CA/blob/master/my/XRX/src/mom/app/data/data.app.xml) the _data_ application of the _MOM-CA DAF_.

**i18n** [\[/my/XRX/src/mom/app/i18n\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/i18n) The _i18n_ application inherits and [configures](https://github.com/HKIKoeln/MOM-CA/blob/master/my/XRX/src/mom/app/i18n/i18n.app.xml) the _i18n_ application of the _MOM-CA DAF_. Currently 14 languages are in use:
* cesky (ces)
* deutsch (deu)
* eesti (est)
* english (eng)
* español (spa)
* français (fra)
* hrvatski (hrv)
* italiano (ita)
* magyar (hun)
* polski (pol)
* português (por)
* română (rum)
* slovenscina (slv)
* slovensky (slk)

The languages codes should be taken from [ISO 639-2](http://www.loc.gov/standards/iso639-2/php/code_list.php). The configured default language is english (eng).

**portal** [\[/my/XRX/src/mom/app/portal\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/portal) The _portal_ application inherits and [configures](https://github.com/HKIKoeln/MOM-CA/blob/master/my/XRX/src/mom/app/portal/portal.app.xml) the _portal_ app of the _MOM-CA DAF_.

**user** [\[/my/XRX/src/mom/app/user\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/user) The _user_ application inherits and [configures](https://github.com/HKIKoeln/MOM-CA/blob/master/my/XRX/src/mom/app/user/user.app.xml) the _user_ application of the _MOM-CA DAF_.

### 3.2 Digital Archive Framework (DAF)

MOM-CA implements such a framework by firstly using a native XML database, the so called eXist Native XML Database, and by secondly. As fundamental facilities, MOM-CA offers. The XRX represents the that serves as
The source code of the digital library framework implemented by MOM-CA can be found here:

is responsible for hiding and showing specific functionalities to users according to their roles. The _auth_ application of the _MOM-CA DLF_ does not predefine a specific set of roles. It is generic and each _DLS_ can configure its own role names. 