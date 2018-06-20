Check 
* criterion C (look at [http://www.bioinformatics.org/ncbi2rdf/wiki/](http://www.bioinformatics.org/ncbi2rdf/wiki/) and [https://www.ncbi.nlm.nih.gov/books/NBK3827/#pubmedhelp.How_to_Download_PubMed](https://www.ncbi.nlm.nih.gov/books/NBK3827/#pubmedhelp.How_to_Download_PubMed) and [https://dtd.nlm.nih.gov/ncbi/pubmed/doc/out/180101/index.html](https://dtd.nlm.nih.gov/ncbi/pubmed/doc/out/180101/index.html) and [https://www.ncbi.nlm.nih.gov/books/NBK25497/](https://www.ncbi.nlm.nih.gov/books/NBK25497/))
* adapt score, access, issues and commentaty sections

Feedback
* the license used by PubMed does not seem to always comply with the original licenses of the abstracts it contains, which is highly problematic but is not penalized at all by the current criteria (it is not really a matter of inconsistency of the license...). It could be whortwhile to investigate whether it is an isolated case, and, if not, to add a sub-criterion to take this into account. 
* It could also maybe be interesting to score the ease of finding the license (although, it is, in my opinion less crucial than the previous point) 
* it would definitively be helpful to state explicitly what is meant by "unknown", "repository", "source", "integrator", and "warehouse" and maybe include another option called "other" 
* in case one of the goals of the ReUsable Data Project is to incentivize people to score their data resource, it could be interesting to develop an automatic form where people are presented with questions, can tick boxes and add the required information :) 
* sorry, bit late, especially because they have published their paper but busy with another project
* status of curation is complete because I'm done with it but might be interesting if other people also score it to compare results

# PubMed 

#### Grade
_The grade for the resource as automatically determined by the[criteria violation](http://reusabledata.org/criteria.html)._\
3.5

#### Description 
_A full description of the resource from the resource itself, if possible._ \
PubMed is a free resource developed and maintained by the National Center for Biotechnology Information (NCBI) at the National Library of Medicine® (NLM). PubMed comprises more than 27 million citations for biomedical literature from MEDLINE, life science journals, and online books. Citation may include abstracts and links to full-text content from PubMed Central and publisher web sites


#### Last curated
_(Optional) The ISO 8601 date of when the resource was last curated._ \
2018-06-20

#### Location
_URL for the resource._ \
<https://www.ncbi.nlm.nih.gov/pubmed/>

#### Source type
_(Optional) How the resource relates to the data it contains. Current allowable entries are: "unknown", "repository", "source", "integrator", and "warehouse"._\
integrator

#### Curation status
_Whether or not annotation is complete on this resource. Current allowable entries are: "complete", "incomplete", and "nonpublic"._\
complete

#### Field
_The area of research for the resource._\
biomedical

#### Type
_The type of data the resource contains._\
citations for literature, which may include abstracts and links to full-text content 

#### Categories
_(Optional) Tags to describe the resource and its data._\
biomedical\
literature\
citations\
abstracts

#### Access
_(Optional) Links to the resource's data._\
[Baseline](ftp://ftp.ncbi.nlm.nih.gov/pubmed/baseline)\
[Update Files](ftp://ftp.ncbi.nlm.nih.gov/pubmed/updatefiles)

#### License
_The license that is used by the resource. We use SPDX where we can or: "inconsistent", "public domain", "unlicensed", "all rights reserved", or "custom"._\
custom 

#### License type
_The type of license that is being used. This will be to define compatible data pools in the future; we only use the grossest terms now. If it is not known "unknown" is used. Current possible values are: "unknown", "unlicensed", "copyleft", "permissive", "public domain", "copyright", "restrictive", or "private pool"._\
unknown.\
Indeed, the PubMe's license itself is permissive in that it allows for the reuse, transformation and redistribution of the data in PubMed. But some abstracts are protected by copyrigth, which PubMed does not own, so, in actual facts, part of PubMed's data is under a copyright license (which is stated in PubMed's license). This creates a hybrid situation. 

#### License location
[ftp://ftp.ncbi.nlm.nih.gov/pubmed/baseline/README.txt](ftp://ftp.ncbi.nlm.nih.gov/pubmed/baseline/README.txt)

#### Focused curation
_(Optional) Setting this flag to true indicates that the licensing was combinatorially complicated enough (as is the case in some commercial licenses) that the curator chose to wear a single "hat" during the process. From the site text: "While we try to cover as much of the licensing possibilities of a data resource that we can, in a few cases we may choose a particular "hat" to wear while evaluating to prevent a combinatorial explosion, which may also reduce the clarity of our curations for the community. In these cases, we may take on the role of a (1) non-commercial (2) academic (3) group that is (4) based in the US and trying to (5) create an aggregating resource, noting that other entities may have different results in the license commentary."_\
false 


#### Issues
_(Optional) Structured issues with the license. For every issue discovered with a resource, there should be a corresponding item in the license-issues field that marks the /exact/ violation, along with any comments. This field can be used by resources as the first step to improvement, as well as clarify any surrounding circumstances. Any issues or thoughts about a resource that do not slot into one of the criteria violations can go into the license-commentary field._\
[Criteria A.2.2](http://reusabledata.org/criteria.html#criteria-A.2.2): custom license\
[Criteria B.1](http://reusabledata.org/criteria.html#criteria-B.1): given that some of the abstracts are protected by copyright, a written permission of the copyright owner is required for reuse of those abstract (and NLM does not claim the copyright on the abstracts). \
[Criteria B.2.1](http://reusabledata.org/criteria.html#criteria-B.2.1): idem as for B.1\
[Criteria B.2.2](http://reusabledata.org/criteria.html#criteria-B.2.2): it does not seem like it is possible to have access in an easy way to have access to all abstracts that are under the same license.



#### Commentary
_(Optional) Further commentary on the license, possibly including the though process of the curations and things like locations of additional licenses._\
[Criteria A](http://reusabledata.org/criteria.html#criteria-A): finding the terms and conditions of reuse of PubMed data is quite uneasy: finding them requires to actively look for them (you need to  follow the path _PubMED FAQs_ -> _How can I download PubMed?_ -> _Terms and Conditions_).\
[Criteria B.2.2](http://reusabledata.org/criteria.html#criteria-B.2.2): the PubMed Central (PMC) Open Access (OA) Subset is a part of the total collection of articles in PMC (PMC is an electronic archive of full-text journal articles, offering free access to its contents; PMC contains more than 3 million articles, most of which have a corresponding entry in PubMed). The articles in the OA Subset are made available under a Creative Commons or similar license that generally allows more liberal redistribution and reuse than a traditional copyrighted work. A specific search filter exists to have access to this kind of citations/abstracts (see [OA Subset](https://www.ncbi.nlm.nih.gov/pmc/tools/openftlist/#search-by-license)). This is however only possible for data in PMC but not for all data in PubMed.\
[Criteria C.1](http://reusabledata.org/criteria.html#criteria-C.1): SPARQL dump\
[Criteria C.2](http://reusabledata.org/criteria.html#criteria-C.2): unprotected HTTP/S access for an API or downloads\
General: 
* the terms and conditions of reuse clearly state that "users of the data should acknowledge NLM as the source of the data in a clear and conspicuous manner", which might stand in contradiction with the fact that some of the abstract are protected by copyright owned by the authors or publishers of the paper's abstract. Indeed, NLM clearly states that it does not own the copyritgh of the abstract and, by looking at the [procedure for submitting a citation to PubMed](https://www.ncbi.nlm.nih.gov/pubmed/management/help/submitting/), it does not seem that NLM has the explicit permission to reuse those abstracts. 
* the license used by PubMed does not seem to always comply with the original licenses of the abstracts it contains (which can be different than copyright, see commentary about criteria B.2.2). 


#### Controversial
_(Optional) Marker noting that there was some extended internal discussion or controversy about the evaluation of the licensing terms. If this is marked at "true", the controversy, or a link to a permanent archive of the controversy, must be sufficiently contained in the "license-commentary" to reconstruct the issues._\
false

#### Contacts
_(Optional) Resource contact information, link, email, or whatever is public._\
[info@ncbi.nlm.nih.gov](info@ncbi.nlm.nih.gov)

#### Grants
_(Optional) Semi-structured list of supporting grants._\
TBD
