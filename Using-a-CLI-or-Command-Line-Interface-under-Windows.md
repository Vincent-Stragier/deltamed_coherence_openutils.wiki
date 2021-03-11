# Why using a CLI when we can use graphical interfaces?

Most of the tools provided here are intended to be used using a CLI (Command Line Interface). The main reason being it is easier to program, adapt to headless computers (like some servers or clusters, etc.) and to control using other programs. One of the caviat of using a CLI is that it makes it less user friendly... which brings us to how to use a CLI. The first step is to start the command-line interpreter and the second step is to specify the application name and arguments.

# Start a CLI
In Windows, there is a lot of way of starting a command-line interpreter. Also, in my current version of Windows 10, Powershell (a non native command-line interpreter) is also installed on the systems by default, which can be handy. Following are four ways of starting a command-line interpreter.

## Using the Start menu
Open the start menu, type ``cmd`` or ``powershell`` and launch the application.

## Using the Run application
Press the keys ``Windows`` + ``R`` and type ``cmd`` or ``powershell``, then hit ``Enter``.

## Using only shortcuts
This technique differs depending of your operating system language, mine is French and thus I use the two following shortcuts:

``Windows`` + ``R`` followed by ``Windows`` + ``I`` (PowerShell with the user right, I mostly use this one, it is faster to launch on any recent Windows equiped computer)

or

``Windows`` + ``R`` followed by ``Windows`` + ``A`` and ``Enter`` (PowerShell with the admin right, do not use it, we do not need it here)

## Open PowerShell in a specific folder using the file explorer.
In your folder, press the ``Shift`` key and press the mouse right button, then select ``Open PowerShell here``. I also use this method a lot.

# What does it look like?
## PowerShell or PS
![PowerShell (PS)](https://github.com/2010019970909/deltamed_coherence_openutils/blob/main/doc/img/CLI/PS.jpg)

## CMD (native command-line interpreter)
![Windows cmd](https://github.com/2010019970909/deltamed_coherence_openutils/blob/main/doc/img/CLI/cmd.jpg)

Both consoles (command-line intepreters) can run more or less the same applications. Once started, the last line indicates where the interpreter will launch the command, which is important to keep in mind. Actually if you want to reach a file in an other folder, you most indicate its relative (``.\other_folder\filename.extension``) or its full path (``C:\Users\vince\other_folder\filename.extension``). This file can be an application or another type of file or even a folder.

## Tips
### Autocompletion
Sometime you can use the key ``Tab`` to autocomplete a command or a path that you are writing.

### Change directory command
``cd`` is an universal command which you can use to move the interpreter execution path (current working directory). ``cd .\folder\subfolder`` will move you to the subfolder, ``cd ..`` will take you back to the parent directory. You can also use an absolute path.

### List the directory
``ls`` is exclusive to Powershell and allows you to display the content of the current working directory. ``dir`` can be used in both interpreters.

### Cancel a task
You can use ``Ctrl`` + ``C``. However, it is not always the case (in some applications, you need to use ``:q`` to leave the application).

