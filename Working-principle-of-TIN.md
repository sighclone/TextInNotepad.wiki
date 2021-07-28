# In this section we will see how TIN works
TIN is essentially not a complete and foolproof malware. You can use TIN to create ransomware or other stronger malwares but TIN is intentionally not moulded into a definite malware.

### TextInNotepad is primarily based of invader.py, a python script that does the following:
1. Launches other processes/programs
    > It launches noTaskMgr.py (discussed later)
2. Blocks user's keyboard and mouse input
    > It forces the user's mouse's position to (0, 0) of the screen at all times. It directly blocks keyboard input with the exception of the `ctrl+alt+del` combination
3. Controls the user's computer based on its UI
    > Since TIN is UI based, it cannot gauge if the OS has responded yet or not to its requests, at most times. To resolve this, TIN simply waits for a few milliseconds before performing each task. This time duration can be edited to give larger intervals if the computer is very slow. !-if you know an alternative solution to this, please do contribute!
4. Writes in notepad
    > Like most tasks performed by TIN, writing in notepad too uses the python module `pyautogui`. You can edit this to show any text on notepad.

### As mentioned before, invader.py cannot block the `ctrl+alt+del` key combination. Therefore, TIN uses noTaskMgr.py, another python script that does the following:
(`ctrl+alt+del` in itself is useless until the user opens task manager there to close TIN, therefore the objective is to not let that happen)
1. Constantly check for any window with the title `Task Manager`
2. If `Task Manager` has been opened, then run the batch file `cancellor.bat` and wait for it to execute

### Cancellor.bat shuts off the system
By shutting the system off, the user cannot close TIN and therefore cannot unblock their keyboard and mouse input. When the user turns on their computer after this, TIN is already a startup app.

### Preventing Admin user from removing TIN
TIN cannot run as a startup app for all users as it does not have administrator privilages. This also means that the admin user of the computer has access to the startup folder. However, it is unlikely that they will spot TIN as it is disguised as `Microsoft Windows Search Indexer`. In the end, as mentioned earlier, TIN is essentially not a complete and foolproof malware. You can use TIN to create ransomware or other stronger malwares but TIN is intentionally not moulded into a definite and complete malware. I still choose not to use this like an excuse for its weaknesses, therefore, if you have a solution I encourage you to raise a PR.