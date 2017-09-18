The editor used to create the source files uses non-standard control codes. The files will have to be converted before use.

[I've written a trivial file re-mapper](https://github.com/charlierobson/zedragon/blob/master/tools/converter/atasciiconvert.cs). It's C# and intended to be compiled using MONO, meaning it's cross-platform. There's really not much to it and the same result could be achieved using your favourite scripting language.

The idea is that I'll supply the original unmodified source in a zip, but check in a converted set of text source files in the original hierarchy.

Prerequisites:
* MONO installed and working

Steps to produce converted source tree:

* Obtain MONO
* Compile the tool
  * MCS .\tools\converter\atasciiconvert.cs
* Unzip the source archive such that a folder exists with the following structure:
  * .\zedragon\source-conversion\original\disk1\*
  * .\zedragon\source-conversion\original\disk2\*
  * .\zedragon\source-conversion\original\disk3\*
  * .\zedragon\source-conversion\original\disk4\*
* Open a command prompt in .\zedragon\source-conversion
* Execute converter.bat
* The output should be the converted source in the 'converted' folder.
  * .\zedragon\source-conversion\converted\disk1\*
  * .\zedragon\source-conversion\converted\disk2\*
  * .\zedragon\source-conversion\converted\disk3\*
  * .\zedragon\source-conversion\converted\disk4\*
