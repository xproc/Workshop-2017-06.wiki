# Minutes of the 2017-06-12 F2F meeting

Hangout URL: https://hangouts.google.com/call/uktgwhx5yzbmddm5miplexymluy

## Participants

* Andy Bunce (ABu)
* Achim Berndzen (ABe)
* Geert Bormans (GB)
* Hans Hübner (HH)
* David Maus (DM)
* Ari Nordström (AN)
* Martin Kraetke (MK)
* Gerrit Imsieke (GI)
* Nic Gibson (NG)
* Kourosh Mojar (KM)
* Charles Foster (CF)

## Agenda

1. Progress Report
2. Arbitrary Document Support
3. Step Library
4. Diagnostics (time permitting)
5. W3C Community Group

## Progress Report

### Spec

ABe reports:

XPath 3.1
[New repo](https://github.com/xproc/3.0-specification/)

Issues no are grouped by topical labels (for ex., [diagnostics](https://github.com/xproc/3.0-specification/labels/diagnostics)

Organising the work, sorting out irrelevant issues

Not much progress since ~April since Norm was quite busy with other things

### Test Suite

DM reports:

Wrote some tests

Found some issues with it (how to test UUID?)

Will look into making XSpec usable for this.

ABe: Sandro Cirully told me that the Norwegians have some XSpec/XProc stuff. ⇒ Ask Jostein

### Steps

GB reports:

No new steps have been included (except Martin’s generic report step that isn’t included yet)

Infrastructure: File step proposals as issues in the [steps repo](https://github.com/xproc/steps)

Transfer any proposals for steps from the 3.0-specification repo to said steps repo.

### Documentation

Christophe and Matthieu working on this. No report today since they’re not present.

ABe: They collected some documentation pieces. We should link to them from xproc.org (and update existing links / remove inaccurate/outdated/duplicated info)

KM: It would be helpful if you could comment on these resources.

NG: Consider using github pages

DM: Just maintain a list with links on github.

⇒ ABe to send a reminder to Christophe tomorrow

### Procedure

GB: Revive the monthly report 

ABe: 2nd Tuesday of each month

(This document serves as this report for tomorrow; documentation group might send an individual report)

GI: File reports in the 3.0-specification wiki and point to it on xproc-dev


## Arbitrary Documents Support

ABe reports:

Get rid of XML-centric approach

Document as 1. representation of data and 2. properties (MIME type, base uri)

Adopt XQuery document model (may contain more than one top-level element, text node)

(Have to be regular XML docs for p:store and validation though)

Property lookup: Current proposal: by [`p:document-properties()`](http://spec.xproc.org/master/head/xproc30/#f.document-properties)

Question: What is the argument of this function?

Non-XML documents are represented as an empty document

The question whether to let arbitrary XDM items flowing between steps arose again in an [issue](https://github.com/xproc/3.0-specification/issues/112)

ABe: What is the content type of a non-doc XDM item (xs:base64binary, map, …)?

GI: What is the distinction between input ports and options if any XDM value may arrive on a port?
Will we treat them differently or just call them differently?

ABe: We’d have to map XDM items to content types (content type / MIME type / media type used interchangeably here)
([Norm’s proposal](https://github.com/xproc/Workshop-2017-02/wiki/Minutes-for-day-one:-7-February-2017#user-content-review-of-the-current-working-drafts): content-type=“x.vnd/xdm-item”)

CSV, JSON, Markdown as special text files that need either transparent or explicit transformations (from document with text node to map or XML). Not every representation qualifies as a document.

NG: Are there use cases for treating arbitrary XDM items as documents? 

ABe: Should the content of non-XML/non-text docs be accessible through XPath?

Should there be `p:…` functions to access the data and convert it to hexBinary, base64binary, etc.? Henry’s objection was: If the doc is a large video, the variable that holds it might use up all main memory.

GI: Maybe represent arbitrary documents not merely as empty documents, but as `/c:document-properties` documents with the map that `p:document-properties()` would return as attributes (map key = attribute name). This document is read-only (you can’t apply `p:add-attribute` to it), but the properties can be accessed in XPath expressions.

```
<p:load href="some.json" document-properties="map{'content-type':'application/json'}"/>
<p:group>
  <p:variable name="json-as-map" select="p:parse-json(/)" as="item()*"/>
  …
</p:group>
```

(Background for the [document-properties attribute](https://github.com/xproc/3.0-specification/issues/70))

----------


GI: Postpone streaming to XProc 4.0

CF: You can have streaming now with `fn:fold-left()` and a function that splits base64binary into chunks (not regarding implementation details for the moment)

----------

DM et al.: How do we know when an XML document arrives on an input port whether it’s a `c:document-properties` stub or an actual XML document with the same top-level element name?

In order to be safe, call `p:document-properties()` on the document. 

HH, DM: Can you introduce something like `p:has-stub(/) as xs:boolean`? Proposals for better names for this shortcut function are welcome.

## Step library

In principle, standardize EXProc steps

Align with what EXPath file module offers

Augment test suite accordingly (currently no EXProc steps covered)

Add full and partial (content type based, wildcard based) archive extraction (resulting in sequences of documents with appropriate document properties)

CF: Consider supporting tar and other archive formats.

ABe: Consider writing an extension step for this.

KM: Look at how the [BaseX archive module](http://docs.basex.org/wiki/Archive_Module) does it. 

ABe: Maybe not create a step for each of the BaseX functions.

GI: BaseX doesn’t rely on Zip manifests. NG: Yes, I want to keep manifests.

-------

Introduce a compatibility option (EPUB, …). Or use (some of) the serialization options (media-type, version, …) 

In the absence of such an option, look at the mimetype file

Explain what “EPUB compatibility” (or media-type="application/epub+zip") means: Not compressing the mimetype file and putting it first. 

Or don’t specify behaviour for any target format peculiarities at all and leave it to the implementations.

Goal is to save users work, not to make sure the output files are valid EPUBs etc.

Call the option 'hint' or 'pragma'.

Can’t we manipulate that already with the manifest?

Almost – we need to stipulate that the files must be stored in manifest document order.

--------

ABe: General suggestion: Move all serialization options to maps. No-one disagrees.

CF: Support XQuery 3.1 and XSLT 3.0 serialization spec 

NG: Writing an archive isn’t in there

⇒ MK will submit augmented zip/unzip proposals 

––––––––

CF: In order to use external processors (written in Java), how do you specify an XQJ driver location, for example.

GB: Steps that talk to relational DBs. 

ABe: There should be processor configuration options.

NG, GB: Sometimes you need to select connection pools, drivers, etc. dynamically.

-------

Calabash extensions that should be standardized:

