# HydSim–Abaqus interface

Python coupling interface, BP2 installation test inputs and verification reports for Abaqus/Standard 2025.

**[Download the interface and BP2 verification package](hydsim-abaqus-interface.zip?raw=true)**

Extract the ZIP before running the check. From the extracted folder, run `python verify_archive.py` with Python 3.10 or later in normal mode. The script uses the standard library to check archived results and file hashes.

The installation test covers two accepted steps over 0.2 s. The archived local acceptance report covers 13 Abaqus jobs. This short test checks the coupling workflow only.

The package includes the Python adapter, example input and mesh, and original third-party notices. A live run requires the matching HydSim runtime, a compatible ODB extractor and licensed Abaqus/Standard 2025. These binaries are supplied separately. See the README inside the ZIP for instructions.

## Archive SHA-256

`f097e5ac1e5493bed3dba96592f67a2f95831aac1e4df64f3e12f666e6a3cd0c`
