# API for Submod-Submods
## Introduction
MAS-Additions consists of several smaller submods, these include MASM (Monika After Story Module), FDAR (Face Detection and Recognition) and MIDI (MIDI keyboard support). Other than the MIDI submod, the MASM and FDAR submods have API's that can used by other Submods as well.

## MASM
MASM consists of 2 parts, **MAS-side** and **Binary-side**.

**MAS-side** handles starting up external binary, occasionally checking if it is alive and closing it along with Monika After Story.

**Binary-side** runs a Python 3.9 interpreter and allows scripts and modules using dynamic libraries to be used. It is also capable of graphics and audio output, however those are currently disabled as unneeded features but can on request be restored.

**Both sides** communicate with each other using threaded UDP sockets (ports 24488 and 24489) with buffer size of 256, if the buffer is too small for your use-case, you can create an issue for raising it or create a merge request.

### Files:
* [Windows] MASM.exe, python39.dll and zlib.dll - The Windows binary and it's required files
* [Linux] MASM - The Linux binary
* [Folder] python39 - OS specific Python files and external modules for scripts (more below)
* socketer.py - Binary-side script, holds API for Binary-side sending and receiving.
* serverSim.py - MAS-side script simulator, used to test Binary-side without having to start up MAS
* MonikaAfterStoryModule.rpy - MAS-side script, holds API for MAS-side sending and receiving.

### API Reference:
#### Sending data
Sending data to other side is done with `MASM.sendData(str, value = True)` function, where `str` is the packet name and `value` is the data to be sent (defaults to True).

Examples:

```python
MASM.sendData("MyFirstPacket")
MASM.sendData("DataPacket", "Hello!")
MASM.sendData("FancyPacket", ("You can put any type here", True))
MASM.sendData("SplitPacket.42", True)
```

#### Checking for data
Checking for received data is done with either `MASM.hasDataBool(str)`, `MASM.hasDataValue(str)` or `MASM.hasDataWith(str)` function, where `str` is the packet name to look for. The packet is removed if it was succesfully found.

`MASM.hasDataBool(str)` returns `True` if packet was found, `False` otherwise.

`MASM.hasDataValue(str)` returns packet's value if packet was found, `None` otherwise.

`MASM.hasDataWith(str)` returns tuple `(str, value)` of packet if name starting with `str` was found, `(None, None)` otherwise

Examples:

```python
if MASM.hasDataBool("MyFirstPacket"):
	print("I received my first packet!")

if MASM.hasDataBool("DataPacket"):
	print("I received my data packet but I'm not using it's value!")

myValue = MASM.hasDataValue("DataPacket")
if myValue and myValue == "Hello!":
	print("I received my data packet and used it's value!")

myFancyValue = MASM.hasDataValue("FancyPacket")
if myFancyValue:
	(fancyString, fancyBool) = myFancyValue
	print(f"I received my fancy packet and received: {fancyString} and {fancyBool} !")

mySplitName, mySplitValue = MASM.hasDataWith("SplitPacket")
if mySplitName and mySplitValue is not None:
	split = mySplitName.split(".")
	print(f"I received a split packet with name {split[0]} and ID {split[1]} with value of {mySplitValue} !")
```
