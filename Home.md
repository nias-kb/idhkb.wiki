# Architecture and Requirements for NIAS Hampi Knowledge Bank (KB)




![KB Modules](https://raw.githubusercontent.com/nias-kb/idhkb/master/Screen%20Shot%202017-02-06%20at%2015.07.37.png)

NIAS KB will have 

A primary archive which is the NIAS Cultural Data Server - the work on which is progressing with Jayant. 
The capability to pull content from the other archive(s),
Annotation services and tools to help annotate the content by workgroups


The artefacts in the data servers will be identified by their metadata and vocabulary that is effectively contributed by the IDH teams with guidance of NIAS KB team.

The utility of KB is seen in its ability to support narratives and exhibits online.

Assistive tools for data analysis, visualization help in both contribution of data by people involved and also for the need of curation.

A search service that spans across all data will be an effective way to find information in the KB for both the end users and the various teams.

## Archival
Data modelling and Semantic Network
Analyze and model available content
Archive content Using Omeka-s as cultural data server which supports cultural heritage data exchange with REST API’s along with Vocabularies specific to Domain
Create vocabularies and metadata for the cultural heritage artefacts on the cultural data server
Manage sites - site administration (Users, items, collections, exhibits and plugins) 


## Presentation
### Visual Design: 

Interaction design (includes Category-based browsing and access to data and navigation thru drone images of hampi)
Data designing: Storytelling/Narrative Demo
Spatial-based or other “realistic” Interfaces for Exploration and Access of Data - The possibility of drone images of Hampi that are annotated and can be used as entry points into kb.

### UI/UX Design and Integration:   
 
Data Visualization interfaces
Curation and collaboration Widgets and interfaces - suggestions, corrections, comments and descriptions
Exhibit and story composition interfaces


## Tooling

Installation, maintenance and Technical administration
Omeka-s installation for archival of artefacts with relevant metadata
Annotation services 
System administration, integration and ongoing support.

### Application Engineering: 

Design, Architect and developing of applications to integrate with the technical architecture requirements
Searching and indexing service with support to search and query by metadata
Newsrack for deliberating on idh concepts and experiencing a mining of concepts using the semantic-network tags
Annotations for workflow management required by curators and/or researchers and  enrichment of data from other cultural data servers and end users

### Integration work:

Integrate different software services, like the search, annotations and others 
Exchange of data with other cultural heritage resources

Development and Documentation of interfaces, data exchange formats for Data Analysis and Visualization, Exhibit builder and Web narratives.

Data analysis and Visualization Interfaces for Exploration and Access of Data
Our goal will be to focus on the development, usability and usefulness of one or two such interfaces, in order to ensure they meet the needs of exploration and finding of data from the knowledge bank to the best extent possible.


Javascript, Web based, html, css, ..


     
Some illustrations for potential data visualization and exploration interfaces
(as seen in mail)


Some components development that we need to **contract** out:

Spatial-based or other “realistic” Interfaces for exploration and access of data - The possibility of drone images of Hampi that are annotated and can be used as entry points into kb.

**Annotations for enrichment of data from external sources and end users**
Developing and adapting Web annotation tools so that people involved with curation can annotate content on omeka-S or other websites whereby a collation of these relevant web content is made available from the KB. Websites such as chaha.in and the NID IDH project one. Need javascript and database knowledge. [A1]


Newsrack for deliberating on idh concepts and experiencing a mining of concepts using the semantic-network tags

Search capability to index and search both text and using metadata structure

Integration work

system administration work

visual design work


## References

A1 https://developer.ibm.com/clouddataservices/2016/05/11/chrome-extensions-pouchdb/
https://github.com/BigBlueHat/annotator-pouchdb
http://www.w3.org/annotation/
# 