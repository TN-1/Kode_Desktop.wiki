KSProj is the Kode Project Metadata file akin to .suo and .vsproj of Visual Studio projects.
.ksproj files are xml V1 based files with UTF-8 encoding.
Basic layout is as follows:  
  
    <ksproj>
        <metadata>
          <projname></projname> //Project Name
          <rootdir></rootdir> //Location of this file and the root dir of the project
          <formatversion></formatversion> //The version of this definition the file conforms too
          <kodeversion></kodeversion> //The version of Kode used to generate the file
          <minimumversion></minimumversion> //The minimum version of Kode that can parse this definition
        </metadata>
        <settings>
          <selectedindex></selectedindex> //The selected tabcontrol index
          <selectedinstall></selectedinstall> //The KSP install this project uses
        </settings>
        <tabs>
          <tab>
            <index></index> //Tab index
            <title></title> //Tab title
            <text></text> //Tab text
            <file_name></file_name> //Tab file_name[i]
          </tab>
        </tabs>
        <libraries>
          <lib></lib> //List of libraries included in this project(For error checking)
        </libraries>
      </projname>
    </ksproj>  
  
