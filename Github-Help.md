# Here is the Pecan Project's tutorial on using github:

https://pecan.gitbooks.io/pecan-documentation/content/developers_guide/Using-Git.html

------------------------

When writing .csv files from R, adding the following command will help track changes in Git: eol="\r\n"

example: `write.csv(paleon.order[1:10,], "TEST.csv", row.names=F, eol="\r\n")`

# Git commands: Basic for command line people
Once you have the git repo (aka folder) established ... here's what you do:

1. get into the radcliffe folder (in Terminal)

2. **git pull **

3. do whatever you want (expect renaming or moving tracked files!)

4. **git status**

5. **git add** what you need to add (e.g., folders, files, etc. ). Note you should **git add** whatever files you have changed and new files you made. You may add multiple files ... such as:

git add file1.txt

git add file2.txt

6. **git commit** now commit everything you added, a text editor will pop up for you to write your commit in. Once written you can save and close (no need to name the file or such).

7. **git push** send your commit to the server. To be safe I always write the full path: **git push git@github.com:AileneKane/radcliffe**

Remember: **git status**



