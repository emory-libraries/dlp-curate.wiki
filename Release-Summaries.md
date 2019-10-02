# 0.3 - Basic Deposit and Editing (Sept 2019)
* Migration to Emory-managed AWS@Emory platform
* Customized metadata editing form for works: grouping fields into sections; validation for EDTF dates and URIs; controlled vocabulary configuration (local terms, rightsstatement.org values, Creative Commons Licenses, GeoNames, Library of Congress Subject Headings and Name authority, Getty Art & Architecture Thesaurus)
* Customized FileSet builder form: enables uploading multiple files to FileSets and assigning PCDM file use context to each (Master File, Intermediate File, Service File, etc.) 
* Customized Visibility settings
* Collections metadata customizations
* Customized Collection Type
* Preview of populated metadata on view work pages
* Preview of populated metadata on view Collection pages
* Deposit to S3 through Fedora
* Shibboleth authentication and restriction of self-registration for user accounts
* Display of parent-child relationships on work pages
* Basic IIIF support and Universal Viewer on work pages

# 0.2 - Models and Metadata (April 2019)
* Configured generic work model
* Configured Emory-defined Archival Information Package (AIP) segments and File Use categories (Primary Content Files, Supplemental Content Files, Supplemental Preservation Files)
* Configured object-level properties from DLP Metadata Profile for Descriptive, Rights, Administrative Metadata
* Removed Hyrax Basic Metadata for Works and File Sets 

# 0.1 - Environments Setup (March 2019)
* Established AWS infrastructure
* Provisioned servers and domain names
* Configured RDS
* Installed SOLR
* Installed Fedora 4.7.x 
* Installed Cantaloupe image server
* Installed Hyrax 3.x and dependencies
* Installed background workers
* Capistrano deployment
* Integrate CI tools
* Ansible scripts
* Shibboleth integration
* Administrator permissions group for Hyrax
