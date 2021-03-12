# Why using a CLI when we can use graphical interfaces?

Most of the tools provided here are intended to be used via a CLI (Command Line Interface). The main reason being it is easier to program, adapt to headless computers (like some servers or clusters, etc.) and to control using other programs. One of the caviat of using a CLI is that it makes it less user friendly... which brings us to how to use a CLI. The first step is to start the command-line interpreter, which will allow you to launch the CLI and the second step is to specify the application name and arguments.

# Start a command-line interpreter
In Windows, there is a lot of ways of starting a command-line interpreter. Also, in my current version of Windows 10, Powershell (a non native command-line interpreter) is installed on the system by default, which can be handy. Following are four ways of starting a command-line interpreter.

## 1 - Using the Start menu
Open the start menu, type ``cmd`` or ``powershell`` and launch the application.

## 2 - Using the Run application
Press the keys ``Windows`` + ``R`` and type ``cmd`` or ``powershell``, then hit ``Enter``.

## 3 - Using only shortcuts
This technique differs depending of your operating system language, mine is French and thus I use the two following shortcuts:

``Windows`` + ``R`` followed by ``I`` (PowerShell with the user right, I mostly use this one, it is faster to launch on any recent Windows equiped computer)

or

``Windows`` + ``R`` followed by ``A`` and ``Enter`` (PowerShell with the admin right, do not use it, we do not need it here)

## 4 - Open PowerShell in a specific folder using the file explorer.
In your folder, press the ``Shift`` key and press the mouse right button, then select ``Open PowerShell here``. I also often use this method (since it is easier to go through the files and directories using the graphical user interface).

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
You can use ``Ctrl`` + ``C``. However, it is not always the case (in some applications, you need to use ``:q`` to leave the application). Note that when you are in the Python interpreter you have to write ``exit()`` or ``Ctrl`` + ``Z``.

# Using Python
You can start a Python interpreter in any of the previous console. First, you need to [install it (here Python 3.8.8, 32 bits is used)](https://www.python.org/downloads/release/python-388/). If you can, use the 32 bis (x86) Windows installer. Then you can launch it:

## Launch the Python interpreter in the console
``python`` or ``py`` or even ``py -3.8`` to insure the version you are using (you can also specify if you want to use a 32 or 64 bits version ``py -3.8-32``).

## Launch the interactive Python interpreter
``ipython`` acts like ``python`` but it handle interactive operations, like multilines code, and stunning colors.

## Launch a script
If you want to start a script, you can type in:

``py -3.8 script.py`` or ``ipython script.py`` to run the script.

## Launch a script in interactive mode
Just add the option ``-i`` before the path to the script:

``py -3.8 -i ../scripts/script.py``

At the end of the script execution, Python will continue to run and you will be able to interact with the variables or the Python script. It is an advanced feature of Python (so do not worry if you never use it).

## Install some Python packages
When running Python scripts, it is sometimes necessary to install some Python packages to be able to run the scripts. To do so, there is a lot of ways, but you can simply use ``pip`` which is installed alongside Python (when using the Windows installer). Some of those ways are:
### 1 - The bad way
When going through the package documentation, you often see the ``pip`` command, like ``pip install package_name``. You can use it, but it is far from ideal. If you have more than one version of Python on your computer it will be difficult to know for which version you are installing the packages.

### The good way
It is better to use ``py -3.8-32 -m pip install package_name``. If you have more than one package, you can append them to the command. Whith that method you know for which version of Python you are installing your package(s) and you can better sleep at night.

### The near ideal way
The near ideal way is to use the provided [requirements file](https://github.com/2010019970909/deltamed_coherence_openutils/blob/main/requirements.txt) and to run ``py -3.8-32 -m pip install -r ./path/to/requirements.txt``. This file can be generate easily with the `pipreqs` Python package (running ``pipreqs .\`` will generate the file). You can still improve your installation using virtual environment, etc. (but it is outside the scope this repository).

# And here?
In this project, you can either use an executable or the Python script. The scripts are used mainly during the development and you need Python and the associated packages to use them (see the previous paragraph). Whereas the executables can be used on Windows 10 (32 or 64 bits) and are standalone (no need to install Python, etc.).

If you use the script you will write something like:
```bash
C:\Users\vince> py path/to/script.py argument --option argument
```

Otherwise, with the executable you will write:
```bash
C:\Users\vince> path/to/executable.exe argument --option argument
```

In the other pages, the usage of each tool will be explained. Note that there is four scripts and associated executables. Among the scripts and executables, there is one GUI (Graphical User Interface).