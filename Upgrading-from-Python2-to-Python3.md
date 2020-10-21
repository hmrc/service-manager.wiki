_This is still a work-in-progress, its currently being written._

#### Remove shell profile references
Remove any references to servicemanager from your shell profile. You may have the line below:

    source ~/servicemanager/bin/activate

#### Install and use Python 3
For installing versions of Python, we recommend using [pyenv](https://github.com/pyenv/pyenv).

#### Install [pipx](https://pipxproject.github.io/pipx/)

Make sure `python` resolves to Python3 before running this step:

    python -m pip install --user pipx

#### Install servicemanager

    pipx install servicemanager

#### Update service-manager-config
service-manager-config has some additional options to allow running Python processes.


#### Troubleshooting

There is a small script in [Troubleshooting-Installations](https://github.com/hmrc/service-manager/wiki/Troubleshooting-Installations) that may assist in diagnosing issues with your Python setup, and servicemanager installation.

**Note: Sourcing content from the Internet into your shell is convenient, but not always safe. Verify the contents of the script before running the command below:**

    source <(curl -s https://raw.githubusercontent.com/wiki/hmrc/service-manager/Troubleshooting-Installations.md)