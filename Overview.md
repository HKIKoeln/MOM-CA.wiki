The _Monasterium Collaborative Archive_, in short _MOM-CA_, is a digital archive for the handling of medieval charters.

## History
The MOM-CA platform from the outset of the year 2006 was intended to be a [Wiki-like collaborative system integrating a domain specific charter editor and an appropriate redactory system](http://old.hki.uni-koeln.de/studium/MA/MA_burkard.pdf). Later on, MOM-CA was influenced by the upcoming paradigm of so called [Virtual Research Environments](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.404.6517&rep=rep1&type=pdf). Besides the more crowdsourcing oriented ductus of Wiki systems, the focus here was on [doing research with charters in MOM-CA](https://github.com/HKIKoeln/MOM-CA/raw/master/wiki/VirtualGermanCharterNetwork.pdf). The community behind the Monasterium platform and also the charter repository over the years became larger and larger so that MOM-CA in the meantime can be also called an overall european digital archive similar to [Archives Portal Europe](https://www.archivesportaleurope.net/), besides that MOM-CA until today is a repository for a very specific resource only, for medieval charters.

## Digital Library Reference Model
The development of MOM-CA, besides others, took place within the EU-funded project [European Network on Archival Cooperation (ENArC)](http://enarc.icar-us.eu/). In the following, also a [EU-funded Digital Library Reference Model](http://bscw.research-infrastructures.eu/pub/bscw.cgi/d222816/D3.2b%20Digital%20Library%20Reference%20Model.pdf) is used to describe the overall architecture of the MOM-CA software. To use a digital library model for the description of the software architecture is a pragmatic choice, since the theoretical discourse about digital libraries is older and more extensive than the one about digital archives or virtual research environments. The difference between a digital library, a digital archive and a virtual research environment anyway is seen as blurry [in the relevant theoretical discourse](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.404.6517&rep=rep1&type=pdf).

The choosen [digital library reference model](http://bscw.research-infrastructures.eu/pub/bscw.cgi/d222816/D3.2b%20Digital%20Library%20Reference%20Model.pdf), _DLRM_ called from now on, uses three overall concepts to describe systems such as MOM-CA:
+ Digital Library (DL)
+ Digital Library System (DLS)
+ Digital Library Framework (DLF)

## Digital Library (DL)

The concept _Digital Library (DL)_ stands for the community and the people behind a digital library. According to the _DLRM_, it is "a real or virtual organization that comprehensively collects, manages and preserves rich digital content of defined quality for the long depth of time, analyzes user requirements and offers specialised functionality on the provided content to its targeted user community".

In the case of MOM-CA, the organization behind is [International Centre for Archival Research (ICARUS)](http://icar-us.eu/). The targeted user community consists of archivists, historians and family researchers mainly and is called _Monasterium.net_ [(http://www.monasterium.net)](http://www.monasterium.net). The people behind this institution and community together with the software developers substantially moved forward the functionalities of MOM-CA described here.

## Digital Library System (DLS)

According to the _DLRM_, the digital library system (DLS) "is the deployed software system through which the users interact with the digital library". The _MOM-CA DLS_ [(http://www.monasterium.net/mom/home)](http://www.monasterium.net/mom/home) in the meantime provides a rich set of functionalities organized in _applications (app)_, which are outlined here. The links below point to the GitHub source code directory where the functionality is implemented. The root directory is [/my/XRX/src/mom/app](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app).

### Publication Platform
The publication platform contains widgets, services and resources useful to browse and search (a) archival description, (b) charter fonds, (c) charter collections and (d) individual charters. The for platform and archival administrators and thus provides basic forms and widgets for the creation of new MOM-CA archives, fonds or collections as well as for the edition of or for the deletion of such entries.
* [\[/my/XRX/src/mom/app/archive\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/archive)
* [\[/my/XRX/src/mom/app/charter\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/charter)
* [\[/my/XRX/src/mom/app/charters\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/charters)
* [\[/my/XRX/src/mom/app/collection\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/collection)
* [\[/my/XRX/src/mom/app/fond\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/fond)
* [\[/my/XRX/src/mom/app/htdoc\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/htdoc)
* [\[/my/XRX/src/mom/app/mom\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/mom)
* [\[/my/XRX/src/mom/app/search\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/search)

### Metadata Repository
MOM-CA provides all functionalities needed to handle the metadata of charter collections. This includes several XML Schemas: the [Charter Encoding Initiative (CEI)](http://www.cei.lmu.de/index.php) for the description of charters, the [Encoded Archival Description (EAD)](http://www.loc.gov/ead/) for the description of archival fonds and [Encoded Archival Guide (EAG)](http://www.bundesarchiv.de/archivgut_online/standards_werkzeuge/02255/index.html) for the encoding of information about archival institutions. Besides that, an OAI interface is provided for metadata exchange and an import environment for metadata ingest.
* [\[/my/XRX/src/mom/app/cei\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/cei) The _cei_ application includes the _CEI Schema_ only. It does not provide any further functionalities. It is treated as an own application, though, since the number of multi-lingual application messages is very high. Each concept contained in the CEI Schema has a multi-lingual label and a multi-lingual description attached. The translation of the messages is organized application-wise in MOM-CA, which is why it is treated separately.
* [\[/my/XRX/src/mom/app/ead\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/ead) The _ead_ application includes the EAD Schema only. It provides no further functionalities but builds an own application for the same reasons as with the _cei_ application.
* [\[/my/XRX/src/mom/app/metadata\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/metadata) The _metadata_ application provides basic metadata functionalities such as the handling of protected draft documents or the organization of different metadata objects. It is completely inherited from the _MOM-CA DLF_. See the description below.
* [\[/my/XRX/src/mom/app/migrate\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/migrate) The _migrate_ application contains XQuery scripts and services for database migration. Metadata migrations are necessary from time to time, for example, if one of the XML Schemas changes and all documents in the database have to be trasnformed accordingly to be valid again against the Schema.
* [\[/my/XRX/src/mom/app/oaiinterface\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/oaiinterface) The _oaiinterface_ application provides an interface for data exchange according to the OAI specification. In . It also contains a MOM-CA specific widget and service, though, to provide individual archival institutions the possibility to activate and deactivate the OAI interface for specific fonds individually.
* [\[/my/XRX/src/mom/app/ingest\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/ingest) The _ingest_ application provides a larger set of widgets and services for metadata import. Several initial formats such as XML, Excel or SQL-enabled databases can be automtically tranformed into collections of CEI documents.

### Collaborative Collection Environment
An environment for the creation of private charter collections []. The collection environment integrates an XML WYSIWYM editor and a palaeographic image annotation tool.
* [\[/my/XRX/src/mom/app/portal\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/portal)
* [\[/my/XRX/src/mom/app/annotation\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/annotation)
* [\[/my/XRX/src/mom/app/crop\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/crop)
* [\[/my/XRX/src/mom/app/demo-annotation\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/demo-annotation)

### Redactory System
* [\[/my/XRX/src/mom/app/EditMOM\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/EditMOM)
* [\[/my/XRX/src/mom/app/bookmark\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/bookmark)
* [\[/my/XRX/src/mom/app/publication\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/publication)

### Basic Functionalities
All basic functionalities in the applications listed here are not implemented by the _MOM-CA DLS_ itself but are inherited by the _MOM-CA DLF_. The listed applications define individual configuration settings and URL forwardings for the _MOM-CA DLS_, though.
* [\[/my/XRX/src/mom/app/auth\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/auth) The authentication application _auth_ is responsible for hiding and showing specific functionalities to users according to their roles. The _auth_ application of the _MOM-CA DLF_ does not predefine a specific set of roles. It is generic and each _DLS_ can configure its own role names. Currently there are five roles in use in the case of the _MOM-CA DLS_ [\[/my/XRX/src/mom/app/auth/auth.app.xml\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/auth/auth.app.xml): _moderator_, _translator_, _html-author_, _user-administrator_ and _metadata-manager_.
* [\[/my/XRX/src/mom/app/data\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/data) The _data_ application contains configuration settings for user data, metadata and application data.
* [\[/my/XRX/src/mom/app/i18n\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/i18n) The _i18n_ application configures the languages currently in use by the _MOM-CA DLS_ and the default language. It also configures URL forwardings for the widgets and services to translate all application messages of the _MOM-CA DLS_. 
* [\[/my/XRX/src/mom/app/portal\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/portal) The _portal_ application just inherits the _portal_ app of the _MOM-CA DLF_.
* [\[/my/XRX/src/mom/app/user\]](https://github.com/HKIKoeln/MOM-CA/tree/master/my/XRX/src/mom/app/user) The _user_ application contains configuration settings for user data and URL forwardings for the several widgets and services for user management such as registration of new users, storage of account data, a password reset service and so on. All widgets and services are inherited for the most part.

## Digital Library Framework (DLF)

The digital library framework (DLF) is a generic software system providing the appropriate software framework that, on the one hand, offers fundamental facilities to produce and administer a digital library system; and on the other hand offers some kind of plug-in system to integrate additional specialized facilities into a digital library system.

MOM-CA implements such a framework by firstly using a native XML database, the so called eXist Native XML Database, and by secondly. As fundamental facilities, MOM-CA offers. The XRX represents the that serves as
The source code of the digital library framework implemented by MOM-CA can be found here: