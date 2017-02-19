
When incoming message processing, bot execute *.py files in /modules directory until entry method of some module will return text of message that need to send to incoming message sender
#
## Creating a test module
### Each module must have name. version and author fields. They can be defined by following code:
#
    module_name = "Name of the module"
    module_version = "Version of the module"
    module_author = "Author of the module"
#
### Additional fields:
* module_description - description of the module
* module_entry - entry function of the module e.g. main(message, long_pool_thread) my_entry_point(message, long_pool_thread), etc...

#
### Module entry point arguments

* message - Message object. See Message class in https://github.com/ihydrogen/hydrogen-chat-bot-py/blob/master/api.py
* long_pool_thread - The instance of Long pool thread. See https://github.com/ihydrogen/hydrogen-chat-bot-py/blob/master/long_pool/long_pool.py

#
### Let's create a test module
Create new python file in /modules directory. e.g. /modules/my_test_module.py
#
In linux you can create file by this command:

    touch modules/my_test_module.py
#
OK, the next step is define required fields.
#
Open my_test_module.py in text editor and add following lines:
#
    module_name = "My Hello world Module!"
    module_version = "0.0.1"
    module_author = "Write your name here"
#
If you wish, you can define description of module or change entry point from default main(message, lpthread):
#
    module_description = "This is Description of my Hello world module! I love python!"
    # module_entry = "main"
#
OK, now let's create a entry func.
#
    def main(message, lpthread):
        if not message.is_out() and message.body,lower() == 'Hello':
            return "World!"
#
* if not message.is_out() - check if message is incoming
* and message.body,lower() == 'Hello' - check if low case of body is equal to 'Hello'
* return "World!" - tell bot send to peer message with text "World!"

#
Now, all code:
#

    module_name = "My Hello world Module!"
    module_version = "0.0.1"
    module_author = "Write your name here"

    module_description = "This is Description of my Hello world module! I love python!"
    # module_entry = "main"

    def main(message, lpthread):
        if not message.is_out() and message.body,lower() == 'Hello':
            return "World!"

#


    
