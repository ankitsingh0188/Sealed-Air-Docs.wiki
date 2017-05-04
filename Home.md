# Sealed Air Intranet Upgrade process

This process outlines how to upgrade and patch Sealed Air Intranet upon a new release of Open Atrium (https://drupal.org/project/openatrium).

The Open Atrium project is *realistically* a fork of Drupal, with patches to core Drupal, patches to contrib modules and its own custom modules.

## Upgrade Process
Start this from within the Sealed Air Intranet git repo, it will make it easier. This process is replicated by ```./upgrade.sh```.

1. Create new branch. This should mean that the whole process can be tied into a merge request.
```
git checkout -b new_branch
```

2. Download latest Open Atrium Version
```
drush dl openatrium
```

3. Move sites/ out of docroot/ to a temporary directory
```
$mkdir ./upgrade
$ mv docroot/sites ./upgrade
$ mv docroot/.gitignore ./upgrade
$ mv docroot/.htaccess ./upgrade
$ mv docroot/simplesaml ./upgrade
```

4. Remove docroot
```
$ rm -rf docroot
```

5. Move openatrium into docroot
```
$ mv openatrium-7.x-2.* docroot
```

6. Remove new sites directory
```
$ rm -rf docroot/sites
$ rm -rf docroot/.gitignore
$ rm -rf docroot/.htaccess
```

7. Copy ./sites back into new docroot
```
$ mv ./upgrade/sites docroot/
$ mv ./upgrade/.gitignore docroot/
$ mv ./upgrade/.htaccess docroot/
$ mv ./upgrade/simplesaml docroot/
```

8. Add new files inside docroot.
```
git add docroot/.
```

9. Make commit.
```
git commit -am "Complete replacement of Open Atrium with 7.x-[version-number]"
```

## Re-Apply Patches to Open Atrium Contrib
1. Re-apply patches to openatrium contrib. Patches are located inside the ```patches/``` drectory in the repository.

2. Make commit.
```
git commit -am "Re-apply patches for: [project/patch]"
```

3. Push to origin.
```
git push -u origin my_branch_name
```

4. **FINISHED**

PS. Deployment process is moved to https://gitlab.sealedair.com/drupal/sealedairintra/wikis/sai-deployment page