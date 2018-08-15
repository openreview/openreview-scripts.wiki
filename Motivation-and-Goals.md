# Motivations and Goals

* A simple, scalable, and extensible infrastructure for managing peer review across a wide-variety of degrees of "openness"––from strict double-blind peer review, to ICLR-style open peer review.
* Provide a clear API to venue managers (such as program chairs) to configure, read, write, and analyze the aspects of their venue's review process.  This will avoid the need for OpenReview.net to provide an endless variety of web UI's for all functionality different venue managers will want.  Although we will provide our own web front-end, conceivably others could write their own web front-ends to our API (same API as above).
* Speedy and resilient back-end storage, query and upload infrastructure.  (We will keep all relevant state of the service in a single robust back-end infrastructure that can be easily sharded and replicated to support the desired speed and resilience.)
* Fast and responsive UI.  Put ability to make further DB queries in client’s web browser, to enable responsive information expansion.
* Allow venue managers to create and configure their reviewing process, as well as to author significant content and formatting of their web pages---all without interacting with OpenReview.net personnel.
* Enable lightweight creation of new “reviewing entities.”
* A rich, extensible model of user groups, and their accompanying read/write/creation permissions on both the groups themselves as well as authored content.
