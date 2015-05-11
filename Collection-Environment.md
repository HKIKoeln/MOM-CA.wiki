# Collection Environment

_Jochen Graf (ENArC)_

### Overview
The MOM-CA _Collection Environment_ is a Google Doc-like environment providing two widgets mainly: (1) a widget to collect charter documents in a structured way like in a file system and (2) a widget to edit single charter documents. Unlike in the Google Doc environment, the MOM-CA specific editor "EditMOM" does not only support rich text authoring but XML WYSIWYM authoring based on a domain-specific XML Schema, the [Charters Encoding Initiative (CEI)](https://github.com/HKIKoeln/MOM-CA/blob/master/my/XRX/src/mom/app/cei/xsd/cei.xsd).

#### Collection Environment Widget 1: File System

![Collection Environment Widget 1: File System](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-overview1.png)

#### Collection Environment Widget 2: Editor

![Collection Environment Widget 2: Editor](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-overview2.png)

### Usage
The environment is used in two situations so far:

+ **Private Research**. Users can create their private charter collections with charters they are especially interested in; for example, all [illuminated charters](http://monasterium.net/mom/IlluminierteUrkunden/collection) available in MOM-CA or all [serbian charters in hungarian archives](http://monasterium.net/mom/RSChartersHun/collection). Viewed in this way, the collection environment reproduces the tradition of [cartularies](http://en.wikipedia.org/wiki/Cartulary) in the digital medium.
+ **Seminars**. It can be used in seminars where, for example, a group of students and a seminar leader during a semester together work for a collection of charters with special paleographic characteristics.

Besides the concrete usage one can say that the collection environment makes it possible to create, edit and publish **digital-born cartularies**. 

### Motivation

The motivation behind the development of a collection environment is the interdisciplinary nature of the resource "charter". A codicologist, a mediaevalist, an archivist or an art-historian may all have different domain-specific views on one and the same charter. Unlike in Wikipedia, where all useres collaboratively work on one permanentely evolving version of an article, there may exist completely different descriptions of one charter in MOM-CA. One can say that in MOM-CA there exist not only different evolving _versions_ of a charter description but also different _interpretations_.

With the integration of the collection envrionment, different interpretative descriptions of one and the same charter can exist parallely in MOM-CA. Each charter in any case appears in its original context, its archival fond. Above that, each charter can appear in one ore more thematic collections.

### Example
In the following, an example of a charter collection called "[Pope Honorius III](http://www.geschichtsquellen.de/repPers_118553437.html)" is given. The example shall explain how to generally collect charters in the public space of the Monasterium Collaborative Archive (MOM-CA), how to (collaboratively) edit them in the private space of a user and how to finally publish them as a collection. The _Pope Honorius III_ collection in no way claims to be a sensful charter book about this pope, of course. It is just used to illustrate the collection environment features.

## Collecting Charters

Charters can be collected in MOM-CA in four steps, by **searching**, **bookmarking** and **dropping** charters into a new **created** private user collection.

### Search Charters

Go to the search page of MOM-CA and type "papst honorius iii" into the search field. Or use this short link: [http://monasterium.net/mom/search?q=%22papst+honorius+iii%22](http://monasterium.net/mom/search?q=%22papst+honorius+iii%22).

A list of several hundred charters is shown now.

![Search Result](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-collect1.png)

Next, log into MOM-CA by clicking the `Login` link at the right top of the page. Enter your email and password into the login field.

![Login](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-collect2.png)

### Bookmark Charters

The login page will redirect you to the same charter list as before, besides that there is a additional link `Add bookmark` shown now for each charter in the list.

![Bookmark Link](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-collect3.png)

Just as an example, we move to the 8th page of the charter list and we bookmark the first four charters.

![Bookmark](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-collect4.png)

### Create Collection

Now, move to the collection environment by following the menu link `Collection` and by selecting the `Edit my collections` link.

![Navigate to the Collection Environment](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-create1.png)

Alternatively, you can use this quick link: http://monasterium.net/mom/my-collections-edit

Arrived in the collection environment, click on the `Create Collection` button on the left side. A dialog appears, which will ask you for the name of the new collection. Type in "Pope Honorius III" and click on button `Create`.

![Create a new collection](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-create2.png)

The new created collection now appears in the list of private collections shown on the left side.

![New collection](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-create3.png)

### Drop Charters

Click on the menu button `Bookmarks` and use the crossing arrows to drag and drop the charters, which you have bookmarked in an earlier step, into the new created collection _Pope Honorius III_.

![Drop charter](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-drop1.png)

All four charters are available now in collection _Pope Honorius III_. The right column `Related charter` recalls the original archival context of the charter, for example "AT-HHStA | SbgE | AUR_1225_VIII_08", which is a combination of an archives short name, the short name of an archival fond and the charter signature.

Besides linking existing charters from archival fonds of MOM-CA into a collection, it is also possible to start completely new charters. Use the button `Create Charter` to integrate a new charter into the collection.

![Create new charter](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-drop2.png)

## Sharing Charters

Sharing charters with other users of MOM-CA is an optional feature, which is especially useful in a seminar situation.

If you are the leader of a seminar, you might want to collect a number of charters with regard to some palaeographic characteristics, for example. You then do not want to edit these bookmarked and dragged charters yourself, but you want to share each of the charter with one of your students to collaboratively work for a specific collection.

To share a charter document, select a charter in the list of charters with the select-box and click on button `Share`.

![Select charter](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-share1.png)

A dialog appears, where you can invite other MOM-CA users. For privacy reasons, there is no drop-down list shown providing the full list of MOM-CA users. You have to already know the email adress of the user you like to invite. Type in the email, for example honorius@gmail.com, and click on button `Invite`. Only registered users are accepted.

![Invite user](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-share2.png)

The collection _Pope Honorius III_ and the shared charter will now appear under `Shared Collections` for user honorius@gmail.com. He will find the collection and the charter at the bottom of the left menu.

## Editing Charters

The core of the collection environment is an editing application called _EditMOM_, which consists of an image viewer and a textual XML WYSIWYM editing area. All areas are embedded in a dynamic, resizable layout.

![Dynamic Layout](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit1.png)

### Pan-Zoom Image Viewer

The top area provides a viewer for the free mouse-based panning and zooming of images. Navigation buttons on the right are provided to switch between the recto and the verso of a charter.

![Image Navigation](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit2.png)

### Textual Edition

The textual editing area on the bottom left is organized in five sections organized by the following tabs:

* **Abstract** (abstract, place of issuing, date of issuing)
* **Transcription**
* **Source** (source of the abstract and transcription)
* **Original** (archival data, textual tradition, material, measurements, condition, seal data, notations)
* **Copies** (further text witnesses)
* **Commentary** (bibliographical references, diplomatic and other comments)
* **Appendix** (index of persons, places or objects)

By activating one of the tabs, a form appears to enter data.

![Editor Tabs](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit3.png)

### Indexing with Inline Markup

Besides the simple insertion of data, texts can also be indexed and enriched with inline-markup with the help of a What-You-See-Is-What-You-Mean (WYSIWYM) control. The markup elements are indicated by small brackets in a WYSIWYM input field. Moving the cursor near to such a bracket highlights the current markup hierarchy and shows the name of the markup tag in the middle of the editor.

![WYSIWYM Markup](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit4.png)

As soon as the cursor is near a markup tag, also insertion, deletion and editon of markup attributes gets possible. The bottom-right area can be used to insert new attributes with drag and drop, to delete attributes with the trash icon and to edit the attributes' values with the input fields.

![Attribute Edition](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit5.png)

Authoring of structured documents is risk-free with the EditMOM application since the user needs not take care of the XML syntax in the background of the editor. 

The authoring process follows conventional text processing programs since it is menu-based. In the middle of the editor there are captions that can be activated through a dropdown menu. Markup can be inserted by first marking a specific text passage with the mouse or the keyboard and by further selecting a markup tag from the dropdown menu.

The markup tags are organized in several sections:

* Formulary (for transcriptions only)
* Functional/textual indexing (issuer, measurements, name of places etc.)
* Indexing of features of the original (line break, change of writer, damages etc.)
* Diplomatic indexing (parts of the form like arenga, narration, dispositio etc.)

![Editor Menu](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit6.png)

There are many markup tags available depending on the respective form field which is currently edited (abstract, transcription, person index, etc.). The markup suggestions are Schema-driven, which means, the editor application only suggests markup tags that are allowed at a specific position in the document.

Again, authoring of structured text is thus risk-free, since the user does not have to know about XML Schema details when authoring. The editor also is robust against temporary invalidity. For example, if one adds a `date` tag into an abstract field, the Schema expects an attribute `from` and an attribute `to` for this `date` element. The user is informed about such invalidities on the right side of the editor and the user has time to correct the markup by inserting the two attributes with according values.

![Validation Report](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit7.png)

The editor informs the user with a green colored message on the right side as soon as the document is valid again.

A detailed, multi-lingual description of the indexing possiblities of _EditMOM_ is available following this link: [http://monasterium.net/mom/editmom-documentation](http://monasterium.net/mom/editmom-documentation).

![EditMOM Documentation](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-edit8.png)

## Publishing Collections

Up to here, all modifications on collections and charters happened in the private user space, which is not visible for the public and also not visible for other users of MOM-CA, except the charters and collections shared with other users. Publishing is straighforward by clicking on button `Publish "Pope Honorius III"`. A dialog appears.

A preview of the charter collection is available following the link in the breadcrumb. The preview shows the collection in exactly the same way as it will look like after publication.

Click on `Publish now` to publish the collection. Depending on the size of the collection, the publish process may take some time. The collection now appears in the public space of MOM-CA to be found here: [http://monasterium.net/mom/collections](http://monasterium.net/mom/collections).

Optionally it is possible to choose between your own version of a charter description and an existing version when publishing a collection. Use the respective buttons to switch between the versions.

![Choose charter description](https://raw.githubusercontent.com/HKIKoeln/MOM-CA/master/wiki/collection-environment-publish1.png)

This feature was integrated because it is not always necessary, from a user's point of view, to create a completely new description for each charter of a thematic collection. Sometimes it is simply enough to link the existing charter description provided by the archive.