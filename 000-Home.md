# Welcome to the JCR6_C wiki!

## What is JCR6?

The sixth (from scratch set up) version of the JCR6 system.
JCR stands for "Jeroen's Collected Resource" and it's a packed file format packing files together for game resources. You may think of it as a kind of ZIP file, since packing files together in one file losslessly compressing them is one of the core features of both formats. ZIP however is more set up for archiving/backuping purposes, where JCR6 has a full focus on providing data to game projects.

## In what perspective is JCR6 so different from ZIP, RAR, ARJ, 7Z, TAR, etc?

JCR6 is first of all a modular set up file system. Created to handle any kind of compression method as long as proper drivers are present. This set up also enables you to set up your own secret ways for compression in order to keep the content of a JCR6 file to a specific project alone without having to resort to encryption, or to experiment with new compression methods no other archiving tool yet covers.

JCR6 is also completely patchable. Remember how you can play DOOM without having to modify the original game just by typing "DOOM -file mydoom.wad", in which mydoom.wad only contained the data you needed to modify and that the DOOM engine could just fine all data you didn't change in the original DOOM.WAD file? Well, it works just like that, however thanks to the support of compression, and longer filenames and a few other things, JCR6 is by far more sophisticated. Of course, RAM was not a real issue when JCR6 was set up, and when the WAD system was set up, I guess it was different.

A JCR6 file can also patch itself. Star Story and The Fairy Tale REVAMPED took advantage of that feature, as JCR6 will automatically add the JCR files containing the music if they were available. I made the NoAudio version for those who don't like long downloads. All I had to do was leaving the audio containing JCR files out and JCR6 would automatically patch them if found. Not a single line of extra code was needed from the game code for that.

As JCR6 has a kind of modular set up adding new functionality that is not available yet is possible. Stuff that came to mind are solid archiving and symlinks. Stuff not supported yet, but it shouldn't be so hard to implement if needed. 

JCR6 also features an aliasing system allowing to files to point to the same data inside the JCR6 file. My games used this a lot.

## About this wiki

Now in this repository and this wiki I won't go into the deep about the exact workings of JCR6 as a file format. C is NOT my prime language for the JCR6 project right now (which is currently Go). All this library has to do is to make JCR6 available in C (and C++ if you like), and in this wiki I'll only explain which macros/variables/functions will be added to C by including the .h files (which (duh) only work if you link the compiled code generated from the .c files with the same name into your project).

