This page is made quickly in order to express the massive security hole behind the commands in Tag.js

The tag system created here is more of a copy from a bot named Yuudachi Kai. It allows one to store data within a name and called for future references. It also stores information of the creator's ID, uses, and ranks in terms of uses. My versionf of Tag.js will eventually include those, and also a date creation. 

Tag.js has the follow commands.
create()
delete()
edit()
info()

create() will take the third word of the whole line(if ?tag create wao bca, then wao will be chosen) as the name of the file, and anything after that word will become the description. A implementation that allows names with space will be implemented(?tag create "wao bca" look it's working, for example). The tag is stored as a .txt format, which means people cannot add format to the file and thus create even more security flaws.

