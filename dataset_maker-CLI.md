The script ``dataset_maker.py`` and associated executable ``dataset_maker.exe`` are intended to build a dataset anonymised or not using an Excel file and a list of path where to pick the ``.eeg`` files. It has not be fully tested yet, but the usage will be explained here anyway. You can first run the following command:

```
C:\Users\vince> .\path\to\dataset_maker.exe -h
usage: dataset_maker.exe [-h] [-fn] [-na] [-y | -n] xlsx destination_path

positional arguments:
  xlsx                  list of recordings to import
  destination_path      destination of the dataset

optional arguments:
  -h, --help            show this help message and exit
  -fn, --parent_folder_as_name_field
                        if set, fill the name field with the name of the file's parent.folder.
  -na, --non_anonymised
                        if set, the dataset will not be anonymised.
  -y, --yes             if set, the program will start directly
  -n, --no              if set, the program will exit directly
```

With the above command you get the help of the tool.

N.B.: ``.\path\to\dataset_maker.exe -h`` and ``py -3.8 .\path\to\dataset_maker.py -h`` are in fine equivalent command, however the last one needs Python 3.8 32 bit (x86) and its dependencies to be installed.

The positional arguments ``xlsx`` and ``destination_path`` must always be provided. The first argument is the path to the Excel (``.xlsx`` file used to define the dataset content and structure) and the last is used to specify where to copy the files to build the dataset.

The optional argument ``-fn`` or ``--parent_folder_as_name_field`` is used to specify if you want to replace the content of the field name with the name of the parent folder in which the file to anonimyse will seat.

The optional argument ``-na`` or ``--non_anonymised`` is used to specify that you do not want to anonymise the ``.eeg`` files.

And finally you can provide the argument ``-y``, ``--yes`` or ``-n``, ``--no`` to execute the script directly or to quit it after prompting the parsed arguments.

When you start the script it will first look in the location specified in the ``dataset_maker.config`` file. If this file is not present, just start the program one time with ``dataset_maker.exe path/to/xlsx path/to/dataset`` and it will generate the configuration file with a list of all the detected drives. Or you can use ``notepad++`` and write the following (where "X:\\" and "W:\\path\\to\\data" are the source path whom you will be using). Note that the order is important (the program will firstly fetch the files in "X:\\", then in "W:\\path\\to\\data".

```json
{
   "data_sources": [
       "X:\\", "W:\\path\\to\\data"
   ]
}
```



```
C:\Users\vince> "D:\Vincent\Bureau\Executables\dataset_maker.exe" dataset.xlsx E:\path\to\dataset -fn -na -n
xlsx: dataset.xlsx
destination_path: E:\path\to\dataset
parent_folder_as_name_field: True
non_anonymised: True
yes: False
no: True
C:\Users\vince> "D:\Vincent\Bureau\Executables\dataset_maker.exe" E:\anonymised_dataset\ -dp E:\anonymised_dataset_EDF\ -y

```
We can see that the first command did exit after prompting the parsed arguments, has intended with the ``-n`` or ``--no`` parameter.

** TODO: Add an example **