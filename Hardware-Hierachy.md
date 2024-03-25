The architecture of HiAER-Spike utilizes a rack of 6 servers. Five of these servers are equipped with 8 high-end FPGA boards each featuring a Xilinx XCVU37P FPGA that includes 8 Gigabytes of high bandwidth memory (HBM), and the sixth server is used as the control node to orchestrate the cluster and provide an interface to end users via the [[NSG Portal|The Neuroscience Gateway]]. Server CPUs coordinate with the FPGA processing cores via PCIe~3.0 to program network definitions and execute synaptic weight updates for various learning algorithms. 

Each FPGA, in turn, contains multiple SNN cores that run fully parallel with dedicated interfaces to the on-module SDRAM. Multiple layers of multicast address-event routing schemes (Network on Chip, Firefly, and Ethernet) allow spikes to travel efficiently between servers, FPGAs, and cores.


<img width="784" alt="Screenshot 2024-03-24 at 4 55 50 PM" src="https://github.com/Integrated-Systems-Neuroengineering/hs_api/assets/87155106/80bfe9a0-9ccf-4e59-b4a6-5314c5aff0db">

