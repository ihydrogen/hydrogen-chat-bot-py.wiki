Program contains a simple console that helps you to control bot. To get there you need to select account
![Example of bot console](https://ilyantx.com/github-hcbpy/bot_console.png)
#
You can do following things:
#
### Message Processing Modules

    modules info "MODULE NAME" - get info about module with filename "MODULE NAME" (WITHOUT .py)
    modules info -a - get info about all enabled modules
    modules (un)load (MODULE NAME) - (un)load module with filename "MODULE NAME" (WITHOUT .py)
    modules (un)load -a - (un)load all modules
#
### Long pool thread control

    longpool status - get status of long pool thread 
    longpool stop - stop long pool thread
    longpool start - start long pool thread
    longpool restart stop and start long pool thread
#
### Bot Account Online state control (Now only in "auto-online" branch)

    setonline _cron - set online state of user to 15 mins (from VK API). Use this for cron:)
    setonline start - set online state of user each 1 min (this will run new thread)
    setonline stop - stop online-set thread
#
### Other

    chacc - set current account
    exit - exit(0)
    info - show information
    log - print all log (or use 'log "NUMBER"' to print last "NUMBER" log messages)
    sendmsg [ID] [TEXT...] - send vk message
#

All these commands you can find in [/consile/](https://github.com/ihydrogen/hydrogen-chat-bot-py/tree/master/console) directory