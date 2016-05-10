# ACSI commands
## standard ACSI commands
standard ACSI commands are 6 bytes long :
* 00 : ID << 5 + (command code)
* 01 : LUN << 5 + block (hi 5bits)
* 02 : block (mid 8bits)
* 03 : block (low 8bits)
* 04 : block count
* 05 : Control Byte

The device is identified by a 3 bit ID and a 3 bit LUN (logical unit number).
Command is a 5bit number.
The block (or sector) number is 21bit, allowing addressing 20971520 sectors.
As sectors are 512 bytes, this makes the 1GB limit.

## ICD extended ACSI commands
To overcome this limitation, the company ICD introduced devices which understand "extended commands".
Theses extended commands are 13 bytes long.
* 00 : ID << 5 + 0x1f (ICD command marker)
* 01 : 

## ACSI Commands
command code :
* 00 = TEST UNIT READY
* 03 = REQUEST SENSE
* 04 = FORMAT DRIVE
* 05 = VERIFY TRACK
* 06 = FORMAT TRACK
* 08 = READ
* 0A = WRITE
* 0B = SEEK
* 12 = INQUIRY
* 15 = MODE SELECT
* 1A = MODE SENSE
* 1E = PREVENT ALLOW MEDIA REMOVAL
* 1F = ICD COMMAND MARKER

## CosmosEx custom commands
CosmosEx custom commands are in either 6 byte standard form, or 13 bytes ICD form.

### short CE command
* 00 : ID << 5
* 01 : 'C'
* 02 : 'E'
* 03 : CosmosEx module id
* 04 : xx
* 05 : xx

### long CE command
* 00 : ID << 5 + 0x1f (ICD marker)
* 01 : 0x00
* 02 : 'C'
* 03 : 'E'
* 04 : CosmosEx module id
* 05 :
* 06 :
* 07 :
* 08 :
* 09 :
* 0A :
* 0B :
* 0C :

