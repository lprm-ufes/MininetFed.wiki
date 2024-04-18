# Analysis Script Configuration

## Prerequisites

### Creating and Activating the Environment

Run the script to create the Python environment with the correct dependencies.

```bash
./scripts/analysis_env.sh
```

Activate the environment with the following command.

```bash
. analysis_env/bin/activate
``` 

## Execution

Default Example

```bash
python3 analysis.py analysis.yaml
```

General Example

```bash
python3 analysis.py (analysis_configuration.yaml)
```

## Analysis Configuration File

### Example File

```yaml
experiments_folder: experiments

experiments_analysis:
  save_csv: true
  save_graphics: true # not implemented

  from:
    - experiment: 04_02_2024fed_sec_per_har
      alias: experimento fed per sec
      files:
        - 20h29m32sfed_sec_per_har.log

    - experiment: 05_02_2024fed_sec_per_har #implicitly get all .log files from the folder
    - experiment: 06_02_2024fed_sec_per_har
    - experiment: 06_02_2024fed_sec_per_mnist

  graphics:
    - type:
		- type: (...)

datasets_analysis:
  id: 0
  mode: client
  graphics:
    - type: class_distribution
    - type: histogram
    - type: boxplot
    - type: correlation_matrix
```

### Main Structure

The analysis script configuration file is divided into the following sections:

```yaml
experiments_folder: (folder containing subfolders for each experiment)
experiments_analysis:
datasets_analysis:
```

## experiments_analysis

This part of the analysis is dedicated to analyzing the results of an experiment. It is divided into the following:

```yaml
  save_csv: (true or false)
  save_graphics: (true or false)
  from:
    - experiment: (experiment_name)
      alias: (alias for the experiment) (optional)
      files: (optional)
        - (file.log)
				- (...)
		- experiment: (other_experiment_name)
		- (...)

  graphics:
	 - type: (graphic_type)
	 - type: (other_graphic_type_with_params)
		 (param1): (value)
		 (param2): (value)
		 (...)
	 - type: (...)
```

### save_csv

If true, saves the .csv files with the experiment information obtained from the log. This can be useful if you want to use this data in other data analysis tools.

### save_graphics (incomplete)

### from

A list of data sources. Indicates which experiments and files to extract information from for analysis.

Each **experiment** subitem indicates the name of an experiment. Just putting the name imports all .log files for analysis, but you can still add the **files** key and provide a list of .log files to consider.

### graphics

Receives a list of types, where each item represents a plot of a graph.

Some graph types require additional parameters. These can be included as keys along with the graph type as shown in the previous example.

## datasets_analysis

This subsection is dedicated to the configurations of the exploratory analysis of the dataset received by a specific client.

### Pre-configuration

The analysis script imports the same trainer that MiniNetFED uses, so it is important to pre-configure which Trainer will be analyzed. To do this, see how to select a trainer on the client.

### Structure

```yaml
datasets_analysis:
  id: (int 0 - N)
  mode: (client_mode (string))
  graphics:
	 - type: (graphic_type)
	 - type: (other_graphic_type_with_params)
		 (param1): (value)
		 (param2): (value)
		 (...)
	 - type: (...)
```

### id

The id is the integer value received by the MiniNetFED Client. This value is used as a basis for dividing the dataset when it is performed by each client. Therefore, it is possible to select from which client you want to analyze the data.

### mode

It is the same mode as in the config.yaml of MiniNetFED. It is used to select the mode of operation and data division of the client.

### graphics

Receives a list of types, where each item represents a plot of a graph.

Some graph types require additional parameters. These can be included as keys along with the graph type as shown in the previous example.

# Available Graphs by Default

## Delta T per round

## Average accuracy

## Absolute number of clients

## Relative number of clients

## Network consumption