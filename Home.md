LTE GTP Simulator simulates a 3gpp LTE GTPv2-C signalling interface. The idea is to represent a signalling exchange between two LTE core network nodes as a 'scenario' in xml file. The scenario file contains messages exchanged between two LTE core network nodes. Each message and its contents are represented in xml.

### Using LTE GTP Simulator
The simulator is run from a command line terminal with a set of 'option' parameters which controls the behaviour of the simulator. The last argument of command line is the xml scenario file.

gsim [options] scenario_file.xml

### Sample Screen Shots
#### MME
![MME S11 Interface Simulator](https://github.com/nithinn/LTE-GTP-Simulator/blob/master/images/scr.png)

#### SGW
![SGW S11 Interface Simulator](https://github.com/nithinn/LTE-GTP-Simulator/blob/master/images/sgw.png)

### Command Line Options
LTE GTP Simulator uses gnu-style of command line options.

***

**--node**: Type of the LTE Core network node to be simulated

**--num-sessions**:  Maximum number of user (IMSI) sessions to be created

**--session-rate**:  Number of UE sessions created per second (rate period)

**--rate-period**:   Default is one second. This options allows user to change the rate period

**--local-ip**:      Local IP Address at which the GTP simulator will listen for GTPv2-C messages from peer entity

**--remote-ip**:     Remote peer IP Address, GTP simulator sends all initiating messages to this IP address

**--local-port**:    Local GTPv2-C listening port. Default value is 2123.

**--remote-port**:   Remote peer UDP port number

**--t3-timer**: GTP retransmission timer (T3 Timer)

**--n3-requests**: GTP retransmission counter, number of times a GTP message be retransmitted

**--disp-timer**: Interval in seconds the session statistics display screen be refreshed

**--disp-target**: Scenario statistics display to be directed to a file or screen, default value is screen

**--error-file**: File name where the error logs has to be written

**--log-file**: File name where the debug logs has to be written

**--log-level**: Logging level for debugging purposes, default value = 1

**--trace-msg**: Log the hex dump of GTPv2-C messages

**-trace-msg-file**: Change the file where the hex dump of GTPv2-C messages has to be written to. By default
the file name is gsim<pid>.log, where pid is process-id of gsim process.

### Developing LTE GTP Simulator
* [Compiling GTP Simulator](https://github.com/nithinn/LTE-GTP-Simulator/wiki/Developing-GTP-Simulator)
* [Coding Standards](https://github.com/nithinn/LTE-GTP-Simulator/wiki/Developing-GTP-Simulator)

### Running GTP Simulator

### Xml Scenario
* [Scenario](https://github.com/nithinn/LTE-GTP-Simulator/wiki/Scenario)
* [Messages](https://github.com/nithinn/LTE-GTP-Simulator/wiki/Messages)