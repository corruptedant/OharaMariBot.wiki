This page is made quickly in order to express the massive security hole behind the commands in Tag.js

The tag system created here is more of a copy from a bot named Yuudachi Kai. It allows one to store data within a name and called for future references. It also stores information of the creator's ID, uses, and ranks in terms of uses. My versionf of Tag.js will eventually include those, and also a date creation. 

Tag.js has the follow commands.
create()
delete()
edit()
info()

create() will take the third word of the whole line(if ?tag create wao bca, then wao will be chosen) as the name of the file, and anything after that word will become the description. A implementation that allows names with space will be implemented(?tag create "wao bca" look it's working, for example). The tag is stored as a .txt format, which means people cannot add format to the file and thus create even more security flaws.



---
Flaws with the way how the system works
---
By creating a independent file, one may be able to insert codes into the file. With the way how the data is stored, majority of the text file can be codes. 

The use of file name as a way to store the title of the tag also means it's not possible to use symbols or special characters as said characters are restricted in windows.(It's easy to program it because I just need to read the file that has the name, without needing a 'database'.

