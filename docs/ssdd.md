# ReferenceDeployment — System Software Design Document

This document describes the system design of `ReferenceDeployment`, the deployment of the
`fprime-python-reference` project, as modelled at project revision `e7db63d` (F Prime `v4.3.0`,
`fprime-python` `d973ba33cd34`). The blocks between `ssdd-template` markers are generated from the
FPP model: do not edit them, run `ssdd-template --update`.

The project states no system requirements of its own. The requirements below are derived from what
the project's `README.md` says the reference demonstrates and from its integration tests; they
describe the reference as built and are to be confirmed by the project.

## Introduction

`ReferenceDeployment` is a reference F Prime deployment whose flight software runs inside a Python
interpreter. It shows components implemented in Python (through the `fprime-python` bindings)
working beside the standard C++ F Prime components: one active, one queued and one passive Python
component, driven by the `fprime-python` rate-group driver.

It runs as a process of a POSIX operating system (Linux or macOS) with CPython and the Python
packages of `requirements.txt`, including OpenCV for the camera. It talks to its ground system over
one TCP connection, on which it listens. It reuses the F Prime `CdhCore`, `ComCcsds`, `DataProducts`
and `FileHandling` subtopologies and further framework components unchanged, and adds three
components of its own.

### Terms



| Term | Meaning |
| --- | --- |
| Python component | A component whose handlers are written in Python on a base class autocoded by `fprime-python`. |
| Binding | The autocoded C++/Python layer (`fprime_py` extension module) through which Python and C++ components call each other's ports. |
| Rate group | A set of components called at a fixed rate from one cycle source. |
| GC | The Python garbage collector. |
| Held reference | A Python object kept alive because F Prime C++ code holds it (here: a buffer in flight through the communication stack). |
| Ground system | The program at the other end of the TCP connection that sends commands and receives telemetry, events and files. |

## Requirements



| ID | Requirement | Allocated to | Observable | Verification |
| --- | --- | --- | --- | --- |
| PYREF-001 | The system shall downlink telemetry to the ground system through a communication component implemented in Python. | `FprimePythonReference.PythonTcpCom`, `ComCcsds.FramingSubtopology`, `CdhCore.Subtopology` | Telemetry channel updates received by the ground system | System test |
| PYREF-002 | The system shall execute a command uplinked by the ground system through a communication component implemented in Python. | `FprimePythonReference.PythonTcpCom`, `ComCcsds.FramingSubtopology`, `CdhCore.Subtopology` | Command response and event `CdhCore.cmdDisp.NoOpReceived` after `CMD_NO_OP` | System test |
| PYREF-003 | The system shall telemeter the number of objects tracked by the Python garbage collector and the number of Python references held by F Prime. | `FprimePythonReference.PythonGc` | Channels `pythonGc.TrackedObjects` and `pythonGc.HeldReferences` | System test |
| PYREF-004 | The system shall, on command, take an image with the default camera, write it to the commanded file and send that file for downlink. | `FprimePythonReference.ActiveImager` | Events `ImagingStart`, `ImagingEnd`; file request on `downlinkImage` | System test |
| PYREF-005 | The system shall report a warning event and complete the command when no camera is available. | `FprimePythonReference.ActiveImager` | Event `activeImager.CameraUnavailable` after `TAKE_IMAGE` | System test |
| PYREF-006 | The system shall drive its rate groups at 1 Hz, 0.5 Hz and 0.25 Hz from a cycle source implemented in Python. | `FprimePython.PythonRateGroupDriver`, `Svc.RateGroupDriver`, `Svc.ActiveRateGroup` | Cycle count of `rateGroup1`, `rateGroup2`, `rateGroup3` over a fixed interval | System test |
| PYREF-007 | The system shall listen for the ground system's TCP connection on a host and port given at start (default `127.0.0.1:50000`). | `FprimePythonReference.PythonTcpCom` | A TCP client connects to the given address | System test |

## Idiosyncrasies



| Topic | Behaviour | Why it matters |
| --- | --- | --- |
| Process start | The flight software is a Python program (`fsw_main.py`), not an executable the ground system starts. | It is started separately, with the same Python that built it. |
| Connection direction | The flight software listens; the ground system connects as a TCP client. | The usual F Prime direction is reversed: the ground system must be started in client mode. |
| Single connection | `PythonTcpCom` accepts one connection, once. | After the ground system disconnects, the flight software must be restarted to reconnect. |
| Downlink before connection | Frames sent before a client connects fail and report `FAILURE` on `comStatusOut`. | Telemetry and events raised before the connection are not delivered. |
| Timing | The 1 Hz cycle comes from a Python loop in the main thread. | Cycle period depends on the interpreter; it is not a hardware timer. |
| Camera | `ActiveImager` uses the machine's default camera. | On a machine without one, `TAKE_IMAGE` raises `CameraUnavailable` and takes no image. |
| Build | Python files are installed to `build-artifacts/python` by every build. | An edited Python component takes effect only after a build. |

## Architecture

### Elements

The classes are as proposed from where each element is defined: the three components of this project
are `NEW`, everything from F Prime and `fprime-python` is `INHERITED` unchanged. `ssdd-template --update`
keeps the Class, Function and SDD cells stated here, reports where the model now says otherwise, and
regenerates the others.

<!-- ssdd-template:elements:begin (generated by ssdd-template; edit the model, then run ssdd-template --update) -->

| Element | Kind | Class | Function | Instances | Origin | SDD | Grade | Upstream checklist and tests |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CdhCore.Subtopology` | subtopology | INHERITED | Dispatches commands, logs events, sends telemetry, checks health, handles fatal events | — | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Subtopologies/CdhCore/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/CdhCore/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/CdhCore/checks/index.html) |
| `ComCcsds.FramingSubtopology` | subtopology | INHERITED | Queues, frames and deframes CCSDS traffic between the system and its communication component | — | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Subtopologies/ComCcsds/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/ComCcsds/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/ComCcsds/checks/index.html) |
| `ComCcsds.SpacePacketFraming` | subtopology | INHERITED | Queues and aggregates packets and frames them as CCSDS space packets | — | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Subtopologies/ComCcsds/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/ComCcsds/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/ComCcsds/checks/index.html) |
| `ComCcsds.TmTcFraming` | subtopology | INHERITED | Frames TM and deframes TC transfer frames and routes uplinked packets | — | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Subtopologies/ComCcsds/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/ComCcsds/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/ComCcsds/checks/index.html) |
| `DataProducts.Subtopology` | subtopology | INHERITED | Manages, writes and catalogs data products | — | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Subtopologies/DataProducts/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/DataProducts/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/DataProducts/checks/index.html) |
| `FileHandling.Subtopology` | subtopology | INHERITED | Uplinks, downlinks and manages files and stores parameters | — | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Subtopologies/FileHandling/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/FileHandling/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Subtopologies/FileHandling/checks/index.html) |
| `FprimePython.PythonRateGroupDriver` | component | INHERITED | A rate-group driver for python applications fprime-python | `ReferenceDeployment.timer` | `fprime-community/fprime-python@d973ba33cd34` | [SDD](../lib/fprime-python/FprimePython/PythonRateGroupDriver/docs/sdd.md) | unavailable | unavailable |
| `FprimePythonReference.ActiveImager` | component | NEW | Takes a camera image on command and sends the file for downlink | `ReferenceDeployment.activeImager` | this project | [SDD](../FprimePythonReference/Components/ActiveImager/docs/sdd.md) | — | — |
| `FprimePythonReference.PythonGc` | component | NEW | Telemeters garbage collector statistics fprime-python | `ReferenceDeployment.pythonGc` | this project | [SDD](../FprimePythonReference/Components/PythonGc/docs/sdd.md) | — | — |
| `FprimePythonReference.PythonTcpCom` | component | NEW | Carries framed uplink and downlink over one TCP connection | `ReferenceDeployment.pythonCom` | this project | none (see Red flags) | — | — |
| `Svc.ActiveRateGroup` | component | INHERITED | A rate group active component with input and output scheduler ports | `ReferenceDeployment.rateGroup1`, `ReferenceDeployment.rateGroup2`, `ReferenceDeployment.rateGroup3` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/ActiveRateGroup/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ActiveRateGroup/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ActiveRateGroup/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ActiveRateGroup/coverage/index.html) |
| `Svc.AssertFatalAdapter` | component | INHERITED | A component for turning FW\_ASSERTs into FATALs | `CdhCore.fatalAdapter` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/AssertFatalAdapter/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/AssertFatalAdapter/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/AssertFatalAdapter/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/AssertFatalAdapter/coverage/index.html) |
| `Svc.BufferAccumulator` | component | INHERITED | Accumulates buffers and releases them in order on command | `DataProducts.dpBufferAccumulator` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/BufferAccumulator/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/BufferAccumulator/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/BufferAccumulator/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/BufferAccumulator/coverage/index.html) |
| `Svc.BufferManager` | component | INHERITED | A component for managing memory buffers | `ComCcsds.commsBufferManager`, `DataProducts.dpBufferManager` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/BufferManager/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/BufferManager/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/BufferManager/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/BufferManager/coverage/index.html) |
| `Svc.Ccsds.ApidManager` | component | INHERITED | Maps output of ComQueue to CCSDS APIDs | `ComCcsds.apidManager` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Ccsds/ApidManager/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/ApidManager/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/ApidManager/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/ApidManager/coverage/index.html) |
| `Svc.Ccsds.SpacePacketDeframer` | component | INHERITED | Deframer for the CCSDS Space Packet protocol | `ComCcsds.spacePacketDeframer` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Ccsds/SpacePacketDeframer/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/SpacePacketDeframer/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/SpacePacketDeframer/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/SpacePacketDeframer/coverage/index.html) |
| `Svc.Ccsds.SpacePacketFramer` | component | INHERITED | Deframer for the CCSDS Space Packet protocol | `ComCcsds.spacePacketFramer` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Ccsds/SpacePacketFramer/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/SpacePacketFramer/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/SpacePacketFramer/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/SpacePacketFramer/coverage/index.html) |
| `Svc.Ccsds.TcDeframer` | component | INHERITED | Deframer for the TC Space Data Link Protocol \(CCSDS Standard\) | `ComCcsds.tcDeframer` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Ccsds/TcDeframer/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/TcDeframer/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/TcDeframer/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/TcDeframer/coverage/index.html) |
| `Svc.Ccsds.TmFramer` | component | INHERITED | Deframer for the TM Space Data Link Protocol \(CCSDS Standard\) | `ComCcsds.framer` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Ccsds/TmFramer/docs/sdd.md) | [Silver](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/TmFramer/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/TmFramer/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Ccsds/TmFramer/coverage/index.html) |
| `Svc.ChronoTime` | component | INHERITED | A time component using C++11 chrono library | `ReferenceDeployment.chronoTime` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/ChronoTime/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ChronoTime/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ChronoTime/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ChronoTime/coverage/index.html) |
| `Svc.CmdSequencer` | component | INHERITED | A component for running command sequences | `ReferenceDeployment.cmdSeq` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/CmdSequencer/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/CmdSequencer/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/CmdSequencer/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/CmdSequencer/coverage/index.html) |
| `Svc.ComAggregator` | component | INHERITED | Aggregates com buffers | `ComCcsds.aggregator` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/ComAggregator/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ComAggregator/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ComAggregator/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ComAggregator/coverage/index.html) |
| `Svc.ComQueue` | component | INHERITED | Component used to queue buffer types | `ComCcsds.comQueue` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/ComQueue/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ComQueue/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ComQueue/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/ComQueue/coverage/index.html) |
| `Svc.CommandDispatcher` | component | INHERITED | A component for dispatching commands | `CdhCore.cmdDisp` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/CmdDispatcher/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/CmdDispatcher/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/CmdDispatcher/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/CmdDispatcher/coverage/index.html) |
| `Svc.DpCatalog` | component | INHERITED | A component for managing downlink of data products | `DataProducts.dpCat` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/DpCatalog/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpCatalog/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpCatalog/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpCatalog/coverage/index.html) |
| `Svc.DpManager` | component | INHERITED | A component for managing data products | `DataProducts.dpMgr` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/DpManager/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpManager/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpManager/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpManager/coverage/index.html) |
| `Svc.DpWriter` | component | INHERITED | A component for writing data products to disk | `DataProducts.dpWriter` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/DpWriter/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpWriter/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpWriter/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/DpWriter/coverage/index.html) |
| `Svc.EventManager` | component | INHERITED | A component for logging events | `CdhCore.events` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/EventManager/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/EventManager/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/EventManager/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/EventManager/coverage/index.html) |
| `Svc.FatalHandler` | component | INHERITED | Handles FATAL calls | `CdhCore.fatalHandler` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/FatalHandler/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FatalHandler/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FatalHandler/checks/index.html) |
| `Svc.FileDownlink` | component | INHERITED | A component for downlinking files | `FileHandling.fileDownlink` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/FileDownlink/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileDownlink/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileDownlink/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileDownlink/coverage/index.html) |
| `Svc.FileManager` | component | INHERITED | A component for managing files | `FileHandling.fileManager` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/FileManager/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileManager/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileManager/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileManager/coverage/index.html) |
| `Svc.FileUplink` | component | INHERITED | A component for uplinking files | `FileHandling.fileUplink` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/FileUplink/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileUplink/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileUplink/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FileUplink/coverage/index.html) |
| `Svc.FprimeRouter` | component | INHERITED | Routes packets deframed by the Deframer to the rest of the system | `ComCcsds.fprimeRouter` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/FprimeRouter/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FprimeRouter/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FprimeRouter/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FprimeRouter/coverage/index.html) |
| `Svc.FrameAccumulator` | component | INHERITED | Accumulates data into frames | `ComCcsds.frameAccumulator` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/FrameAccumulator/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FrameAccumulator/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FrameAccumulator/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/FrameAccumulator/coverage/index.html) |
| `Svc.Health` | component | INHERITED | A component for checking the health of active components | `CdhCore.health` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Health/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Health/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Health/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Health/coverage/index.html) |
| `Svc.PassiveTextLogger` | component | INHERITED | A component to implement log messages with a print to the console | `CdhCore.textLogger` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/PassiveConsoleTextLogger/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/PassiveConsoleTextLogger/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/PassiveConsoleTextLogger/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/PassiveConsoleTextLogger/coverage/index.html) |
| `Svc.PrmDb` | component | INHERITED | A component for storing parameters | `FileHandling.prmDb` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/PrmDb/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/PrmDb/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/PrmDb/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/PrmDb/coverage/index.html) |
| `Svc.RateGroupDriver` | component | INHERITED | A rate group driver component with input and output cycle ports | `ReferenceDeployment.rateGroupDriver` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/RateGroupDriver/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/RateGroupDriver/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/RateGroupDriver/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/RateGroupDriver/coverage/index.html) |
| `Svc.SystemResources` | component | INHERITED | Telemeters processor, memory and disk use of the host | `ReferenceDeployment.systemResources` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/SystemResources/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/SystemResources/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/SystemResources/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/SystemResources/coverage/index.html) |
| `Svc.TlmChan` | component | INHERITED | A component for storing telemetry | `CdhCore.tlmSend` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/TlmChan/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/TlmChan/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/TlmChan/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/TlmChan/coverage/index.html) |
| `Svc.Version` | component | INHERITED | Reports framework, project and library versions | `CdhCore.version` | `nasa/fprime@v4.3.0` | [SDD](../lib/fprime/Svc/Version/docs/sdd.md) | [Bronze](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Version/index.html) | [checklist](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Version/checks/index.html), [unit tests](https://github.com/nasa/fprime/blob/coverage/v4.3.0/Svc/Version/coverage/index.html) |

Grades and upstream records: published F Prime quality index of v4.3.0 @ 7d8f579f159d.

<!-- ssdd-template:elements:end -->

### System modes

The system has one mode.

| Mode | Entered by | Behaviour |
| --- | --- | --- |
| Operating | Start of `fsw_main.py` | All components run; rate groups are driven until the process is stopped. |

### Topology

<!-- ssdd-template:topology:begin (generated by ssdd-template; edit the model, then run ssdd-template --update) -->

![Topology ReferenceDeployment.ReferenceDeployment](img/ReferenceDeployment.ReferenceDeployment.svg)

| Bus | Wires | Connections |
| --- | --- | --- |
| `ComCcsds.FramingSubtopology` to `ReferenceDeployment.pythonCom` | 2 | `ComCcsds.framer.dataOut -> ReferenceDeployment.pythonCom.dataIn`<br>`ComCcsds.frameAccumulator.dataReturnOut -> ReferenceDeployment.pythonCom.dataReturnIn` |
| `ReferenceDeployment.pythonCom` to `ComCcsds.FramingSubtopology` | 3 | `ReferenceDeployment.pythonCom.dataReturnOut -> ComCcsds.framer.dataReturnIn`<br>`ReferenceDeployment.pythonCom.comStatusOut -> ComCcsds.framer.comStatusIn`<br>`ReferenceDeployment.pythonCom.dataOut -> ComCcsds.frameAccumulator.dataIn` |
| `CdhCore.Subtopology` to `ComCcsds.FramingSubtopology` | 4 | `CdhCore.events.PktSend -> ComCcsds.comQueue.comPacketQueueIn[0]`<br>`CdhCore.tlmSend.PktSend -> ComCcsds.comQueue.comPacketQueueIn[1]`<br>`CdhCore.cmdDisp.seqCmdStatus[0] -> ComCcsds.fprimeRouter.cmdResponseIn`<br>`CdhCore.cmdDisp.compCmdSend[4] -> ComCcsds.comQueue.CmdDisp` |
| `ComCcsds.FramingSubtopology` to `CdhCore.Subtopology` | 27 | `ComCcsds.fprimeRouter.commandOut -> CdhCore.cmdDisp.seqCmdBuff[0]`<br>`ComCcsds.comQueue.CmdReg -> CdhCore.cmdDisp.compCmdReg[4]`<br>`ComCcsds.comQueue.CmdStatus -> CdhCore.cmdDisp.compCmdStat`<br>`ComCcsds.tcDeframer.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.spacePacketFramer.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.spacePacketDeframer.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.framer.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.frameAccumulator.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.fprimeRouter.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.commsBufferManager.eventOut -> CdhCore.events.LogRecv`<br>`ComCcsds.comQueue.Log -> CdhCore.events.LogRecv`<br>`ComCcsds.apidManager.logOut -> CdhCore.events.LogRecv`<br>`ComCcsds.tcDeframer.tlmOut -> CdhCore.tlmSend.TlmRecv`<br>`ComCcsds.spacePacketFramer.tlmOut -> CdhCore.tlmSend.TlmRecv`<br>`ComCcsds.spacePacketDeframer.tlmOut -> CdhCore.tlmSend.TlmRecv`<br>`ComCcsds.framer.tlmOut -> CdhCore.tlmSend.TlmRecv`<br>`ComCcsds.commsBufferManager.tlmOut -> CdhCore.tlmSend.TlmRecv`<br>`ComCcsds.comQueue.Tlm -> CdhCore.tlmSend.TlmRecv`<br>`ComCcsds.tcDeframer.logTextOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.spacePacketFramer.logTextOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.spacePacketDeframer.logTextOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.framer.logTextOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.frameAccumulator.logTextOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.fprimeRouter.logTextOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.commsBufferManager.textEventOut -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.comQueue.LogText -> CdhCore.textLogger.TextLogger`<br>`ComCcsds.apidManager.logTextOut -> CdhCore.textLogger.TextLogger` |
| `FileHandling.Subtopology` to `ComCcsds.FramingSubtopology` | 2 | `FileHandling.fileDownlink.bufferSendOut -> ComCcsds.comQueue.bufferQueueIn`<br>`FileHandling.fileUplink.bufferSendOut -> ComCcsds.fprimeRouter.fileBufferReturnIn` |
| `ComCcsds.FramingSubtopology` to `FileHandling.Subtopology` | 10 | `ComCcsds.comQueue.bufferReturnOut -> FileHandling.fileDownlink.bufferReturn`<br>`ComCcsds.fprimeRouter.fileOut -> FileHandling.fileUplink.bufferSendIn`<br>`ComCcsds.tcDeframer.prmSetOut -> FileHandling.prmDb.setPrm`<br>`ComCcsds.tcDeframer.prmGetOut -> FileHandling.prmDb.getPrm`<br>`ComCcsds.spacePacketFramer.prmSetOut -> FileHandling.prmDb.setPrm`<br>`ComCcsds.spacePacketFramer.prmGetOut -> FileHandling.prmDb.getPrm`<br>`ComCcsds.spacePacketDeframer.prmSetOut -> FileHandling.prmDb.setPrm`<br>`ComCcsds.spacePacketDeframer.prmGetOut -> FileHandling.prmDb.getPrm`<br>`ComCcsds.framer.prmSetOut -> FileHandling.prmDb.setPrm`<br>`ComCcsds.framer.prmGetOut -> FileHandling.prmDb.getPrm` |
| `ReferenceDeployment.rateGroup1` to `CdhCore.Subtopology` | 2 | `ReferenceDeployment.rateGroup1.RateGroupMemberOut[0] -> CdhCore.tlmSend.Run`<br>`ReferenceDeployment.rateGroup1.RateGroupMemberOut[6] -> CdhCore.cmdDisp.run` |
| `ReferenceDeployment.rateGroup1` to `ComCcsds.FramingSubtopology` | 2 | `ReferenceDeployment.rateGroup1.RateGroupMemberOut[3] -> ComCcsds.comQueue.run`<br>`ReferenceDeployment.rateGroup1.RateGroupMemberOut[5] -> ComCcsds.aggregator.timeout` |
| `ReferenceDeployment.rateGroup3` to `CdhCore.Subtopology` | 2 | `ReferenceDeployment.rateGroup3.RateGroupMemberOut[0] -> CdhCore.health.Run`<br>`ReferenceDeployment.rateGroup3.RateGroupMemberOut[5] -> CdhCore.events.run` |
| `ReferenceDeployment.rateGroup3` to `DataProducts.Subtopology` | 3 | `ReferenceDeployment.rateGroup3.RateGroupMemberOut[2] -> DataProducts.dpBufferManager.schedIn`<br>`ReferenceDeployment.rateGroup3.RateGroupMemberOut[3] -> DataProducts.dpWriter.schedIn`<br>`ReferenceDeployment.rateGroup3.RateGroupMemberOut[4] -> DataProducts.dpMgr.schedIn` |
| `ReferenceDeployment.pythonCom` to `ReferenceDeployment.pythonGc` | 2 | `ReferenceDeployment.pythonCom.referenceTracked -> ReferenceDeployment.pythonGc.referenceTracked`<br>`ReferenceDeployment.pythonCom.referenceUntracked -> ReferenceDeployment.pythonGc.referenceUntracked` |

<details>
<summary>Subtopology <code>CdhCore.Subtopology</code></summary>

> ![Topology CdhCore.Subtopology](img/CdhCore.Subtopology.svg)
>
</details>

<details>
<summary>Subtopology <code>ComCcsds.FramingSubtopology</code></summary>

> ![Topology ComCcsds.FramingSubtopology](img/ComCcsds.FramingSubtopology.svg)
>
> | Bus | Wires | Connections |
> | --- | --- | --- |
> | `ComCcsds.SpacePacketFraming` to `ComCcsds.TmTcFraming` | 2 | `ComCcsds.SpacePacketFraming.dataOut -> ComCcsds.TmTcFraming.dataIn`<br>`ComCcsds.SpacePacketFraming.dataReturnOut -> ComCcsds.TmTcFraming.dataReturnIn` |
> | `ComCcsds.TmTcFraming` to `ComCcsds.SpacePacketFraming` | 5 | `ComCcsds.TmTcFraming.dataReturnOut -> ComCcsds.SpacePacketFraming.dataReturnIn`<br>`ComCcsds.TmTcFraming.comStatusOut -> ComCcsds.SpacePacketFraming.comStatusIn`<br>`ComCcsds.TmTcFraming.bufferDeallocate -> ComCcsds.SpacePacketFraming.bufferSendIn`<br>`ComCcsds.TmTcFraming.bufferAllocate -> ComCcsds.SpacePacketFraming.bufferGetCallee`<br>`ComCcsds.TmTcFraming.dataOut -> ComCcsds.SpacePacketFraming.dataIn` |
>
> <details>
> <summary>Subtopology <code>ComCcsds.SpacePacketFraming</code></summary>
>
> > ![Topology ComCcsds.SpacePacketFraming](img/ComCcsds.SpacePacketFraming.svg)
> >
> > | Bus | Wires | Connections |
> > | --- | --- | --- |
> > | `ComCcsds.spacePacketFramer` to `ComCcsds.comQueue` | 2 | `ComCcsds.spacePacketFramer.dataReturnOut -> ComCcsds.comQueue.dataReturnIn`<br>`ComCcsds.spacePacketFramer.comStatusOut -> ComCcsds.comQueue.comStatusIn` |
> > | `ComCcsds.spacePacketFramer` to `ComCcsds.commsBufferManager` | 2 | `ComCcsds.spacePacketFramer.bufferAllocate -> ComCcsds.commsBufferManager.bufferGetCallee`<br>`ComCcsds.spacePacketFramer.bufferDeallocate -> ComCcsds.commsBufferManager.bufferSendIn` |
> > | `ComCcsds.aggregator` to `ComCcsds.spacePacketFramer` | 2 | `ComCcsds.aggregator.dataReturnOut -> ComCcsds.spacePacketFramer.dataReturnIn`<br>`ComCcsds.aggregator.comStatusOut -> ComCcsds.spacePacketFramer.comStatusIn` |
> >
> </details>
>
> <details>
> <summary>Subtopology <code>ComCcsds.TmTcFraming</code></summary>
>
> > ![Topology ComCcsds.TmTcFraming](img/ComCcsds.TmTcFraming.svg)
> >
> </details>
>
</details>

<details>
<summary>Subtopology <code>DataProducts.Subtopology</code></summary>

> ![Topology DataProducts.Subtopology](img/DataProducts.Subtopology.svg)
>
</details>

<details>
<summary>Subtopology <code>FileHandling.Subtopology</code></summary>

> ![Topology FileHandling.Subtopology](img/FileHandling.Subtopology.svg)
>
</details>

_Solid box: component instance (green outline active, pink passive). Dashed box: imported topology. Chevron: port declared by this topology. Thick line with `/N`: a bus of N parallel connections, listed in the table under the diagram. Dashed line: connection that reaches inside an imported topology. Connections generated by connection patterns (command, events, telemetry, text events, time, health, parameters) are not drawn._

<!-- ssdd-template:topology:end -->

### Fault detection and response



| Fault | Resolution | Resolver component |
| --- | --- | --- |
| Camera cannot be opened | Warning event `CameraUnavailable`; no image is taken | `FprimePythonReference.ActiveImager` |
| Image capture fails | Warning event `ImagingError` | `FprimePythonReference.ActiveImager` |
| Image file cannot be written | Warning event `FileWriteError` with the file name and error | `FprimePythonReference.ActiveImager` |
| TCP send fails or no client is connected | `FAILURE` on `comStatusOut`; the communication queue holds further frames until `SUCCESS` | `FprimePythonReference.PythonTcpCom`, `Svc.ComQueue` |
| A component with a health port stops answering pings | Warning, then fatal event | `Svc.Health` |
| Rate group overruns its cycle | Warning event `RateGroupCycleSlip` | `Svc.ActiveRateGroup` |
| Software assertion fails | Fatal event | `Svc.AssertFatalAdapter` |
| Fatal event raised | Process is stopped | `Svc.FatalHandler` |

## Red flags

No element is `INHERITED-MODIFIED`. Flags on the project's own evidence:

| Element | Flag | Resolution |
| --- | --- | --- |
| `FprimePythonReference.PythonTcpCom` | Has no SDD | Open: write `Components/PythonTcpCom/docs/sdd.md` |
| `FprimePythonReference.ActiveImager`, `FprimePythonReference.PythonGc` | SDDs are the unfilled component template | Open: write the SDDs |
| `FprimePythonReference.ActiveImager`, `FprimePythonReference.PythonGc`, `FprimePythonReference.PythonTcpCom` | No unit tests and no checklist | Open |
| `FprimePython.PythonRateGroupDriver` | No published grade or upstream records | Open: `fprime-python` publishes no quality index |
| PYREF-004, PYREF-006, PYREF-007 | No system test verifies them | Open: see Tests |

## Tests

The system tests are the integration tests of `test/int/python_reference_integration_test.py`, run
against the running flight software.

| Test | Purpose | Requirements |
| --- | --- | --- |
| `test_is_streaming` | Telemetry reaches the ground system through `PythonTcpCom` | PYREF-001 |
| `test_send_command` | `CMD_NO_OP` is uplinked through `PythonTcpCom`, executed and its event received | PYREF-002 |
| `test_python_gc_telemetry` | `PythonGc` telemeters a non-zero `TrackedObjects` and `HeldReferences` | PYREF-003 |
| `test_active_imager_command` | `TAKE_IMAGE` is dispatched to `ActiveImager`, which raises `CameraUnavailable` or `ImagingStart` | PYREF-005 |

## External References


| Document | Identifier / Revision | Type | Governs |
| --- | --- | --- | --- |
| [F Prime](https://github.com/nasa/fprime) | `v4.3.0` | Framework | Inherited components, subtopologies and their SDDs |
| [fprime-python](https://github.com/fprime-community/fprime-python) | `d973ba33cd34` | Library | Python bindings, `PythonRateGroupDriver` |
| [Project README](../README.md) | `e7db63d` | Project document | Purpose, build, run and test of the reference |
| [F Prime quality index](https://github.com/nasa/fprime/tree/coverage/v4.3.0) | `v4.3.0 @ 7d8f579f159d` | Quality records | Grades, checklists and coverage of inherited elements |
