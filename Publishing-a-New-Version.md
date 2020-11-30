# Publishing a New Version (DRAFT)

Versions are numbered as `major.minor` only ***[proposed change]*** and do not include the `micro` component of the version number that is added for maintenance or "patch" versions.  For example the documentation identified as `2.5` would also serve for all maintenance releases such as `2.5.1` and `2.5.2`.  As patches are released, if the documentation needs to be changed the main `major.minor` version of the documentation should be updated, and not create new documents for each maintenance release.  In general, this will happen automatically simply by pushing the changes to the `master` branch.

When a new `major.minor` version of Picard is released, the following steps should be followed.  For this example, the current version is `2.4.4` and we are now releasing version `2.5`.

1. Create a new branch from the master branch, with the new branch name as the `major.minor` of the current release.  In our example, this would be `2.4`.  This will allow later updates specific to the `2.4` family of releases, such as corrections or language translations.  It is unlikely that the documentation for prior releases will need to be updated, but this ensures that such updates can be applied if required, simply be pushing the changes to the appropriate `major.minor` version number branch.

2. Update the version number of the `release` variable in the `conf.py` file, and add the new `major.minor` version number to the `release_list` list in the file.  In our example this would mean setting `release` to `2.5` and adding `2.5` to the `release_list`.  Pushing these updates to the `master` branch will automatically create a `v2.5` path on the website, and create the appropriate links from prior versions.  In addition, the system will automatically update the latest (default) information on the site with the new version number.

3. When publishing a maintenance or "patch" version of the current `major.minor` version, such as `2.5.1`, the `release` variable in the `conf.py` file would be updated -- in this case to `2.5.1` -- but `2.5.1` would not be added to the `release_list`.  When these changes are pushed to the `master` branch, the latest (default) information would be updated automatically as well as the information in the `v2.5` path on the website.  ***[Question: Should the version number displayed be `2.5`, `2.5.1` or `2.5.x`?]***

**Note:** *The system currently relies on subsequent changes to the `master` branch to have the same or higher version number.  Submitting changes with an earlier version number will update the appropriate release branch, but will also place the lower version number in the latest (default) information.*

**Note:** *The system does not currently rely on tags attached to a commit to identify and serve the requested version information.*
