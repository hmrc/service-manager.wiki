first make sure you have virtualenv installed
`pip install virtualenv`

start your virtual env
`. ~/venv/bin/activate`

increment the build number in setup.py

go to the sm repo root folder
`python setup.py sdist bdist_wininst upload`

tag the release in git