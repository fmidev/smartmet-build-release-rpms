# Building SmartMet Server Opendata RPM Packages in Circle-CI Environment
PERL script **smartbuild** (part of package smartmet-utils-devel) is being used for missing RPM packages (version and/or revision updated in GitHub, but no corresponding version found in smartmet-open or smartmet-open-beta).

Initially a local copy of required GitHub repositories is created according to configuration. In this phase additional smartmet* repositories are cloned from GitHub according to dependencies as required.

After that script **smartbuild** goes through all cloned repositories according to dependencies and checks whether last version (according to the SPEC file present in repository) if found in smartmet-open or smartmet-open-beta:
* packages installed from smartmet-open or smartmet-open-beta if found there
* otherwise RPM packages are built and freshly built packages installed
For example smartmet-library-spine depends on smartmet-utils-devel, smartmet-library-macgyver, smartmet-library-gis and smartmet-library-newbase. Dependencies are tracked recursively and built (or installed) before building or installing package which requires them. Note that packages may be installed or built in different order each time as far as dependency order is obeyed.

After the build **smoke-test.sh** starts `smartmetd` once with the installed plugins and engines, sends a few requests to it and checks the server output for missing symbols, crashes and other fatal errors. A failed smoke test prevents the upload of RPM packages.

Finally:
* all build or install log files are archived and added as build artifact
* all build RPM packages are added as build artifact in form of a single tar archived
* RPM packages are uploaded to smartmet-open-beta in case that there were no errors. Failure to build one on more packages prevents upload. User may decide in this to download tar archive with all successfully built RPM packages from build artifacts and put them in smartmet-open manually if needed
* RPM packages of modules flagged `"noarch": 1` in `smartbuild.json` (test data, Node.js tools) are exported to `rhel/noarch` instead of `rhel/<N>/beta`, but each job uploads them to smartmet-open-beta of its own RHEL version together with the other packages (`$RHEL<N>_BETA_UPLOAD_HOST`). Nothing is uploaded to the RHEL version independent `rhel/noarch` repository.

Possible error cases:
* release and revision of newest packages from smartmet-open or smartmet-open-beta is newer than version from SPEC file : perhaps Git push missing

## Skipping the smoke test (ABI breakage)
When a library has an ABI breaking change, the packages depending on it may need to be rebuilt in several rounds: first the library and the packages which are ready, then the ones depending on them. Until all dependent packages are rebuilt, `smartmetd` is expected to fail in the smoke test and nothing would be uploaded.

For such cases the pipeline has the boolean parameter `skip_smoke_test` (default `false`). Trigger the pipeline manually with it set to `true` to build and upload the RPM packages without running the smoke test:
* CircleCI web UI: **Trigger Pipeline**, add parameter `skip_smoke_test` of type boolean with value `true`
* CircleCI API: `{"branch": "master", "parameters": {"skip_smoke_test": true}}`

Build failures still prevent the upload. Run the pipeline again without the parameter once all dependent packages have been rebuilt, so that the smoke test is run again.

The workflow is run by the scheduled trigger `release-rpm-build` and by manual triggers (web UI or API). Pushes to the repository do not start it.
