LTE GTP Simulator simulates a 3gpp LTE GTPv2-C signalling interface. The idea is to represent a signalling exchange between two LTE core network nodes as a 'scenario' in xml file. The scenario file contains messages exchanged between two LTE core network nodes. Each message and its contents are represented in xml.

### Using LTE GTP Simulator
The simulator is run from a command line terminal with a set of 'option' parameters which controls the behaviour of the simulator. The last argument of command line is the xml scenario file.

gsim [options] scenario_file.xml

### Command Line Options
LTE GTP Simulator uses gnu-style of command line options.

**--node**:          Type of the LTE Core network node to be simulated

**--num-sessions**:  Maximum number of user (IMSI) sessions to be created

**--session-rate**:  Number of UE sessions created per second (rate period)

**--rate-period**:   Default is one second. This options allows user to change the rate period
