Welcome to the my-samsung-tv-rc-skill wiki!

## Introduction
This skill integrates the samsungctl library. More information is available at [https://github.com/Ape/samsungctl](https://github.com/Ape/samsungctl).

The skill is extensively tested in German. I hope it works also in English ;-). A detailed reference to the intents can be found on this page: [Reference](../Reference) 

## Some hints...
Statements (utterances) are shown in italics.

Uncomplicated are instructions that result in only one (single) action. Example: _TV louder_. This is just a simple command to increase the volume by one level.

Another example: _TV next channel_. This sends a command to select the next entry from the (current) channel list.

A little more background action is done with a statement like: _TV station 123_. There the number 123 is decomposed into the single digits 1 - 2 - 3. These three numbers are transmitted to the TV one after the other with a certain delay and only then converted.

A selection of the stations by station name is in preparation. I don't know yet how I will implement it. Either via the configuration on home.mycroft.ai or via a structured file, which the user has to create himself. I would be happy about any suggestions!
 
Some speaking practice is needed for all intents that call a selection menu on the Samsung TV screen. Example: _TV channel selection_. This calls the (current) channel list on the TV. Now, with the classic IR remote, you would press the up and down cursor keys (or use left and right if you want to call up a different channel list) until you are on the channel you want to watch, then press ENTER.

I solved it in Mycroft with the get_response() function. When such a selection menu is called, there is first an audible instruction. Thereby the prompt keyword is called: 'direction'. After that Mycroft always makes a small pause until the confirmation tone sounds. Only then the direction may be named, e.g. _down_.

The dialog is programmed as recursion. Mycroft will keep asking for a 'direction' until the words _take_ or _leave_ fall. These two words end the recursion (or a silence). However, it is better to end the menu with 'take' or 'leave'. If the menu stops at the TV screen, the command is: _TV exit menu_.

The recursion is also used with: _TV Smart Hub_ or for _TV select input_. In the latter case, however, the fade-in time of the source menu is not sufficient to make the voice dialog meaningful. I don't know of any way to extend the menu's idle time. If there is only one other device connected besides the antenna connection, you can use the command: _TV antenna_ and _TV video recorder_ or _TV dvd player_ to switch between the two occupied connections.

Further uses result from a look into the reference. All intents are listed there.