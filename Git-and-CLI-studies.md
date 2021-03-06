## Git study (What is git?)

Git thinks of its data more like a series of snapshots of a miniature filesystem. With Git, every time you commit, or save the state of your project, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot. To be efficient, if files have not changed, Git doesn’t store the file again, just a link to the previous identical file it has already stored. Git thinks about its data more like a stream of snapshots. Git reconsider almost every aspect of version control that most other systems copied from the previous generation

Most operations in Git need only local files and resources to operate. to browse the history of the project, Git doesn’t need to go out to the server to get the history and display it for you — it simply reads it directly from your local database. This means you see the project history almost instantly.
his also means that there is very little you can’t do if you’re offline or off VPN. If you get on an airplane or a train and want to do a little work, you can commit happily (to your local copy, remember?) until you get to a network connection to upload.  

You can’t lose information in transit or get file corruption without Git being able to detect it. 

When you do actions in Git, nearly all of them only add data to the Git database. It is hard to get the system to do anything that is not undoable or to make it erase data in any way. 

Git has three main states that your files can reside in: modified, staged, and committed:
Modified means that you have changed the file but have not committed it to your database yet.
Staged means that you have marked a modified file in its current version to go into your next commit snapshot.
Committed means that the data is safely stored in your local database.

The working tree is a single checkout of one version of the project. These files are pulled out of the compressed database in the Git directory and placed on disk for you to use or modify. (Aanpassen)
The staging area is a file, generally contained in your Git directory, that stores information about what will go into your next commit. Its technical name in Git parlance is the “index”, but the phrase “staging area” works just as well.
The Git directory is where Git stores the metadata and object database for your project. This is the most important part of Git, and it is what is copied when you clone a repository from another computer.

The basic Git workflow goes something like this:
You modify files in your working tree.
You selectively stage just those changes you want to be part of your next commit, which adds only those changes to the staging area.
You do a commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.

If a particular version of a file is in the Git directory, it’s considered committed. 
If it has been modified and was added to the staging area, it is staged. 
if it was changed since it was checked out but has not been staged, it is modified.

## CLI notes 

make a directory named `run`.
Mkdir run

Type your GitHub username.
ashleyKeuning 

print `hello world`.
echo "Hello World!”

"Type the code needed to print out the current working directory: “
Pwd
 
 "Type the code needed to print all files where we are: "
Ls 

"Type the code needed to add a file \`index.txt\`: "
touch “indexfile"

"Type the code needed to add a directory \`doc\`: "
Mkdir doc 

"Type the code needed to enter \`doc\`: "
Cd

"Type the code needed to exit \`doc\`: "
Cd ..

"Type the code needed to remove one of the files until everything is gone: "
rm -r "filename"

"Could you add the text 'Alpha' to a file \`foo.txt\` using the \`>\` operator?"
"Type the code needed to echo 'Alpha' into \`foo.txt\`: "
echo "Alpha" > foo.txt

"Type code needed to $(bold "print") out \`foo.txt\`:
cat print “foo.txt"

"Now, rename \`foo.txt\` to \`bar.txt\` (aka $(bold "move"))?"
"Type the code needed to $(bold "move") \`foo.txt\` to \`bar.txt\`: "
mv filename > filename
Mv foo.txt > bar.txt

"Type the code needed to $(bold "copy") \`bar.txt\` to \`baz.txt\`: "
Cp "Bravo" > baz.txt

"For the final question, could you append 'Bravo' to \`baz.txt\`?"
"Type the code needed to $(bold "append") 'Bravo' to \`baz.txt\`: "
echo "Bravo" > baz.txt