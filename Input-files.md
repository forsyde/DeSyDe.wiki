The path to the input files has to be provide in the [configuration](https://github.com/forsyde/DeSyDe/wiki/) file.
The following input files need to be provide. 

1. An XML file which stores the platform model in a file named "platform.xml".

2. The specifications of a set of periodic tasks in an XML file named "taskset.xml".

3. One or multiple SDF applications as SDF3 XML files in a folder named "sdfs".

4. The Worst-Case Execution Times (WCET) for all periodic tasks and SDF actors provide in 3 and 4 in an XML file named "WCETs.xml".

5. A number of design constraints such as throughput constraint for the SDF application in an XML file named "desConst.xml".