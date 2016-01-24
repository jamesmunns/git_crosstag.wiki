* Requirement documents are written in plain markdown (or some subset of it), without special annotation.
* Each line (unwrapped line of source) is automatically a requirement.
* Links (inner-document and cross-document) are achieved using Anchor Links. Only Anchored sections can be referred to (trace to section, not to explicit line/requirement)

* Requirement metadata is generated using the following info:
    * Unique project name (from some top-level config file)
    * The plain-text contents of the line (not counting special contents, like bold/italic markup, link paths - but still counting link text?)
* Requirement metadata is stored in a separate file, such as `example.md.xtag`.
* Requirement metadata is updated/created/checked by a script.
* OPTIONAL: Some kind of public/private signing for the 'review' stage as a signature?
* Sub-items of a heading are implicitly linked to their direct parent. (i.e. a bullet point list under an H3 section will require re-review if the H3 title is changed, a sub bullet will be automatically linked to a parent bullet)
* Code may reference requirements at the File/Class/Function level, using some kind of TBD syntax, maybe something like `#!xtag/software-requirements.md/#Performance`