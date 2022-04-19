


# CheckFolderExists
	(folderName)
> folderName : string

> Returns True if the folder name exists within the current directory otherwise returns False

# CheckFileExists
	(fileName)
> fileName : string

> Returns True if the file name exists within the current directory otherwise returns False

# CreateFolder
	(folderName)
> folderName : string

> First checks if a folder with the same name already exists within the current directory if this check is False then a folder will be created in the current directory

# CreateFile
	(fileName)
> fileName : string

> First checks if a file with the same name already exists within the current directory if this check if False then a file will be created in the current directory

# GetAllFoldersInFolder
	(folder="/")
> folder : string = "/"

> Returns a list of all the folders in a folder

# GetAllFilesInFolder
	(folder="/")
> folder : string = "/"

> Returns a list of all the files in a folder

# RecursiveReadList
	(l, returnData=[])
> l : list
> returnData : list = []

> Returns a 1D list from an nD list

# RecursiveReadDict
	(d, returnData=[])
> d : dict
> returnData : list = []

> Returns a 1D list from an nD dictionary

# SplitFileFromFolderPath
	(path)
> path : string

> Returns a file name and type from a folder path

# GetPath
	(fileName)
> fileName : string

> Returns a path of a file starting from the current directory

# SaveData
	(fileName, data, fileIOType="w", createNewFolderOrFile=True)
> fileName : string
> data : list or dict
> fileIOType : string = "w"
> createNewFolderOrFile : boolean = True

> Writes data to a file

> Supported file types
- Json
- Text file

# OpenFile
	(fileName)
> fileName : String

> Returns the contents of a file

# JsonToTxt
	(data)
> data : dict

> Returns a string version of the dict

# TxtToJson
	(txt)
> txt : string

> Returns a dict from a string

# ConvertStringToType
	(txt)
> txt : string

> Returns a dict, list or tuple depending on the contents of the string passed in

# RemoveFile
	(filePath)
> filePath : string

> Deletes a file from the current directory
