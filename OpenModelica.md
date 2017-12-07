# Basic information

# Installation 

# Removed models to grant compatibility 

In comparison to the master branch these models have been removed from the BuildingControlLib of the continuousIntegration branch to guarantee the library working with OpenModelica 1.11.0.

* TestRoomWithAutomationVDI3813
* TesterTimeProgramEnergyMode
* TimeProgramEnergyMode
* TimeProgramEnergyModeFunctionality
* TesterPriorityControl
* PriorityControl
* PriorityControlFunctionality
* TesterMacroSunblind
* MacroSunblind
* TesterRoomHeating
* TesterRoomSunshade
* TesterRoomHeatingSunshade

The following models have been removed from the BuildingControLibTest of the continuousIntegration branch, because the base models have been removed.

* TesterTimeProgramEnergyMode
* PriorityControl
* TesterMacroSunblind

# Virtualisation

## Available VMs

* release: OpenModelica 1.11.0
* stable: OpenModelica 1.12.0

## Using VirtualBox

Here is a table of supported virtual machine formats you can import in VirtualBox

| Format | Meaning of abbreveation | Provider |
|:---|:---|:---|
| `.vdi` | virtual disk image | VirtualBox |
| `.vmdk` | ? | VMWare |
| `.vhd` | virtual hard disk | Windows Virtual PC |
| `.hdd` | ? | Parallels |
| `.qed` | QUEMU enhanced disk | QUEMU |
| `.qcow` | QUEMU copy-on-write | QUEMU |
