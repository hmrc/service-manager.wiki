first make sure you have virtualenv installed
`pip install virtualenv`

Go into root directory of service manager

Delete existing virtual env
`rm -rf venv`

Create your virtual env
`virtualenv venv`

start your virtual env
`. venv/bin/activate`

note: to test your install locally do `python setup.py install`

increment the build number in setup.py

go to the sm repo root folder
`python setup.py sdist bdist_wininst upload`

Exit the virtual env
`deactivate`

tag the release in git

Bam! Your done