Proposals for Agenda:
Please feel free to add any topic you would like to talk about at the London UK workshop in June 12:

***

Achim says: Apart from progress reports I suggest to focus on the step library this time:
* What to change on existing steps?
* Should we move all EXProc-org steps to standard library?
* Which extension steps from XML Calabash or MorganaXProc should become a standard?
* What other steps do you need to do your work?
  * RDF/XML <-> NTriples?
  * PDF-Processing: Extract pages, delete pages, merge documents, ...


***

Gerrit 2017-05-20: 

We can also discuss logging, storing intermediate results for debugging purposes, and messages. See the label “[diagnostics](https://github.com/xproc/3.0-specification/labels/diagnostics)” of the 3.0 spec issues.

***

Gerrit 2017-05-20: 

We can also discuss logging, storing intermediate results for debugging purposes, and messages. See the label “[diagnostics](https://github.com/xproc/3.0-specification/labels/diagnostics)” of the 3.0 spec issues.

***

Gerrit 2017-06-08:

Another possible topic is the support for arbitrary (non-XML) documents ([see the relevant issues](https://github.com/xproc/3.0-specification/issues?q=is%3Aissue+is%3Aopen+label%3Aarbitrary-docs-support)). The current proposal is to represent them as a document node without content. Document properties such as media type and base uri can be retrieved from these documents via the [`p:document-properties()`](http://spec.xproc.org/master/head/xproc30/#f.document-properties) function. There will be at least one step, [`p:cast-content-type`](http://spec.xproc.org/master/head/steps30/#c.cast-content-type) to convert these non-XML documents into a base-64 encoded `c:data` XML document. One open question is whether other meaningful XPath expressions should be able to look into these documents, that is, whether their default representation shouldn’t be empty document nodes but XML documents (that may mirror its document properties in the content, perhaps as `/c:document/@content-type` or `/c:document/@xml:base`). A special case will be JSON documents – will they be exposed to XPath by their [XML representation](https://www.w3.org/TR/xpath-functions-31/#json-to-xml-mapping) or do we need to explicitly cast them to XML first?