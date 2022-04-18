# CheckFolderExists
	(folderName : string)
> returns True if the folder name exists within the current directory otherwise returns False

# CheckFileExists
	(fileName : string)
> returns True if the file name exists within the current directory otherwise returns False

# CreateFolder
	(folderName : string)
> First checks if a folder with the same name already exists within the current directory if this check is False then a folder will be created in the current directory

# CreateFile
	(fileName : string)
> First checks if a file with the same name already exists within the current directory if this check if False then a file will be created in the current directory

# GetAllFoldersInFolder
	(folder : string = "/")
> returns a list of all the folders in a folder

# GetAllFilesInFolder
	(folder : string = "/")
> returns a list of all the files in a folder

# RecursiveReadList
	(l : list, returnData : list = [])
> returns a 1D list from an nD list

# RecursiveReadDict
	(d : dict, returnData : list = [])
> returns a 1D list from an nD dictionary

# SplitFileFromFolderPath
	(path : string)
> returns a file name and type from a folder path

# GetPath
	(fileName : string)
> returns a path of a file starting from the current directory

# SaveData
	(fileName : string, data : list or dict, fileIOType : string = "w", createNewFolderOrFile : boolean = True)
> writes data to a file

#### Supported file types
- Json
- Text file

# OpenFile
	(fileName : string)
> returns the contents of a file

# JsonToTxt
	(data : dict)
> returns a string version of the dict

# TxtToJson
	(txt : string)
> returns a dict from a string

# ConvertStringToType
	(txt : string)
> returns a dict, list or tuple depending on the contents of the string passed in

# RemoveFile
	(filePath : string)
> deletes a file from the current directory
