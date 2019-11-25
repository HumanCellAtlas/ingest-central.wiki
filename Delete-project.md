# Delete project
This procedure is to delete a project from the Ingest database. This will not delete referenced entities that belong to other projects. It will not delete data from the Datastore - please ask the datastore directly if you also need this done.

# Steps
1. Use the [`generate_redaction_manifest.py`](https://github.com/HumanCellAtlas/ingest-client/blob/master/ingest/utils/generate_redaction_manifest.py) script to find the entities that need to be deleted for a project.
2. ???
3. Profit