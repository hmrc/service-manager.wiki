Follow [this document](http://peterdowns.com/posts/first-time-with-pypi.html) to setup your local environment for releasing. Your ~/.pypirc file should contain your pypi username and password. There is one index server: pypi and the repository is https://pypi.python.org/pypi


Before doing anything, run the tests: `./jenkins.sh` (mongo needs to be running for tests)

If they pass then...

1. Ensure virtualenv is installed (might require superuser):  
`pip install virtualenv`

2. Change to service-manager directory

3. The following will, in order, delete existing virtual env, create a new virtual env and start your venv:  
`rm -rf venv && virtualenv venv && source venv/bin/activate;`

  *Note:* to test your install locally run `python setup.py install`

4. Increment the build number in `setup.py`

5. From the service-manager directory again  
`python setup.py sdist bdist_wininst upload`

6. Exit the virtual env:  
`deactivate`

7. Push your changes and open a PR

Bam! Your done