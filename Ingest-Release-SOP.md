## Ingest release process 
[Release process using tagged builds](https://github.com/rdgoite/hca-developer-tools#release-process-using-tagged-builds)

```
dev
---o--->
   5ddba2b

integration
---o---o--->
       5ddba2b

staging
---o---o---o--->
           5ddba2b, v1.0.rc

production
---o---o---o---o
               5ddba2b, v1.0.rc, v1.0
```

## Releasing to dev and integration
1. Create feature branch based from master
1. Create a PR. Indicate the ZenHub ticket.
1. Before merging to master your branch must have:
   * Tests that are green (unit, ingest integration tests)
     * Deploy image of feature branch in dev to run ingest integration tests
   * A reviewer's approval.
   * In the future, code coverage that doesn't go down (implementation of this policy tbd).
1. After merge, if the tests do go red then:
   * The committer should notify the team and fix ASAP, asking for help if required or
   * Rollback the change and fix in the branch.
1. If the tests are green, then after merge tag the commit. You could use the `git release` tool [here](https://github.com/rdgoite/hca-developer-tools/blob/master/gitconfig) (need to add to your .gitconfig). Quay.IO will automatically build images for tagged commits.
1. Redeploy image to dev and integration. See ingest-kube-deployments repo for instructions on [How to Deploy](https://github.com/HumanCellAtlas/ingest-kube-deployment#deploy-and-upgrade-ingest-applications)
1. (TBD) Update integration changelog. This will help the release engineer to know which components and what changes are needed to be release in staging. If we have some extra instructions for deployment, we could note it in the changelog. (not really sure where to put this)


## Releasing to staging and production
1. All changes in integration will soon be promoted to staging -> production in line with the DCP release 
[SOP: Releasing New Versions of DCP software](https://allspark.dev.data.humancellatlas.org/dcp-ops/docs/wikis/SOP:%20Releasing%20new%20Versions%20of%20DCP%20Software)
2. After promotion move promoted feature/fix tickets to the appropriate [environment Zenhub pipeline](https://app.zenhub.com/workspaces/ingest-dev-5cfe1cb26482e537cf35e8d1).


## Releasing hotfixes
1. Inform the team of the hotfix. Team will decide if hotfix is needed and safe.
2. Branch from the commit hash currently deployed in staging.
3. Tag the commit. Deploy to staging. All tests must passed (DCP tests in staging, ingest tests, unit tests)
5. Make a hotfix release note in DCP Release Notes directory
6. Inform DCP Release manager(currently Rhian) 
7. Deploy to prod. Make sure all tests pass.
2. After deployment move promoted feature/fix tickets to the appropriate [environment Zenhub pipeline](https://app.zenhub.com/workspaces/ingest-dev-5cfe1cb26482e537cf35e8d1)


## Releasing other code changes
All other changes that aren't directly executable DCP code or tests also need to be in a PR and reviewed before merging to master. This includes changes to infrastructure code (e.g. database backup jobs) and integration test code.


## Links
* [DCP Integration Tests](https://allspark.dev.data.humancellatlas.org/HumanCellAtlas/dcp?nav_source=navbar)
* [Ingest Integration Tests](https://allspark.dev.data.humancellatlas.org/HumanCellAtlas/ingest-integration-tests?nav_source=navbar)
* [DCP Release Notes](https://drive.google.com/drive/u/0/folders/16BU1y3n1SD7D5Q1NNk0YUgs4NG7ArWiu)
