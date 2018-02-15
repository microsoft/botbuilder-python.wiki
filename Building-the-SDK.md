To build the SDK:
- Install [Git](https://git-scm.com/downloads)
- Install [Python 3.6.4](https://www.python.org/downloads/)

Clone a copy of the repo:
```bash
git clone https://github.com/Microsoft/botbuilder-python.git
```
Change to the SDK's directory:
```bash
cd botbuilder-python
```

> **Note**: Before instaling the SDK and Unit Tests requirements, it is recommended to install a [Virtual Environments](http://docs.python-guide.org/en/latest/dev/virtualenvs/) manager to keep your system clean.

Run the following commands to install the SDK:
```bash
C:\botbuilder-python>cd libraries\botframework-connector
C:\botbuilder-python\libraries\botframework-connector>python setup.py install
....
C:\botbuilder-python>cd ..\botbuilder-schema
C:\botbuilder-python\libraries\botbuilder-schema>python setup.py install
```

### Run the unit tests
Run the following commands to install the Unit Tests requirements. Make sure to change to the repo's root folder:
```bash
C:\botbuilder-python>pip install -r libraries\botframework-connector\tests\requirements.txt
```

Run the following command to execute the Unit Tests:
```bash
C:\botbuilder-python>pytest

============================= test session starts =============================
platform win32 -- Python 3.6.4, pytest-3.4.0, py-1.5.2, pluggy-0.6.0
rootdir: C:\projects\botbuilder-python, inifile:
plugins: cov-2.5.1
...
```