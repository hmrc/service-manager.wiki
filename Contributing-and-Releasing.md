Read this document about releasing and ensure you have your .pypirc file setup with your pypi username and password. There is one index server: pypi and the repository is https://pypi.python.org/pypi


Before doing anything, run the tests: `./jenkins.sh` (mongo needs to be running for tests)

If they pass then...

1. First make sure you have virtualenv installed (might require superuser):  
`pip install virtualenv`

2. Make sure you're in the root directory of service-manager

3. The following will, in order, delete existing virtual env, create a new virtual env and start your venv:  
`rm -rf venv && virtualenv venv && source venv/bin/activate;`

  *Note:* to test your install locally run `python setup.py install`

4. Increment the build number in `setup.py`

5. From the root folder again  
`python setup.py sdist bdist_wininst upload`

6. Exit the virtual env:  
`deactivate`

7. Push your changes and open a PR

Bam! Your done