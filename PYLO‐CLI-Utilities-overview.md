# workload-import
Create Unmanaged Workloads from a CSV/Excel file.
## Prerequisites
You will need a CSV or Excel file as an input
You can find templates [Excel Template](https://github.com/cpainchaud/pylo/blob/master/illumio_pylo/utilities/resources/workloads-import-example.xlsx) or
here [CSV Template](https://github.com/cpainchaud/pylo/blob/master/illumio_pylo/utilities/resources/workloads-import-example.csv)

The important columns are  and must be named exactly 'hostname', 'label:<label_dimension>' (ie: label:role) and of course 'ip' as a list of comma (,) separated list of IP address for the workload to be created.
## Overview of the logic
Program will download existing labels and workloads from the PCE then parse the Excel and CSV and make some sanity checks:
* hostnames from the CSV are not colliding with some workloads in the PCE, if so it will ignore these entry (can be controller via collision control options in the cli arguments)
* IP addresses from the CSV are not colliding with some workloads in the PCE, if so it will ignore these entry (can be controller via collision control options in the cli arguments)
* List all labels required to create Workloads. If any Label is missing, it will propose to create them interactively
* Make a final list of Workloads to be created and confirm if you want to proceed (by default it's not proposed, for safety reasons, requires additional CLI arguments to proceed.
* Whatever option is chosen, a CSV+Excel report will be generated to review the proposed/implemented changes with explanation where required.
## Command Line Examples
* Simple dry-run without any option:

        pylo-cli --pce prod-pce workload-import -i import.xlsx

* Run again but this time try to create Unmanaged Workloads

        pylo-cli --pce prod-pce workload-import -i import.xlsx --proceed-with-creation
***
***
# workload-update

