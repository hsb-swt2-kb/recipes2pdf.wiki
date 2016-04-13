## General
Code and comments need to be in english!

##Code layout
- Use CamelCase

##Names
- All names in english
- Self explaining names must be used (i.e. Car.drive(), int counter, String name)
- Classes must start with a capital letter (i.e. BaseClass)
- Abstract classes must start with a capital "A" (i.e. ABaseClass)
- Interfaces must start with a capital "I" (i.e. IBaseClass)
- Methods must start with a lower case letter and an action  (i.e. getName(), defineData(), startConverter())
- Variables must start with a lower case letter (i.e. veryLongVariableName)

##Format
- 4 spaces are used as indent
- Left curly brackets are used in the same line as the operation
- Right curly brackets get their own line and are placed with the same indent as the operation they belong to 

Brackets example:
``````````````
if(){  
    if(){
        ...
    }
}
``````````````
## EditorConfig
EditorConfig helps developers define and maintain consistent coding styles between different editors and IDEs. The EditorConfig project consists of a file format for defining coding styles and a collection of text editor plugins that enable editors to read the file format and adhere to defined styles. EditorConfig files are easily readable and they work nicely with version control systems.
-> Config-file can be found in the [root-directory of the repository](https://github.com/hsb-swt2-kb/recipes2pdf/blob/master/.editorconfig). It sould be interpreted by any modern IDE.

## Comments
- Comments need to be in english
- Long or complex portions of code need explaining comments
- What needs a comment? Everything not obvious (Explaining names lessen the comment effort!).   
NO comment needed: getName(), setName(String)  
Comment NEEDED: variable methodXYZ(variable, variable, variable)