*Steps for doing an import*
1. Run the script, get a pmb marc xml file output. If you're doing things properly you'd inspect the file to make sure things look alright, but I'm way past done with proper!

1. Login to PMB (alternativelibraries.org/pmb), go to the Administration tab at the top, choose the Conversions/Export option from the left hand menu, and then choose the "Conversion of external files" option in the top menu.

1. Choose the xml exported by the script as your File to convert, choose "pmb-XML MARC -> MARC ISO2709" at your Type of conversion, leave the encoding detection on automatic, then click Start conversion.

1. Wait while the conversion runs (I just did 1208 records and it took a minute or two).

1. Assuming there are no errors produced, choose "Start importing items from this file", leave the import function set to the default defined in the parameters, and then click Complete conversion stage.

1. On the importing items page, the only things to change from the defaults are the location for the items, and to change the Material Types, Statistical codes, and Sections to be Owner's code. Then click Next.

1. Wait while the import runs. This one takes longer. 1208 records in around 8 minutes. Errors here are expected. For records without ISBNs, records that already exist in other libraries, or items that have already been imported (earlier test imports for the library that is now being imported for real).

The import is complete! You can go to the cataloging tab and choose Recent records to see books that got imported.

Now the final step is to run an SQL query on the PMB database to manually copy the id for the shelf/section of all the items from the notes column to the section column. This value wasn't properly handled through the automated import for some reason and this was the workaround.

*How to the notes -> sections SQL query workaround*
1. login the amuse account at bureau.koumbit.net

1. click on PhpMyAdmin on the left hand menu, click the _pmb database on the left hand side, click the Structure tab and choose the exemplaires table, then click the SQL tab on the top.

[Optional step 2.5: before clicking the SQL tab, click the Search tab and enter the id of the library you imported into expl_location. This is item info on all the books that were just imported. You can verify that expl_section is all 33, the id for "unknown" which is the problem with the import that we're fixing, and that the expl_note is various correct section ids]

1. Paste the following query into the main box:
UPDATE `exemplaires` SET `expl_section`=`expl_note`; and click Go!

And now the import is really done! Eventually we could do a cleanup of the expl_note column, but I'm going to leave it for now because we may want to copy from it for other library imports and having it be blank would break everything badly!

In fact, it would probably be a good idea at this point to have a last step...
1. Go to alternativelibraries.org and click on your new library, and on an old one, and confirm that the sections are there and that there are books in them!