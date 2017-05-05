# Deployment process:

## Accept Merge Requests to develop
1. Log into https://gitlab.sealedair.com and go to https://gitlab.sealedair.com/drupal/sealedairintra

2. Create a merge request from your new branch to ```develop```

3. Accept merge request. Provided that Jenkins is running (to deploy the code) it will automatically be mirrored onto the Dev environment.

## Setup Dev Environment
1. Pull database from prod to dev environments - we will need to make sure that we are using the most recent version of views, permissions etc.

2. Recreate features for features with overrides (enumerate where applicable). This is to be completed for the following features (unless there are no overrides):
  - Sealed Air Intranet Custom
  - Sealed Air Intranet Message Types
  - Sealed Air Intranet Onboarding Checklist
  - Sealed Air Intranet Overrides
  - Sealed Air Intranet Panel Pages
  - Sealed Air Intranet Views
  - Sustainability Charts

3. Download each of the features.

4. Create a new branch for feature overrides (inside the sealedairintra repo).
```
git checkout -b features_overrides-[open-atrium-version-number]
```

5. Replace features inside docroot/sites/all/modules/custom (create a separate commit for all new features ```git commit -am "Update [name of feature]-7.x-1.1 to 7.x-1.2"```).

6. Push all of these changes to GitLab.
```
git push -u origin name_of_branch
```

## Merge feature overrides to develop
1. Log into https://gitlab.sealedair.com and go to https://gitlab.sealedair.com/drupal/sealedairintra

2. Create a merge request from your new branch to ```develop```

3. Accept merge request. Provided that Jenkins is running (to deploy the code) it will automatically be mirrored onto the Dev environment.

## Run feature overrides on Dev environment
1. Log into dev environment to make sure that new features are shown. You should see the new feature numbers.

2. Features revert. This will revert features to the version that you are running from prod.
```
drush @sealedairintra.dev fr <list of updated features> -y
```

3. Watch for output. Should result in ```[Success]```.

## Merge feature overrides to master
1. Log into https://gitlab.sealedair.com and go to https://gitlab.sealedair.com/drupal/sealedairintra

2. Create a merge request from ```develop``` to ```master```

3. Accept merge request. Provided that Jenkins is running (to deploy the code) it will automatically be mirrored onto the Dev environment.

## Run feature overrides on Test environment
1. Pull database from prod to test environments - we will need to make sure that we are using the most recent version of views, permissions etc.

2. Log into test environment to make sure that new features are shown. You should see the new feature numbers.

2. Features revert. This will revert features to the version that you are running from prod.
```
drush @sealedairintra.dev fr <list of updated features> -y
```

3. Watch for output. Should result in ```[Success]```.

4. This is now ready for **UAT TESTING**. Make track of all of the changes and features that have been reverted, ensuring that they are in the changelog and contact the product owner for UAT with a completed changelog.

## Deploy code to production.
1. Providing that the version release has been accepted!

2. Create a tag from master as the version release.
```
git checkout master
git tag 7.50.3
git push --tags && git push acquia --tags
```

3. Make a backup of the prod database. You can revert everything if something goes wrong.

4. At an agreed time. Switch site to **maintenance mode**.

5. Deploy latest tag to production. Normally in Acquia interface.

6. Run feature revert on production.
```
drush @sealedairitra.prod fr <list of updated features> -y
```

7. Provided everything is ok. Switch site back out of maintenance mode.

8. **FINISHED**