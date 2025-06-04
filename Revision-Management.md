This article covers overall management of http://profiles.ihe.net, and the use of [Publications](https://github.com/IHE/publications) repository as the management solution.

# Overall

The http://profiles.ihe.net is the web site where formal technical specifications from IHE will be published. This is distinct from the http://www.ihe.net where other materials including marketing, organizational, and background are published. The two web sites are intended to work together. Generally the http://profiles.ihe.net is intended to only take over for the portion of the http://www.ihe.net that was published as https://www.ihe.net/resources/technical_frameworks/

The profiles web site is a minimal environment, to better enable the IHE domains to dictate exactly how the content is presented. The reason that the profiles web site is needed is the move from publishing PDF as the formal specification, and the move to publishing formal specifications in html form with various other file types as support (e.g. within a FHIR Implementation Guide are xml, json, and other artifacts). The www.ihe.net was not able to meet these needs and is more focused on providing a platform for organizational content that benefits from the platform framework.

The layout of the profiles web site is explained on the [Publication layout](https://github.com/IHE/publications/wiki/publication-layout) page.

# Gross change management

The [IHE Profiles](https://profiles.ihe.net) web site content is managed on the [Publications](https://github.com/IHE/publications) github repository. The [Publications](https://github.com/IHE/publications) github repository will be used for gross level revision control, and access to historical content. That is to say that some content will be managed more finely in other ways.

Some content will be managed only within the [Publications](https://github.com/IHE/publications) repository, such as the ITI Technical Framework final-text volumes. This content is considered rather stable, so the changes would be minimal. These changes will typically be driven by formal Change Proposal process. Initially the Change Proposal process will continue as historically done using WORD documents with simple editorial markup, balloted using email and zip files. Once approved these will be applied to [Publications](https://github.com/IHE/publications) with reference to the Change Proposal identifiers. Eventually this may be converted to using GitHub issues, but the Issues likely would need to be managed in a domain specific way, so this would argue that using the [Publications](https://github.com/IHE/publications) repository [Issues](https://github.com/IHE/publications/issues) mechanism should not be used for that purpose, but is used for overall change management and changes to general chapters. 

Some content may be managed in an independent repository; such as supplements, white papers, and Implementation Guide authored content. In these cases the changes are managed in that repository, and only when that content reaches a "ready for publication" like status, will a html output be prepared and submitted as a Pull-Request to the [Publications](https://github.com/IHE/publications) repository with one explanation of why. This pull-request explanation is what I refer to above as "gross". Where the more fine grain details are managed in that independent [IHE managed github](https://github.com/IHE) repository. The pull-request would be initiated by the domain specific committee following that domain's governance process.

# Continuous deployment ready

The [Publications](https://github.com/IHE/publications) repository will be fluid, taking on changes that are each approved by the appropriate domain. As discussed above these changes would be gross level changes and not fine-grain day-to-day changes. These changes would follow the governance of the domain in which the content is to be published. That is to say changes in the ITI folder should only be approved by the ITI committee. Thus only ready to publish content should be submitted to the [Publications](https://github.com/IHE/publications) repository. The [Publications](https://github.com/IHE/publications) repository should be considered a staging area on behalf of all of IHE. Domains should be careful to submit content that is ready for publication.

The fluid nature of [Publications](https://github.com/IHE/publications) repository means that at anytime it should be ready for deployment onto the [profiles.ihe.net] web site. This is a principle of continuous development / continuous deployment.

# Deployment

For [Publications](https://github.com/IHE/publications), there will need to be a decision point made that the content is ready for publication. This is not unlike what is done today on a WORD/PDF basis. Likely similar trigger events will happen with the [Publications](https://github.com/IHE/publications).

The domain committee determining that their supplement (e.g., IG, Profile, whitepaper) is ready for publication. The domain committee co-chairs will contact Mary to start the publication process. The domain committee must assure that their supplement is fully ready to be published, that all issues are resolved, and the committee has reviewed carefully the quality of the product.

This publication process is initiated by the creation of a [github issue on the publications repo](https://github.com/IHE/publications/issues) indicating what is to be released, what version, why, etc.  At this point IHE will follow a similar process as we do today with WORD/PDF. There is a review of the changes relative to a set of criteria, including appropriate copyright and crediting. This review makes sure that the content is appropriately marked as a revision as appropriate. 

The content will be moved from [Publications](https://github.com/IHE/publications) to [Profiles](https://profiles.ihe.net) and a check for quality between the IHE staff and the co-chairs of the domains affected.

Any changes that are needed during this deployment step will be reflected back on the [Publications](https://github.com/IHE/publications) repository, and back to the domain committee Github repository.

## IG Publications

The process for converting an Implementation Guide to a html publication is documented as [IG Build for Publication](https://github.com/IHE/supplement-template/wiki/IG-build-for-Publication).

## Revision

The [Publications](https://github.com/IHE/publications) and thus [Profiles](https://profiles.ihe.net) are grossly revision tracked, while the content is individually revision tracked. For example the ITI Technical Framework has a version related to the annual revision cycle that is is managed under. However the move of content from [Publications](https://github.com/IHE/publications) repository over to the [Profiles](https://profiles.ihe.net) web site will be revision managed as well. It is at this level that the revision marking in the [Publications](https://github.com/IHE/publications) repository will be used to tag a snapshot that would be retrievable in the future.  

When the content of [Publications](https://github.com/IHE/publications) is moved to [Profiles](https://profiles.ihe.net), and after quality checks; then a GitHub "tag" will be created in the [Publications](https://github.com/IHE/publications) repository with explanation of what was released, including the sub-version numbers of any content that was updated. 

# Archive

The GitHub tags will allow committee members and the general public to get a gross change log of changes at that tag relative to the previous tag; and will enable the download of the content as it was at the time of that tagging. This will thus be our mechanism for maintaining an archive.

These tags may be exposed in some way other than the [Publications](https://github.com/IHE/publications) tag user interface.
