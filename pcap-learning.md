For learning pcap library

- Install libpcap on Ubuntu

	`sudo apt-get install libpcap-dev`

- Programming with pcap: [here](http://www.tcpdump.org/pcap.html)

- pcap hello:



	`#include <stdio.h>
	 #include <pcap.h>
	int main(int argc, char *argv[])
	{

		char *dev, errbuf[PCAP_ERRBUF_SIZE];
		dev = pcap_lookupdev(errbuf);
		if (dev == NULL) {

			fprintf(stderr, "Couldn't find default device: %s\n", errbuf);
			return(2);
		}
		printf("Device: %s\n", dev);
		return(0);
	}`

Then Compile: 
`gcc hellopcap.c -o hellopcap -lpcap`

And run with admin:
`sudo ./hellocap`


