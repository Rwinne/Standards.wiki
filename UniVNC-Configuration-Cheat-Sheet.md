# Endurance Cart UniVNC Configuration Cheat Sheet

## Purpose
For machines with **Endurance carts**, update the `UniVNC_Config.ini` file so the customer does **not** need to enter the password every time they connect through Portal.

## File to Update
`UniVNC_Config.ini`

## Required Changes
Use the following configuration:

```ini
[UltraVNC]
Path="C:\Program Files\uvnc bvba\UltraVnc"
EXEFile="vncviewer.exe
ConfigFile="options.vnc"
WindowTitle="Unitronics"

[UniVNC1]
Enabled=True
Name=Endurance1
IPAddress=210.210.210.202::5900 -password PVpass1
VNCConfigPath="\Lib\UniVNC\Config\Endurance1.vnc"

[UniVNC2]
Enabled=True
Name=Endurance1
IPAddress=210.210.210.203::5900 -password PVpass1
VNCConfigPath="\Lib\UniVNC\Config\Endurance1.vnc"