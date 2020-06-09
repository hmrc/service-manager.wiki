# Release to Pypi
This instructions apply to members of the HMRC organisation

### Review and merge the Pull Request.
Review the changes, merge them to master and update your local repository.

### Create a .pypirc configuration file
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
`python setup.py sdist bdist_wininst upload` 

**Note:** Depending on your O/S you may receive the following error during upload of the built artefact. We think this can be ignored:

    Submitting dist/servicemanager-<version>.linux-x86_64.exe to https://upload.pypi.org/legacy/
    Upload failed (400): Invalid value for filetype. Error: Use a known file type.
    error: Upload failed (400): Invalid value for filetype. Error: Use a known file type.

6. Check the [service-manager PyPi repository|https://pypi.org/project/servicemanager/] to ensure that the new version has been uploaded successfully.

7. Exit the virtual env:  
`deactivate`

Bam! Your done