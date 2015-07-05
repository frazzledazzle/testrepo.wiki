# rMP3 Playback Module User Manual

  * [Features](features)
  * [Overview](overview)
  * [System Diagram](system_diagram)
  * [Interface](interface)

# Specifications and Standards

  * [Electrical Characteristics](electrical_characteristics)
  * [Timing Characteristics](timing_characteristics)
  * [Mechanical Drawing](mechanical_drawing)

# Connectors

  * [Arduino Connector](connectors#arduino_connector)
  * [Rogue Connector 1 (JP1)](connectors#rogue_connector_1)
  * [Rogue Connector 2 (JP2)](connectors#rogue_connector_2)
  * [FTDI Cable Connector (JP3)](connectors#ftdi_cable_connector)
  * [Input Connector (JP4)](connectors#input_connector)
  * [Line-Out Connector (JP7)](connectors#line-out_connector)
  * [Other Connectors (JP5, JP6, DNU)](connectors#other_connectors)

# Communications Protocol

  * [Description](communications_protocol#description)
  * [Command Format](communications_protocol#command_format)

# Settings

  * [Overview](settings)
  * **Communication Settings**
    * [Serial Bitrate](settings#serial_bitrate)
    * [Prompt Character](settings#prompt_character)
    * [Response Delay](settings#response_delay)
  * **Non-volatile Playback Settings (loaded on start-up)**
    * [Volume](settings#volume)
    * [Loop Count](settings#loop_count)
    * [Boost](settings#boost)
  * **File System Settings**
    * [Copy Style](:ummc:documentation:settings#copy_style)
    * [Read/Write Line Terminator](:ummc:documentation:settings#readwrite_line_terminator)
    * [Write Timeout](:ummc:documentation:settings#write_timeout)
    * [Listing Style](:ummc:documentation:settings#listing_style)
  * **Input/Output Interface Settings**
    * [Input Style](settings#input_style)
    * [Hardware Busy Indicator](settings#hardware_busy_indicator)
    * [Input File Number Offset](settings#input_file_number_offset)
    * [Input Non-stop Control](settings#input_non-stop_control)
    * [Input Polarity Control](settings#input_polarity_control)
    * [Switch Input Debounce Mode](settings#switch_input_debounce_mode)


# Command Set

## General Commands

  * [Version](.:command:version)
  * [Settings](.:command:settings)

## Playback Commands

  * [Play File](.:command:play_file)
  * [Play Next](.:command:play_next)
  * [Jump (FF/REW)](.:command:jump)
  * [Stop](.:command:stop)
  * [Pause](.:command:pause)
  * [Playback Status](.:command:playback_status)
  * [Playback Information](.:command:playback_information)
  * [Play Tone](.:command:play_tone)
  * [Playback Speed Change](.:command:playback_speed_change)
  * [Reset Audio](.:command:reset_audio)
  * [Volume](.:command:volume)
  * [Loop Count](.:command:loop_count)
  * [Audio Boost](.:command:boost)

## File Commands

<WRAP info round>***__Info__***
All File Commands are identical to the file commands available on the uMMC (shown below).  Be sure to prefix each command with "''FC''".  e.g. ''**FC** O 1 R /FILE.TXT''
</WRAP>

  * [Set Attributes](:ummc:documentation:command:set_attributes)
  * [Copy](:ummc:documentation:command:copy)
  * [Close](:ummc:documentation:command:close)
  * [Change Timestamp](:ummc:documentation:command:change_timestamp)
  * [Erase File](:ummc:documentation:command:erase_file)
  * [Free Handle](:ummc:documentation:command:free_handle)
  * [Info](:ummc:documentation:command:info)
  * [Jump](:ummc:documentation:command:jump)
  * [Card Info](:ummc:documentation:command:card_info)
  * [List Directory](:ummc:documentation:command:list_directory)
  * [Make Directory](:ummc:documentation:command:make_directory)
  * [Rename](:ummc:documentation:command:rename)
  * [Open](:ummc:documentation:command:open)
  * [Query Volume/Card](:ummc:documentation:command:query_volume)
  * [Read](:ummc:documentation:command:read)
  * [Read Line](:ummc:documentation:command:read_line)
  * [Truncate](:ummc:documentation:command:truncate)
  * [Write](:ummc:documentation:command:write)
  * [Write Line](:ummc:documentation:command:write_line)
  * [File Status](:ummc:documentation:command:file_status)

# Appendix

  * [Settings Table](settings_table)
  * [Error Codes](error_codes)
