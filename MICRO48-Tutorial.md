### Welcome to the MICRO48 tutorial page.  

The slides we will cover at the tutorial are [here](https://github.com/NVlabs/SASSI/blob/master/doc/SASSI-Tutorial-Micro2015.pptx).  If you wish to work on the interactive examples, please bring a laptop with an `ssh` client installed.

Register for the tutorial [here](http://www.microarch.org/micro48/).

CPU instrumentation frameworks such as Pin and DynamoRio have allowed researchers to study a variety of architecture issues on real-world workloads.  This tutorial introduces SASSI, a selective instrumentation framework for NVIDIA GPUs. SASSI enables users to collect user-directed, fine-grained statistics of GPU kernels at hardware speeds. In addition to explaining the technology behind SASSI, this hands-on tutorial will walk users through its usage by designing several targeted “instrumentation libraries” from scratch.  We will then demonstrate the behavior of the instrumentation libraries on real-world workloads and GPUs. This tutorial will be of interest to the growing fraction of computer architects exploring GPGPU architectures and applications.  SASSI is portable across NVIDIA’s main architectures (Fermi, Kepler, and Maxwell) and works on both Windows and Linux.

We will continue to add tutorial material to this page before the tutorial in December.

**Prerequisites**: There are no prerequisites for this tutorial.  That said, basic prior knowledge of CUDA and GPU architectures will be helpful.  Please bring a laptop if you want to participate in the interactive sessions.  Your laptop need not have a GPU. 

**Tentative Tutorial Outline**:

1.	Introduction (1 hour)
   *  	Introduction to SASSI instrumentation tool
   *	Interactive session: 
        * Setting up our environment
        * Basic SASSI use
   *	break
2.	SASSI analysis I (1 hour)
   *	Control Flow analysis
   *	Memory analysis 
   *	Interactive session
   *	break
3.	SASSI analysis II (1 hour)
   *	Basic Block
   *	Data Analysis
   *	Interactive
   *	break
4.	Advanced Topics (1/2 hour)
   *	Pitfalls 
   *	Advanced Examples
   *	Future Work
5.	Q/A (1/2 hour)

**Instructors**:
* Mark Stephenson (NVIDIA Research).  Mark Stephenson joined NVIDIA in February 2014.  He is primarily interested in program analysis and code generation.  Before joining NVIDIA, Mark spent time at IBM Research, and the Massachusetts Institute of Technology, where he earned his PhD in 2006.
* Daniel R. Johnson (NVIDIA Research). Danny joined NVIDIA Research in 2012. He earned his PhD at the University of Illinois in 2012.

You can register for the tutorial [here](http://www.microarch.org/micro48/).
