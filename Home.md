# Ingest SOP's

## Ingest release process 
[Release process using tagged builds](https://github.com/rdgoite/hca-developer-tools#release-process-using-tagged-builds)

```
dev
---o--->
   5ddba2b

staging
---o---o---o--->
           5ddba2b

production
---o---o---o---o
               5ddba2b, d2020-03-08.1
```

## Releasing to dev
1. Create feature branch based from master
2. Create a PR. Indicate the ZenHub ticket.
3. Merge to master
   * Requires tests passing (unit, ingest integration tests) - could deploy image of commit in dev 
   * Requires 1-2 reviewers approval
   * Code coverage should not go down
4. After merge. Tag that commit. You could use the `git release` tool [here](https://github.com/rdgoite/hca-developer-tools/blob/master/gitconfig) (need to add to your .gitconfig). Quay.IO will automatically build images for tagged commits.
5. Redeploy image to dev. See ingest-kube-deployments repo for instructions on [How to Deploy](https://github.com/HumanCellAtlas/ingest-kube-deployment#deploy-and-upgrade-ingest-applications)
6. Make sure all tests are passing (unit, ingest integration/e2e tests).
7. Merges that result in failed End-To-End tests should be fixed in `30 minutes`. Developers should collaborate to fix the issue if possible or make the decision to roll back.
8. If tests are failing because of the changes, try fix within an hour. redeploy back the previous image and fix the tests in dev. 

If we have some extra instructions for deployment, we could note it in the changelog. (not really sure where to put this)

## Releasing to staging and prod
1. Give a heads up during stand up meeting.
2. Update changelog.
3. For production release, add version tag dYYYY-MM-DD.<release-count> (e.g. d2020-03-08.1). If there were 2 releases for that day, the second tag will be d2020-03-08.2
3. Send message to AIT channel #hca when
- release is starting
- release is completed + release notes


### Release schedule
* Staging Release : 10am every tues before sprint demo
* Prod Release : 10am every tues mid sprint

** Adhoc releases can happen and must be agreed upon by the team.

Release Engineer: https://docs.google.com/spreadsheets/d/1d_K9bk_N3BBSlXbk_F7vP1Cn35eEb-aL0YwpJe5gIFA/edit#gid=0

## Releasing hotfixes
1. Inform the team of the hotfix. Team will decide if hotfix is needed and safe.
2. Branch from the commit hash currently deployed in staging.
3. Tag the commit. Deploy to staging. All tests must passed (DCP tests in staging, ingest tests, unit tests)
5. Make a hotfix release notes
7. Deploy to prod. Make sure all tests passed after hotfix release.


## Links
* [Ingest Integration Tests](https://allspark.dev.data.humancellatlas.org/HumanCellAtlas/ingest-integration-tests?nav_source=navbar)
* [CI/CD Proposal](https://docs.google.com/document/d/14BdwS44lLNb1Nqxw3Xf6GZlUb4XWkg1Tp8wPs-gFoG4/edit#)