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
# Workload-Export
Export workloads to a CSV/Excel file.

## Overview of the logic
The program will export workloads from the PCE to a CSV or Excel file. It provides options to filter the workloads based on certain fields like hostname, app, and IP. The program also allows you to control the output format (CSV, Excel, or both) and the directory where the output files will be saved.

## Command Line Arguments

The `workload-export` command accepts the following arguments:

- `--output-dir`: Specifies the directory where the output files will be saved.
- `--verbose, -v`: Enables verbose mode.
- `--filter-file, -i`: Specifies the CSV or Excel input filename for filtering.
- `--filter-file-delimiter`: Specifies the CSV field delimiter.
- `--filter-fields`: Specifies the fields on which you want to filter on. Choices are 'hostname', 'app', 'ip'.
- `--keep-filters-in-report`: If set, keeps filters information in the export file (to do a table joint for example).
- `--save-location`: Specifies the folder where this script will save the generated Excel report.
- `--csv-output-only`: If set, generates only the CSV output file, no Excel file.
- `--excel-output-only`: If set, generates only the Excel output file, no CSV file.

## Command Line Examples
* Export workloads without any filter:

        pylo-cli --pce prod-pce workload-export --output-dir ./exports

* Export workloads with a filter:

        pylo-cli --pce prod-pce workload-export --filter-file filter.xlsx --filter-fields hostname --output-dir ./exports

* Export workloads with a filter and keep filters in the report:

        pylo-cli --pce prod-pce workload-export --filter-file filter.xlsx --filter-fields hostname --keep-filters-in-report --output-dir ./exports

* Export workloads to a CSV file only:

        pylo-cli --pce prod-pce workload-export --csv-output-only --output-dir ./exports

* Export workloads to an Excel file only:

        pylo-cli --pce prod-pce workload-export --excel-output-only --output-dir ./exports

