.. _lima-tango-ufxc:

Ufxc Tango C++ device
==========================

This is the reference documentation of the Ufxc Tango C++ device.

The generic device ``DetectorType`` property must be set to ``Ufxc``. The UFXC model (U2C, U2COS or U8DEM) is selected with the ``UfxcModel`` property of the specific device.


Properties
----------

====================================== ========================= ================== ===============================================
Property name                          Default value             Type               Description
====================================== ========================= ================== ===============================================
UfxcModel                              U2C                       String             Allows to specify the UFXC model: U2C, U2COS or U8DEM.
ConfigIpAddress                        127.0.0.1                 String             IP address of the DAQ configuration link (TCP).
ConfigPort                             0                         ULong              Port of the DAQ configuration link (TCP).
SFPCount                               1                         UShort             Number of SFP links (UDP).
SFP<n>IpAddress                        127.0.0.1                 String             IP address of the SFP link n (n from 1 to SFPCount).
SFP<n>Port                             0                         ULong              Port of the SFP link n (n from 1 to SFPCount).
SFPMTU                                 1500                      ULong              MTU value of the SFP ports in bytes.
Timeout                                0                         ULong              Socket timeout in ms.
AutoLoad                               False                     Boolean            Allows to Reload the last used Detector Configuration file at each init of the device.
DetectorConfigFiles                    ALIAS;PATH_AND_FILE_NAME  Array of String    Define the list of Detector Configuration files and their associated alias.
MemorizedConfigAlias                   ALIAS                     String             Only the device could modify this property. The User should never change this property.
MemorizedThresholdLow                  0                         Float              Only the device could modify this property. The User should never change this property.
MemorizedThresholdHigh                 0                         Float              Only the device could modify this property. The User should never change this property.
MemorizedTriggerAcquisitionFrequency   0                         Float              Only the device could modify this property. The User should never change this property.
MemorizedGeometricalCorrection         False                     Boolean            Only the device could modify this property. The User should never change this property.
MemorizedCountingMode                  STANDARD                  String             Only the device could modify this property. The User should never change this property.
====================================== ========================= ================== ===============================================


For U8DEM, set ``UfxcModel`` to ``U8DEM`` before the first start. The
specific device creates missing properties in the Tango database
when it is initialized, without changing existing values. The factory only
reads the properties and may run before the specific device is initialized.
A missing ``UfxcModel`` defaults to ``U2C``. A missing ``SFPCount``
defaults to 3 for U8DEM and 1 otherwise; set it explicitly if the installation
uses a different number. Only links from 1 to ``SFPCount`` are used.

Missing ``ConfigIpAddress`` and ``SFP<n>IpAddress`` are created with
``127.0.0.1``. Missing ``ConfigPort`` and ``SFP<n>Port`` are created with
``0``. The factory does not open the camera if an address or port is missing
or a port is zero. Fill in the actual addresses and ports and restart the server.

At init, the device loads the ``MemorizedConfigAlias`` configuration file if ``AutoLoad`` is true,
then writes the memorized thresholds, geometrical correction and counting mode to the detector.


Attributes
----------

=============================== ======================== ================== ===============================================
Attribute name                  Read/Write               Type               Description
=============================== ======================== ================== ===============================================
libVersion                      R                        String             Get the Ufxc Library Version (expert).
firmwareVersion                 R                        String             Get the firmware version of the DAQ (expert).
currentAlias                    R                        String             Get the current Alias used to load the configuration file.
currentConfigFile               R                        String             Get the path+name of the current configuration file (expert).
detectorTemperature             R                        ULong              Get the detector temperature in degree Celsius.
thresholdLow                    R/W                      Float              Set the low threshold (keV) for all chips.
thresholdHigh                   R/W                      Float              Set the high threshold (keV) for all chips.
thresholdLow<n>                 R                        ULong              Read the low threshold in DAC counts for chip n (expert).
thresholdHigh<n>                R                        ULong              Read the high threshold in DAC counts for chip n (expert).
countingMode                    R/W                      String             Define the counting mode (see below).
geometricalCorrection           R/W                      Boolean            Enable/Disable the geometrical correction. If enabled, the gaps between the chips are filled with data interpolated from adjacent pixels.
triggerAcquisitionFrequency     R/W                      Float              Define the trigger acquisition frequency (Hz) in the pump & probe mode.

                                                                            pump_probe_nb_frames = (round(exposureTime*triggerAcquisitionFrequency/2))*2
=============================== ======================== ================== ===============================================


The thresholds are converted to DAC counts with the calibration of the loaded
detector configuration file: a configuration file must be loaded before writing them.

There is one pair of read-only expert threshold attributes per chip, numbered
from 1 (two pairs on U2C/U2COS, eight pairs on U8DEM).

The available counting modes are (short label accepted in writing):

========================== =========== ================= ============================
Counting mode              Short label Pixel depth       Trigger modes
========================== =========== ================= ============================
CONTINUOUS_2               C2          2 bits            INTERNAL_SINGLE, EXTERNAL_SINGLE
CONTINUOUS_4               C4          4 bits            INTERNAL_SINGLE, EXTERNAL_SINGLE
CONTINUOUS_8               C8          8 bits            INTERNAL_SINGLE, EXTERNAL_SINGLE
CONTINUOUS_14              C14         14 bits           INTERNAL_SINGLE, EXTERNAL_SINGLE
STANDARD_14                S14         14 bits           INTERNAL_SINGLE, EXTERNAL_SINGLE
LONG_COUNTER_28            L28         28 bits           INTERNAL_SINGLE, EXTERNAL_SINGLE
PUMP_PROBE_PROBE_32        P32         32 bits           EXTERNAL_MULTI
========================== =========== ================= ============================

``triggerAcquisitionFrequency`` is only applied in the PUMP_PROBE_PROBE_32 counting mode.

For U8DEM, ``detectorTemperature`` is reported with quality ``ATTR_INVALID``
because this model does not provide the slow-control temperature readout.
The device does not call the camera or access the detector for this attribute.


Commands
--------

======================= =============== ======================= ===========================================
Command name            Arg. in         Arg. out                Description
======================= =============== ======================= ===========================================
Init                    Void            Void                    Do not use
State                   Void            Long                    Return the device state
Status                  Void            String                  Return the device state as a string
LoadConfigFile          String          Void                    Load the detector configuration file designed by its alias (see DetectorConfigFiles)
======================= =============== ======================= ===========================================