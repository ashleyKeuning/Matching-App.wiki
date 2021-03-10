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