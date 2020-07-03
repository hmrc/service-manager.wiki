# Release to Pypi
These instructions apply to members of the HMRC organisation

Changes should be made on a branch and a Pull Request raised.

> As well as the required changes, the PR should increment the version number in `setup.py`.

**Steps to release a new version:**

1. Review the changes in the PR. A travis build as well as a PR builder on Jenkins should kick off automatically and build and run the tests
1. If all tests pass, and you are happy with the changes, merge the PR
1. In build Jenkins, run the `service-manager` job, with the option selected to release to artefactory
   1. Optional step: In _labs_ build Jenkins, you can run the `service-manager-pypi-release` job to release the new artifact to [test.pypi](https://test.pypi.org/project/servicemanager/)
1. Test out the new released build. This can be installed via pip by pointing at either artefactory or test.pypi (if optional step taken above):
   
   **From Artefactory:**
   ```
   pip install servicemanager==1.8.3 --index "https://artefacts.tax.service.gov.uk/artifactory/api/pypi/hmrc-pips-local/simple" --extra-index- 
   url=https://pypi.org/simple/
   ```
   **From test.pypi:**
   ```
   pip install servicemanager==1.8.3 -i https://test.pypi.org/simple/ 
   ```
   > N.B. Change the version to the one released
1. If you're happy with the new release, run the `service-manager-pypi-release` on the _live_ build server to push it to [pypi](https://pypi.org/project/servicemanager/).

Done. Anyone using servicemanager should now be able to upgrade their local install with:

```
pip install servicemanager --upgrade
```

### Releasing manually via `tox`

> This is only provided for reference. You should use the build jobs described above for releasing

Releasing is handled via [tox](https://tox.readthedocs.io/en/latest/), and using [twine](https://pypi.org/project/twine/)

First, ensure you have tox installed:

```
pip install tox
```

Then set env vars for the release repository:
```
export TWINE_REPOSITORY_URL=<yourrepo>
export TWINE_USERNAME=<username>
export TWINE_PASSWORD=<password>
tox -e release
```

> N.B. for uploading to test.pypi.org and pypi.org, the username will always be `__token__` and the password should be
> an API token that you have generated in the account

### Releasing manually without tox

> This is only provided for reference. You should use the build jobs described above for releasing

#### Create a .pypirc configuration file
This file holds your information for authenticating with PyPI
```
[distutils]
index-servers =
  pypi

[pypi]
repository=https://upload.pypi.org/legacy/
username=FOO
password=BAR
```
This is just to make your life easier, so that when it comes time to upload you don't have to type/remember your username and password. Make sure to put this file in your home folder – its path should be ~/.pypirc.

### Publish a new version
1. Change to service-manager directory
2. Increment the build number in `setup.py`, commit and push the change to master
3. Ensure virtualenv is installed (might require superuser):  
`pip install virtualenv`
4. The following will, in order, delete existing virtual env, create a new virtual env and start it:  
`rm -rf venv && virtualenv venv && source venv/bin/activate;`

**Note:** The service-manager build and release process is not yet compatible with Python 3, until it is the above command _must_ be run inside a Python 2.x environment. You might need to tailor the `virtualenv` command in order to ensure this (or use pyenv to set the local Python environment to a 2.x version first). If you try and build in a Python 3.x environment you will get this error: `LookupError: unknown encoding: mbcs`

5. From the service-manager directory again  
`python setup.py sdist upload` 

6. Check the [service-manager PyPi repository](https://pypi.org/project/servicemanager/) to ensure that the new version has been uploaded successfully.

7. Exit the virtual env:  
`deactivate`