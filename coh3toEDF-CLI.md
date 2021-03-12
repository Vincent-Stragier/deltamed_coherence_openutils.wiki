The script ``coh3toEDF.py`` and associated executable ``coh3toEDF.exe`` are intended to be used as a batch conversion tool (from ``.eeg`` coh3 Deltamed files to the EDF - European Data Format - format). To do so, in a Windows console you can write:

```
C:\Users\vince> .\path\to\coh3toEDF.exe -h

```

With the above command you get the help of the tool.

N.B.: ``.\path\to\coh3toEDF.exe -h`` and ``py -3.8 .\path\to\coh3toEDF.py -h`` are in fine equivalent command, however the last one needs Python 3.8 and its dependencies to be installed.

The positional argument ``path`` must always be provided. Then if you do not want to store the converted files inplace, you must provide the optional argument ``-dp path/to/converted/dataset`` or ``--destination_path path/to/converted/dataset``.

And finally you can provide the argument ``-y``, ``--yes`` or ``-n``, ``--no`` to execute the script directly or to quit it after prompting the parsed arguments.

```
C:\Users\vince> "D:\Vincent\Bureau\Executables\coh3toEDF.exe" path/to/dataset -dp path/to/anonymised/dataset -fn -n

C:\Users\vince> "D:\Vincent\Bureau\Executables\coh3toEDF.exe" E:\dataset\ -dp E:\anonymised_dataset\ -y

```

