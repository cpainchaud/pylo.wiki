PYLO comes with a set of utilities ready to use with any sort of Python/scripting knowledge.


## 1. Installing PYLO-CLI
2 options are available to you:

### Install 'illumio-pylo' with Python pip
Provided you are familiar with Python, you can use pip to install 'illumio-pylo' package. Command line as follow:

```python -m pip install illumio-pylo```

### Use precompiled binaries (Windows only)
As a Windows user, you can download pylo-cli.exe from the release page [here](https://github.com/cpainchaud/pylo/releases)


## 2. Creating PCE Profiles
Since the main purpose of PYLO and its utilities is to manipulate Illumio PCE data, it will need to know details about your PCE(s) like FQDN, port, organization ID and some credentials (API users and keys).

### Create an API key
Start by logging into your Illumio PCE admin console and create an API user and key. Take note of both them as well as the Organization ID.

### Use PYLO-CLI credential-manager to create and save the profile
```
_> pylo-cli cred-manager create 
* Started Pylo CLI version 0.3.1
**** CRED-MANAGER UTILITY ****
> Input a Profile Name (ie: prod-pce): my-new-test-profile
* Checking if a credential with the same name already exists...OK!
> PCE FQDN (ie: pce1.mycompany.com): scp3.illum.io
> PCE Port (ie: 8443): 443
> Organization ID: 15225
> API User: api_xxxx
> Verify SSL/TLS certificate? Y/N: y

Recap:
Name: my-new-test-profile
FQDN: scp3.illum.io
Port: 443
Org ID: 15225
API User: api_xxxx
Verify SSL: True

> API Key: **** hidden input ****
> Encrypt API? Y/N: n
> Create in current workdir (C:\Users\christophe.painchaud\Documents\repos\pylo-workdir)? If not then user homedir will be used.   Y/N : y
* Creating credential...OK! (C:\Users\christophe.painchaud\Documents\repos\pylo-workdir\credentials.json)
```
You can then confirm your profile was created:
```
_> pylo-cli credential-manager list
cred-manager list 
* Started Pylo CLI version 0.3.1
**** CRED-MANAGER UTILITY ****
 Name                URL                                      API User               Originating File         
 ilo-demo28          demotest28.ilabs.io:8443                 api_xxxx  C:\Users\xxxx/.pylo/credentials.json
 scp3-test           scp3.illum.io:443                        api_xxxx  C:\Users\xxxx/.pylo/credentials.json
```
And even test it:
```
_> cred-manager test 
* Started Pylo CLI version 0.3.1
**** CRED-MANAGER UTILITY ****
* Profile Tester command
> Input a Profile Name to test (ie: prod-pce): test-prod
Selected profile:
 - Name: kpmg-prod
 - FQDN: eu-scp13.illum.io
 - Port: 443
 - Org ID: 3670019
 - API User: api_1xxxxx
 - Verify SSL: True
* Testing credential...OK!
```

## 3. PYLO-CLI syntax
General syntax is:
```
pylo-cli --pce **<PROFILE_NAME>**  **<COMMAND>** [options...]
```
Example:
```
pylo-cli --pce company-prod workload-import --input-file import.xlsx
```
Hopefully this program is using standard arguments helper, available with --help:
```
_> pylo-cli --help
usage: cli [-h] [--pce PCE] [--debug] [--use-cache] [--version]
           {rule-export,workload-used-in-rules-finder,workload-update,ven-duplicate-remover,workload-export,iplist-import,pce-objects-cache-updater,ven-upgrade,workload-import,ven-idle-to-visibility,workload-reset-ven-names-to-null,cred-manager,iplist-analyzer,ven-compatibility-report-export}
           ...

PYLO-CLI: Illumio API&More Command Line Interface

positional arguments:
  {rule-export,workload-used-in-rules-finder,workload-update,ven-duplicate-remover,workload-export,iplist-import,pce-objects-cache-updater,ven-upgrade,workload-import,ven-idle-to-visibility,workload-reset-ven-names-to-null,cred-manager,iplist-analyzer,ven-compatibility-report-export}
    rule-export
    workload-used-in-rules-finder
    workload-update
    ven-duplicate-remover
    workload-export
    iplist-import
    pce-objects-cache-updater
    ven-upgrade
    workload-import
    ven-idle-to-visibility
    workload-reset-ven-names-to-null
    cred-manager
    iplist-analyzer
    ven-compatibility-report-export

options:
  -h, --help            show this help message and exit
  --pce PCE             hostname of the PCE
  --debug               Enables extra debugging output in Pylo framework
  --use-cache           For developers only
  --version             Prints the version of the Pylo CLI

```

Also each utility has its own help menu and so on:
```
_> pylo-cli cred-manager --help
usage: cli cred-manager [-h] {list,test,create} ...

positional arguments:
  {list,test,create}
    list              List all credentials
    test              Test a credential
    create            Create a new credential

options:
  -h, --help          show this help message and exit

_> pylo-cli cred-manager create --help
usage: cli cred-manager create [-h] [--name NAME] [--fqdn FQDN] [--port PORT] [--org ORG] [--api-user API_USER] [--verify-ssl VERIFY_SSL]

options:
  -h, --help            show this help message and exit
  --name NAME           Name of the credential
  --fqdn FQDN           FQDN of the PCE
  --port PORT           Port of the PCE
  --org ORG             Organization ID
  --api-user API_USER   API user
  --verify-ssl VERIFY_SSL
                        Verify SSL
```