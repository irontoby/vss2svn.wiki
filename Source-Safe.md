**__NOTE__: This wiki page was converted from the [Google Code Repo Wiki]
(https://code.google.com/p/vss2svn/wiki/Welcome). Some formatting may not
have survived, and some links may be broken. See <a href="/irontoby/vss2svn/">
the README page</a> for more info.**

[Microsoft Visual SourceSafe](http://msdn.microsoft.com/vstudio/Previous/ssafe/default.aspx) is a version control management system that runs on the [Windows](http://www.microsoft.com/windows/default.mspx) platform, and apparently it [runs under Wine on Linux](http://www.kegel.com/linux/vss-howto.html) also.

There's an article about [SourceSafe on Wikipedia](http://en.wikipedia.org/wiki/Visual_SourceSafe).  It's not as [critical of the flaws of VSS](http://www.developsense.com/testing/VSSDefects.html) as [most web articles on VSS](http://www.highprogrammer.com/alan/windev/sourcesafe.html) are on the web.

Microsoft itself has an article describing lots of the details that describe the design of the database:  [details](http://msdn.microsoft.com/library/default.asp?url=/library/en-us/dnvss/html/vssbest.asp). Esp. the chapter about the "How Visual SourceSafe Tracks Files" is interesting to read, if you plan to understand how the conversion process of vss2svn will work.

There are also other [SourceSafe compatible tools](http://www.sourcegear.com/sos/index.html) that run on Unix, Linux, Solaris, and Mac.