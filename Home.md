# Welcome to the hydrogen-chat-bot-py wiki!

## Setting up bot

### Note: You must have python3, python3-pip, git installed in your system!
### On Ubuntu you can install it using:
    sudo apt-get install -y python3 python3-pip git

### To Set up just clone it from Github using following command:
    git clone https://github.com/ihydrogen/hydrogen-chat-bot-py.git

***


## Starting bot
### run "bot.py" file in project directory    
    ./bot.py
### or
    python3 bot.py

Log in to your account and run the script again. Select acc from menu
You're in console!

***

### Problems with installing and running
    ImportError: No module named 'requests'
### Use this:
    pip3 install requests
#
    ImportError: No module named 'vk'
### To fix you need to install vk api wrapper for python using command:
    pip3 install vk
