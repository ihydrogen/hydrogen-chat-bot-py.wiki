### The HCB-PY Configuration

The chat bot using custom implementation of configuration file. You can see it on /utils/config_file.py

#
The config syntax:
#
    field name -> field value
#
The following fields can be configured:
## Typing
* typing: bool - enable typing mode
* read before typing: bool - mark incoming message as read before typing
* typing speed from: int - start point of typing duration
* typing speed to: int - end point of typing duration
* typing static: bool - use only "typing speed to" for typing duration

### For example:
If you want to set random typing duration from 2 seconds to 5 seconds, use this config:
#
    typing -> true
    typing speed from -> 2
    typing speed to -> 5
    typing static -> false
#
If you want to set typing duration to 5 seconds, use this config:
#
    typing -> true
    typing speed from -> 5
    typing speed to -> 5
    typing static -> true
#
If you want to disable typing and send messages instantly, use this config:
#
    typing -> false