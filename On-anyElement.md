The ```<anyElement>``` indicates the presence of any elements in a content model.

The optional ```@require``` attribute supplies a list of namespaces to one of which the permitted elements must belong.

The optional ```@except``` attribute supplies a list of namespaces or prefixed element names which are not permitted.

If the ```@except``` attribute is not present, the list of namespaces or prefixed element names which are not permitted is taken from the
schema's ```@defaultExceptions``` attribute which defaults to ```'http://www.tei-c.org/ns/1.0 teix:egXML'``` if not present.

The use of ```@require```, ```@except``` and ```@defaultExceptions``` allows for declarations that are contradictory or nonsensical such as:

- a namespace both beeing required and not permitted;
- a namespace beeing required and an element from a different namespace not permitted;
- a namespace beeing required and a different namespace not permitted.

The ```<anyElement>``` translates to a pattern containing a ```<rng:element>``` with a name class. The name class is constructed as follows:

If the ```<anyElement>``` has a ```@require```, then the name class consists of a ```<rng:nsName>``` for each required namespace URI with a ```<rng:exclude>``` for each not permitted element from this namespace. If the ```@require``` contains more then one namespace URI, the ```<rng:nsName>``` elements are combined with a ```<rng:choice>```.

Otherwise the name class is a ```<rng:anyElement>``` with a ```<rng:exclude>``` that contains a ```<rng:name>``` for every excluded element and a ```<rng:nsName>``` for every excluded namespace.