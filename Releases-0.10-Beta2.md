**__NOTE__: This wiki page was converted from the [Google Code Repo Wiki]
(https://code.google.com/p/vss2svn/wiki/Welcome). Some formatting may not
have survived, and some links may be broken. See <a href="/irontoby/vss2svn/">
the README page</a> for more info.**

# 0.10 Beta 2

Released April 28, 2006

This is the first "official" version of the script after a complete rewrite to use the new "ssphys" backend.

## Download

If you don't want to install Perl (or the modules required to run the script), you can download a "compiled" version of the script. This is a statically-linked .exe which contains a copy of the Perl interpreter and all modules necessary. Just download and run.

~~[Download 0.10 Beta 2](/download/vss2svn/vss2svn-0.10.0.beta2.zip)~~ no longer available in binary download; see [0.11.0 Alpha 1](wiki:Releases/0.11.0Alpha1).

## Source Code

You can check out the source code for 0.10 Beta 2 from [the vss2svn Subversion repository](http://svn.pumacode.org/repos/vss2svn/tags/0.10.0-b2/).

## Known Issues

 - On Windows, you need write access to the root directory of your windows filesystem. The ssphys command will create temporary files and these files are stored in the root directory. (see #30)