## Command Usage

### Usage of mcpw_manager

	usage: mcpw_manager [-h] -p PYTHON_FILE [-d RESULT_DIR] mode ...

	Control command for automatic mcstas usage for the Reseda Instrument

	optional arguments:
	  -h, --help            show this help message and exit
	  -V, --verbose         expanded output, contains stdout and stderr of all executed programs.
	  -R, --recompile       will force a recopile of the instrument regardless if changes were made.
	  -p PYTHON_FILE, --python_file PYTHON_FILE
	                        path (absolute or not) to the python file containing mcvariables and analyse functions
	  -d RESULT_DIR, --result-dir RESULT_DIR
	                        directory name for the simulationresults. If none is given or foulder name exists allrady, a increment Folder Name is generated
      -l LIST, --list LIST  a file containing variables in csv format. first row has to match with variable names occuring in the instrument. variables that are not in here take the value from the py file. each row is a single simmulation.
                            list will be saved together with the result for later use

	modes:
	  Use 'manager mode --help' to view the help for any command.

	  mode
	    server              mcstas will be executed localy and the processed simulation results packed in a tarball
	    remote              mcstas will be executed on a remote machine
	    local               mcstas will be executed on localy
	    full                mcstas will be executed on localy and the analyze function will be called after
	    analyse             analyse function will be called
		custom              runs the mcstas compiler, c compiler and a everyting that is in the function called custom in your python file. analyse function will be called !!!EXTREMLY EXPERIMENTAL!!!

### Usage of mcpw_setup

	usage: mcpw_setup [-h] -I INSTRUMENT [-d WORKING_DIR] [-m MCSTAS] [-o OUTPUT_DIR] [-c COMPONENT_DIR] mode ...

	Script to create a python file to control a McStas Instrument with MPW

	optional arguments:
	  -h, --help            show this help message and exit
	  -I INSTRUMENT, --instrument INSTRUMENT
	                        mcstas instrument you want to control with mpw
	  -d WORKING_DIR, --working_dir WORKING_DIR
	                        path to working directory (optional)
	  -m MCSTAS, --mcstas MCSTAS
	                        path to mcstas executable; default=mcstas
	  -o OUTPUT_DIR, --output_dir OUTPUT_DIR
	                        name in the simulation results directory; default=simulation_results
	  -c COMPONENT_DIR, --component_dir COMPONENT_DIR
	                        additional directory where mcstas will search for components; default=""

