# Get Started

Once the library has been properly installed, move to the `build/srslte/examples/` folder to run the corresponding commands from this section.

## Simulated channel
Both transmission and reception can be done on a single computer acting as both the UE and the eNodeB. A random sequence of bits is sent and the symbols are saved on an intermediate text file. First, start the eNodeB transmission with:

~~~
./pdsch_enodeb -o [filename]
~~~

Refer to command help to list the extra control parameters that can be specified (i.e. available physical resource blocks). To initiate the receiver use:

~~~
./pdsch_ue -r 1234 -i [filename]
~~~

It is important that the same filename is specified for both Tx and Rx. The UE RNTI needs to be set to `0x1234` for this example to work. The MCS can be adjusted on real-time and, if srsGUI is installed, the constellations and spectrum can be visualized.

## RF channel
It is also possible to test the VBBU with an actual radio link. Two terminals, each one equipped with a USRP, are required. The one acting as the eNB will run the following command:

~~~
./pdsch_enodeb -a addr=[IP] -l [amplitude] -g [gain (in dB)] -f [frequency (in Hz)] -p [PRBs] -m [MCS]
~~~

where -a specifies the address of the selected USRP, -l and -g the signal amplitude and gain, -f the Tx frequency, -p the number of PRBs available (and, therefore, the Bw) and -m indicates the MCS index.

At the UE side run:

~~~
./pdsch_ue -a addr=[IP] -f [frequency (in Hz)] -r 1234
~~~

It is important that the same frequency is specified for both Tx and Rx. The UE RNTI needs to be set to `0x1234` for this example to work. The MCS can be adjusted on real-time and, if srsGUI is installed, the constellations and spectrum can be visualized. Use -a to target different USRPs for Tx and Rx.