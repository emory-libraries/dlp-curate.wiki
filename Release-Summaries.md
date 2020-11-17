
# 0.6 [1.0] - Curate Launch and Operations (Oct 2020)
* Source Collection and Deposit Collection relationships for large collection ingest
* Infrastructure monitoring and alerting
* CSV importer enhancements
* Fixity checking enhancements
* Upgrade to Hyrax 3 rc1
* Curate search and display enhancements
* View Preservation Workflows and Events in Hyrax UI
* Restrict deletion activities in Hyrax UI
* Manifest caching and regeneration enhancements
* UI for running selected rake tasks
* On-demand FileSet actions (Regenerate derivatives, Re-characterize)

# 0.5 - Lux Support and Enhancements (June 2020)
* Fixity checking (scheduled, on-demand, and associated Preservation Events)
* Customized IIIF manifest builder and caching; support for additional file downloads
* Customized access controls
* Preferred display logic in thumbnails and IIIF manifest/Universal Viewer
* Enhanced UI for Preservation Event summaries and FileSet details
* Custom indexing for Lux (human readable fields; facet support)
* Automation with AWX
* Backup and restoration
* Large collection ingest performance (collection sizing and nested indexing; disable SOLRSuggest)
* FileSet ordering fix
* Bulk-import preservation workflow metadata
* Bulk-ingest rake tasks (FileSet cleanup, S3 binary check)
* Custom re-indexer for Works, FileSets
* Enhancements/fixes for uploading Collection banner images, assigning thumbnails
* Pre-processor for books (merges Alma, CSV data and generates file manifests from Kirtas and LIMB digitization outputs) 

# 0.4 - Migration and Preservation Ingest (Dec 2019)
* Generation of Preservation Events/audit trail for Works (Validation, Policy Assignment)
* Generation of Preservation Events/audit trail for FileSets (Characterization, File Submission, Virus Check, Message Digest Calculation)  
* Preservation Workflow metadata properties for Works
* Emory-defined Persistent Identifier minting scheme
* SOLR Cloud implementation
* Additional configurations for Emory-managed AWS infrastructure
* Provisioned upload and pre-ingest storage
* Provisioned production storage with cross-region replication
* Configured Library-based viewer, depositor, and manager permissions groups for Collections
* Enabled Virus Scanning (ClamAV, Clamby)
* Generation of multiple checksum types (MD5, SHA1, SHA256)
* Extended multiple Hyrax jobs to accommodate Emory FileSets convention and Preservation Events generation
* Support for creation of complex book objects in UI
* Curate generic work bulk-importer based on Zizia
* Langmuir/DAMS pre-processor
* Assignment of Emory-defined Visibility tiers in Create/Edit work UI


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
