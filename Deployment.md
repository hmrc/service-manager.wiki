STOP: Before doing anything, run the tests './jenkins.sh'... (mongo needs to be running for tests) If they pass then:

first make sure you have virtualenv installed
`pip install virtualenv`

Go into root directory of service manager

The following will, in order, delete existing virtual env, create a new virtual env and start your venv
`rm -rf venv;
virtualenv venv;
. venv/bin/activate;`

note: to test your install locally do `python setup.py install`

increment the build number in setup.py

go to the sm repo root folder
`python setup.py sdist bdist_wininst upload`

Exit the virtual env
`deactivate`

tag the release in git

Bam! Your done