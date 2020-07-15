report to ITI committee on progress:

# Infrastructure:
* GitHub -- http://github.com/IHE/publications
* committee review output -- https://ihe.github.io/publications/
* formal publication web -- http://profiles.ihe.net/${domain}
  * papers/
  * publications/${domain}/volume[1-5]/
    * e.g. http://profiles.ihe.net/ITI/volume1/ch-9.html -- Profile 9: ATNA
    * e.g. http://profiles.ihe.net/ITI/volume2/ITI-20.html -- Transaction ITI-20 - Record Audit Event
  * common among all domains and publication types (supplement, technical framework, or IG)
    * profiles.xml & profiles.html -- master index of all IHE profiles across all domains (similar to https://wiki.ihe.net/index.php/Profiles)
    * actors.xml & actors.html -- master index of all IHE actors across all domains
    * transactions.xml & transactions.html -- master index of all IHE transactions across all domains pointing to narrative 
    * content.xml & content.html -- master index of all IHE content across all domains pointing to narrative
    * vocabulary.html -- equivalent to Appendix C: Namespaces
    * glossary.html -- equivalent to Appendix D: Glossary (not clear if it is an active glossary or uses SKMT Glossary)
    * profiling.html -- equivalent to Appendix E: Profiling
    * statements.html -- equivalent to Appendix F: Integration Statements

# Done:
* automated conversion from word to clean html
  * headers
  * figure titles
  * table titles

# To Do:
* bullets are not clean
* table formats are not consistent
* hyperlinks from volume 1 to 2 and 3
* hyperlinks from volume 2/3 back to 1
* Written procedures for committee approval -> pull request -> publication authority approval
  * similar to what we have with Mary for word supplement, technical framework, whitepaper. 
  * Integration with formal publication web site
* How do we interface and use the SKMT Glossary 
* How to show whitepapers - Proposal is there
* How to show IG published works - Proposal is there -- likely similar to how HL7 publishes these as standalone folders with canonical URI redirects
  * How will IG published works be handled when they achieve Final Text? Do they get integrated? -- IHE-FHIR workgroup assigned

# Need Help:
* Convert figures that are embedded powerpoint slides
* Convert figures that are embedded microsoft draw pictures
* Convert figures that SHOULD be UML diagrams 
* Remove ATNA tables and replace with specific links to Gazelle ATNA equivalent specification
* github webhook to watch checkin content to assure it is always clean html, without microsoft markup, without html features we don't want
