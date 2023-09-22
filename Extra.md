# Quirks / Extra
1. The low level manner in which the keyboard is capture means that functions work when a key is disabled with xmodmap
2. If .Xmodmap isn't enough for disabling a key (some keys are still picked up by browsers; eg. F7) [this wiki](https://wiki.archlinux.org/title/Map_scancodes_to_keycodes) covers how to remap it to an unused key, maybe f13-f24.
3. Can be used with more than just the keyboard, can interact with anything that outputs to events (may need to modify some code) 
    - Ex. In evtest the laptop lid switch outputs show up  as  
    ```
    Event: time 1681146031.388762, type 5 (EV_SW), code 0 (SW_LID), value 1
    Event: time 1681146031.388762, -------------- SYN_REPORT ------------
    Event: time 1681146032.121323, type 5 (EV_SW), code 0 (SW_LID), value 0
    Event: time 1681146032.121323, -------------- SYN_REPORT ------------
    ```
    - If we changed `if(ev.type == EV_KEY)` to EV_SW we are able to execute commands under code 0. ([more info on event types](https://www.kernel.org/doc/html/v4.17/input/event-codes.html#event-types))
    - Also would need to remove the checks for numlock status, given there is no numlock/numlock led, (the lines with libevdev_uinput_write_event and the while loop), and check if there are no interferences with the keycodes reserved for modifiers keys (29,42,54,56,97,100) or the EV_LED with code 0 (won't necessarily mess things up).
4. Depending on what you are doing, it may help to append an & at the end of the `system()` command. &emsp; [more info](https://stackoverflow.com/questions/6962156/is-there-a-way-to-not-wait-for-a-system-command-to-finish-in-c) However, this may introduce race conditions, with commands competing over the same resources at the same time.
5. More on interactions with [fn key](https://askubuntu.com/questions/270416/how-do-fn-keys-work)
6. Still works when you switch tty's, probably a con, depending on your use case.
7. For devices that disconnect and reconnect, thereby changing the event#. A symlink can be created to automatically map to the newly created event [Instructions](https://unix.stackexchange.com/questions/704759/finding-the-dev-input-event-path-of-a-device-from-its-name) (I use this for wireless headphones). Upon reconnecting the device file needs to be reopened (AKA, run program again)  
    - Program uses setuid to allow for proper command execution (seteuid does not work properly), but setuid cant be reversed to escalate privileges like seteuid. Thus, needing to be reran. [more info](https://man7.org/linux/man-pages/man2/setuid.2.html#DESCRIPTION)
    - Seems to be possible if forked, but would need a rewrite, might do at some point. [more info](https://stackoverflow.com/questions/19048015/linux-c-programming-execute-as-user)
