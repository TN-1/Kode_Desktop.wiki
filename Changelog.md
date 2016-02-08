Its not what you think.... This isnt a changelog, Just a place for me to keep track of the changes of the current version as I work :)  
  
Tabs  
* File>New will open a new tab IF current tab buffer != null
* File>Save all will save all tabs WITH a populated file_name[i], else will being save-as action. If ismodified[i] == false no action is taken  
* Edited tabs have * which is removed on save  
* X Closes(Duh?)  
  
Fixed issue #1 through use of try-catch.  
Changed undo/redo behaviour: Buffer now 10char long with (hopefully) u/limited actions  
Added report bug and kOS docu to help  
Fixed nullreferenceexception when adding tab when tabcontrol index == 0;  
Find the easter egg ;)  
Added graphical toolbar  
Export code in markup