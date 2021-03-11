# About this page
This page contains the documentation of the anonymisation GUI. This GUI is intended to anonymise ``.eeg`` files which follow the Deltamed format (coh3).

# How to install this tool
The anonymisation tool is packaged for Windows only. You can find all the tools related to this project in the release page of this repository.

To use the anonymisation GUI no installation is needed, you should only click on the application 
``EEG_anonymiser.exe``. During the first run it will create a ``data`` folder in which it will store the program preferences (state of the check boxes and last source path).

# How to use the tool

First, you have to select either a folder from where to anonymise the file or one or more files and a destination folder (the anonymisation can also be done inplace). To do so you can use the menu ``File > Select folder``, to select a folder and ``File > Select file(s)`` to select one or more files. Futhermore, you can select one or more files using the ``...`` button in the source group box. Moreover, you must select a destination path. It is acheived by using the ``...`` button in the destination group box. If you do not select a destination folder, the anonymisation will be done inplace (do not worry, in that case you will first get a warning message).

Second, you must specify which fields to anonymise (the checked fields will be erased). When the name is anonymised, you can replace the patient name by the name of the parent folder in which it will ends.

Third, start the anonymisation using the ``OK`` button. During the execution, you can cancel the operation using the ``Cancel`` button, however it will not restore the files already anonymised.