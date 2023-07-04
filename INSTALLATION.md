For installation, you will want to start off by cloning this repository.

#### 1. Clone the Repository
You can do this from `https://github.com/DawsonXBancroft/Raw-SD-Card-to-Spreadsheet` and clicking "Code" then download the zip file. Or if you are familiar/comfortable with CLI (which is all this project is at the moment), use `git clone git@github.com:DawsonXBancroft/Raw-SD-Card-to-Spreadsheet.git`.

#### 2. Install Python
If not already done install Python (version 3 or higher is required). Python can be downloaded for any machine from `https://www.python.org/downloads/`.

#### 3. Install Python Dependencies
Python packages are installed by using `pip install [package-name]`. So do this for the following packages:
###### &nbsp;&nbsp;&nbsp;&nbsp; 1. `pyyaml`

#### 4. Run the Program
`python decodeSDData.py -inputfile <PATH> -type <{DEBUG, NO_ATTACH, NEMO, [PATH]}> [-outputfile <PATH>] [-verbosity [<LOW, MEDIUM, HIGH, DEBUG}>] [-gui] [-help]]` is the current usage. I recommend running a few examples via 'make simple' and 'make debug' to see some examples of it running. Carefully review the `Makefile` and the YAML configuration files under the `config` directory. `simple.yaml` can be used for most projects of 1 block but then requires more manual editing of the spreadsheet. 