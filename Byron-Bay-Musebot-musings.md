Here are some thoughts on our latest code-jam in Byron Bay, Australia Dec. 10-16.
## Goals
There are several problems with the existing musebot protocol, several of which stem from the folder structure, and the role of the Conductor. We wanted to fix these, as well as allow for networked musebot interaction.
In order to do this, we needed to establish a replacement for the Conductor's assignment of UDP ports. At first, we tried using a server (written by Matt Horrigan) to assign the ports over the network; unfortunately, that didn't work out for a number of reasons. We also went through a variety of other configurations.
We finally settled on a very stable system:
* create an ad-hoc network on one of the Apple computers which everyone joins;
* use a reserved UDP port (6000) for messages between bots;
* one person sends a downbeat message (/broadcast/downbeat botname tempo bar_number); 
* everyone else is required to generate their own internal timings for that measure;
* if using more than one musebot per computer, you are required to set your own (probably reserved) ports.



