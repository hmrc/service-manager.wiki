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

2. Export an environment variable called RELEASE_VERSION with the version number you would like to publish

3. Ensure virtualenv is installed (might require superuser):  
`pip install virtualenv`

4. The following will, in order, delete existing virtual env, create a new virtual env and start it:  
`rm -rf venv && virtualenv venv && source venv/bin/activate;`

5. From the service-manager directory again  
`python setup.py sdist bdist_wininst upload`

6. Exit the virtual env:  
`deactivate`

Bam! Your done