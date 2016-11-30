# ACSI commands
## standard ACSI commands
standard ACSI commands are 6 bytes long :
* 00 : ID << 5 + (command code)
* 01 : LUN << 5 + block (hi 5bits)
* 02 : block (mid 8bits)
* 03 : block (low 8bits)
* 04 : count
* 05 : Control Byte

The device is identified by a 3 bit ID and a 3 bit LUN (logical unit number).
Command is a 5bit number.
The block (or sector) number is 21bit, allowing addressing 20971520 sectors.
As sectors are 512 bytes, this makes the 1GB limit.

## ICD extended ACSI commands
To overcome this limitation, the company ICD introduced devices which understand "extended commands".
Theses extended commands are 13 bytes long.
* 00 : ID << 5 + 0x1f (ICD command marker)
* 01 : (long) command code
* 02 : LUN << 5 + xxx
* 03 : block
* 04 : block
* 05 : block
* 06 : block
* 08 : count
* 09 : count
* 0A : 
* 0B : 
* 0C : 

## ACSI Commands
command codes :
* 00 = TEST UNIT READY
* 01 = unused
* 02 = unused
* 03 = REQUEST SENSE
* 04 = FORMAT DRIVE
* 05 = VERIFY TRACK
* 06 = FORMAT TRACK
* 07 = unused
* 08 = READ
* 09 = unused
* 0A = WRITE (PRINT for SLM Printers)
* 0B = SEEK
* 0C = unused
* 0D = unused
* 0E = unused
* 0F = unused
* 10 = unused
* 11 = unused
* 12 = INQUIRY
* 13 = unused
* 14 = unused
* 15 = MODE SELECT
* 16 = RESERVE (only SCSI?)
* 17 = RELEASE (only SCSI?)
* 18 = unused
* 19 = unused
* 1A = MODE SENSE
* 1B = START STOP UNIT / STOP PRINT
* 1C = unused
* 1D = SEND DIAGNOSTIC (only SCSI?)
* 1E = PREVENT ALLOW MEDIA REMOVAL
* 1F = ICD COMMAND MARKER

long command codes : 
* 25 = READ CAPACITY
* 28 = READ10
* 2A = WRITE10
* 2F = VERIFY
* 3E = READ_LONG
* 3F = WRITE_LONG
* A0 = REPORT LUNS

see more [SCSI Commands on Wikipedia](https://en.wikipedia.org/wiki/SCSI_command)

## CosmosEx custom commands
CosmosEx custom commands are in either 6 byte standard form, or 13 bytes ICD form.
They are fake "Test unit Ready" (TUN) commands.

### short CE command
* 00 : ID << 5
* 01 : 'C'
* 02 : 'E'
* 03 : CosmosEx module id
* 04 : CosmosEx command id
* 05 : xx

### long CE command
* 00 : ID << 5 + 0x1f (ICD marker)
* 01 : 0x00
* 02 : 'C'
* 03 : 'E'
* 04 : CosmosEx module id
* 05 : CosmosEx command id
* 06 : arg1
* 07 : arg2
* 08 : arg3
* 09 : arg4
* 0A : arg5
* 0B : arg6
* 0C :

### CosmosEx modules :
* #define HOSTMOD_CONFIG              1 : [config/config_commands.h](https://github.com/atarijookie/ce-atari/blob/master/ce_main_app/config/config_commands.h)
* #define HOSTMOD_LINUX_TERMINAL      2
* #define HOSTMOD_TRANSLATED_DISK     3 : [translated/gemdos.h](https://github.com/atarijookie/ce-atari/blob/master/ce_main_app/translated/gemdos.h)
* #define HOSTMOD_NETWORK_ADAPTER     4 : [netadapter_commands.h](https://github.com/atarijookie/ce-atari/blob/master/ce_main_app/network/netadapter_commands.h)
* #define HOSTMOD_FDD_SETUP           5
* #define HOSTMOD_MEDIA_STREAMING     6

