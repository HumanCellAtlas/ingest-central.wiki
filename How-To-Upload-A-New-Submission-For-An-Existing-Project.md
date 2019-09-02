A project can be created by adding a Projects Tab in the metadata spreadsheet and uploading it in a submission. You can add more metadata and data in a project by uploading more submissions to it. You can also link the new metadata in your new submission to previously submitted entities in Ingest. For example, you're adding new biomaterials that you want to be linked to a previously submitted donor metadata.

# Linking new metadata to existing metadata in the spreadsheet
You need to have a new spreadsheet which would contain the new metadata. These new metadata can be linked to existing metadata by specifying the UUID in the linking column field in the spreadsheet.

Example:

For the "Specimen from organism" worksheet, to link the specimen to a donor, the linking column field in the spreadsheet could either be:
 - `donor_organism.biomaterial_core.biomaterial_id` : This should contain the id of the donor organism entity in the same spreadsheet
 - `donor_organism.uuid` : This should contain the uuid of the donor organism which was previously submitted

specimen_from_organism.biomaterial_core.biomaterial_id | specimen_from_organism.biomaterial_core.biomaterial_name | donor_organism.uuid | collection_protocol.uuid
--- | --- | --- | ---
specimen_ID_1 | This is a dummy specimen | fb2494d7-34cd-4269-a946-1463f0b9c3af | d6b756fe-fb40-466c-b1c0-c6e20fbd8b20

Please see (TODO ask wrangler for a link to the guide, insert link to the guide ) for more information on how to fill out the spreadsheet.

# Finding the UUIDs of existing metadata in Ingest
You can manually inspect the uuid's in the submission details page.

# Uploading a new submission to be linked to the project
* Find the project in the Ingest UI
https://ui.ingest.staging.data.humancellatlas.org/projects/list. In the search box, type in the keywords (that can match the project title or description) to search the project.

[[https://github.com/HumanCellAtlas/ingest-central/blob/master/wiki/img/project-list-search.png]]

* Click the project uuid link in the project list page to go to the projects details view. 
You should be able to see the submissions under that project.

* If you know the uuid, you can just use it in the url (e.g. https://ui.ingest.integration.data.humancellatlas.org/projects/detail?uuid=1b3f2f8d-c8aa-4c7e-8c7b-03d19b8494e5)

*  To add more submissions to that project, click "Create Submission". (You could also click the "Create Submission" button in the row of the project in the project list page). You will be redirected to the page where you can upload your new spreadsheet to create a new submission. That new submission will be link to that same project. Go back to the project details page and you should be able to see the new submission is added to the list of submissions under that project.

[[https://github.com/HumanCellAtlas/ingest-central/blob/master/wiki/img/project-details.png]]

# Reporting Bugs, Enhancements
We're looking into improving this process in the future, so please don't hesitate to file enhancements or report any bugs in `ingest-central` repository. 