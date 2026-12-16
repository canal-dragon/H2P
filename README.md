# H2P
Create a pptx presentation file of hymns for presentation at a church service.

H2p is written in Python 3. It uses the python-pptx module from Github and pyside6. 

Important files required by H2P are kept in the H2P-private-data sub-directory.
A pdf file H2P-help-Text.pdf contains more information about the program.
H2P uses 4 base pptx files, kept in the private data directory, to modify by 
injecting the required hymns.

The hymns are stored as text files in the 'hymns' sub-directory. Sub-directories of
the hymns directory can be used to organise many hundreds of hymns. 
There is some very simple mark up in the text files to format how the hymn will appear 
on the slides of the presentation.
I have the whole of the British Methodist Hymn book 'Singing the Faith' in my hymns directory but 
for Git-hub, for copyright compliance, I have just given three out-of-copyright hymns 
as examples. I can share with other churches using STF and having a CCLI Licence on request.
(Chris.Jones.Europe@gmail.com)

H2P uses two alternative fonts, one sans serif, the other serif. These should be 
installed both on the computer on which the presentation is prepared and on the one from 
which it is projected. The fonts are both licensed under the SIL open font licence.
The font files are in this repository for convenience. In addition there is a copy
of the Andika regular sans serif font in the private data directory that is used for the interface.

File in the H2P-private-data directory should not be altered or deleted. H2P needs to access them.

Copyright exists on written works from the time of authorship to 70 years
after the authors death. Churches using H2P should own hymn books with the hymns 
they are using along with a CCLI Licence that extends the right to project copyrighted 
hymns for the purpose of a church service. 

The CCLI licence number is managed inside H2P and shown along with the author attribution
at the bottom of copyrighted hymns. 

There are 3 simple steps (1) Choose up to 7 hymns in the main panel,
(2) Choose dark or light background, serif or sans serif.
(3) Press 'make presentation' .. and a file called hymn-words.pptx will appear on the 
desktop. 

H2P uses python-pptx (https://github.com/scanny/python-pptx) -- excellent, thank you, and pyside6 for the interface.
