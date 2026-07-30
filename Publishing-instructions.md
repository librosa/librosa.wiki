The following steps should be taken when preparing a new librosa release.

1. Update the changelog with all issues and/or PRs tagged for the target release.
2. Update AUTHORS.md and .zenodo.json
3. Update `librosa/version.py` to match the target release number
4. When the above are merged into main, draft a new release.  Preferably a release candidate (rc0) first.  This will trigger the following automations in the background:
    - Build and publish the documentation site
    - Upload the package pypi (with maintainer approval)
    - Generate a new DOI through Zenodo
5. After the Zenodo DOI has been created, run the `Update zenodo DOIs` action in the `librosa-data` repository.  This will update the version and bibtex indices automatically.
6. Finally, update the conda-forge receipt in `librosa-feedstock` repository and create a PR.