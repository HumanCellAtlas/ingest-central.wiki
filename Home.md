# DCP Ingest Wiki

This wiki compiles guidelines and standard operating procedures (SOPs) for maintaining and operating the DCP Ingest platform. SOPs that are in other documentation (e.g. Google Docs) will be migrated here over time. Links to the Google docs are in [the Google master document](https://docs.google.com/document/d/1sMxKPh1d_RwTwCSSX-8PzcBeQWeynwcUrXKUOyIV3xc/edit?pli=1#heading=h.gtjks9d07wll).

## Organization
* [[Ingest dev team roles]]
* [Onboarding](https://github.com/HumanCellAtlas/ingest-central/wiki/Onboarding)
* [[Offboarding]]
* [[Sprint planning and tracking]]

## SOPs
### General
* [[Ingest release SOP]]
* [Ingest Development, Testing, Release and Operations SOP](https://docs.google.com/document/d/1kZURj3Upb6w5ijfI8fwGozHGfO7IJN6CxfkoC0ZFEaQ) - An older document that may still contain some useful info. Needs to be fully migrated to this wiki.
* [Release Manager Runbook](https://allspark.dev.data.humancellatlas.org/dcp-ops/docs/wikis/Ingest-Runbook)
* [Ingest Kubernetes deployment instructions](https://github.com/HumanCellAtlas/ingest-kube-deployment/blob/master/README.md)
* [Backup](https://github.com/HumanCellAtlas/ingest-kube-deployment/blob/master/infra/helm-charts/mongo/charts/ingestbackup/README.md)
* [[Upload Service]] - ingest team specific information on setting the up the upload service.

### Bundles
* [[Track Duplicate Bundles]]
* [Retry Failed Bundles](https://github.com/HumanCellAtlas/ingest-central/wiki/Retry-Failed-Bundle-Exporting)
* [Collect bundles for a particular submission](https://github.com/HumanCellAtlas/ingest-central/blob/master/scripts/submission-index/src/app.py)

## Guides
* [[CI/CD in ingest]]
* [Setting up Git Secrets](https://github.com/HumanCellAtlas/ingest-central/wiki/git-secrets-setup)

## Instructions
These are user-level instructions. At some point they will be migrated into a readthedocs.
* [[Making a new submission via a spreadsheet]]
* [[Updating metadata through spreadsheets]]
* [[How To Upload A New Submission For An Existing Project]]
* [Ingestion to archives instructions](https://docs.google.com/document/d/1S4fyCSqB3nLrCUssNMwSp6ff8tmeipMi_slnXW2Lrq4)
* [[Data Contributors Spreadsheet Quick Guide]]
