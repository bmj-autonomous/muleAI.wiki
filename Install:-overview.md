<!--- *Testing TOC...*
* [Installation on RPi](#installation-on-rpi)
* and --->



1. The github repo is [cloned](#1-clone-repo) to local. 
1. The repo package is [installed](#2-install) `pip install setup.py`
    1. The [setup.py](https://github.com/MarcusJones/donkey_ai/wiki/Install:-options-in-setup.py) script has various options set
    1. An egg link is created ./anaconda3/lib/python3.6/site-packages/donkeycar.egg-link, pointing to the local git repo
    1. A CLI [entry point](#entry_points) is created at /bin/donkey = `execute_from_command_line()`; 
1. From the [donkey CLI](#3-donkey-command), the [createcar](#31-donkey-createcar) command is called

# 1. Clone repo
`git clone ...`

# 2. Install
After setup and pull of the repo, the package is installed;

~~~
pip install -e donkeycar
~~~

The flag -e: Install a local project in "editable" mode. 

Alternatively, 
~~~
python setup.py install
~~~

Does the same, except with no pip environment tracking. 



# 3. donkey command

When calling 'donkey' at CLI, the /bin/donkey file is called;
~~~
#!/home/batman/anaconda3/bin/python
# EASY-INSTALL-ENTRY-SCRIPT: 'donkeycar','console_scripts','donkey'
__requires__ = 'donkeycar'
import re
import sys
from pkg_resources import load_entry_point

if __name__ == '__main__':
    sys.argv[0] = re.sub(r'(-script\.pyw?|\.exe)?$', '', sys.argv[0])
    sys.exit(
        load_entry_point('donkeycar', 'console_scripts', 'donkey')()
    )
~~~

Therefore, the defined mapping `donkeycar=donkeycar.management.base:execute_from_command_line` is loaded, and the `execute_from_command_line()' function is called. 

## 3.1 donkey createcar

Default setup:
`donkey createcar --path ~/d2`

Other options;
* `--path` path where to create car folder
* `--template` name of car template to use
* `--overwrite` should replace existing files

This command performs the following steps;
1. Creates base path and folders /models, /data, /logs
1. Copies the template file (default is `donkey2.py`) into `/manage.py`
1. Copies `config_default.py`  into `config.py`


