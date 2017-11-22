#### Pip
Install [pip](https://pypi.python.org/pypi/pip)

#### Install Service Manager
```
sudo pip install servicemanager
```
Or if you want to upgrade to the newest
```
sudo pip install servicemanager --upgrade
```
note: you may need to use sudo to install

#### Tab-completion

From 0.0.13, servicemanager can use [argcomplete](https://pypi.python.org/pypi/argcomplete) to provide tab completion in bash.
In order to enable this, put the following in `.bashrc` or `.profile` in your home directory:

```bash
eval "$(register-python-argcomplete sm)"
```