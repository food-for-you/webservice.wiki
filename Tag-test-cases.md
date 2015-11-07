##Save tag object
1. Save one valid tag -> tag can be saved and one tag in database
2. Save invalid type of tag -> unable to save
3. Save two tags -> both two tags can be saved

##Delete tag record by tag id
1. Delete tag with valid tag id -> Tag can be deleted and it should not be still in the database
2. Delete tag with incorrect tag id -> return tag not found
3. Delete tag with no tag exists -> return tag not found
4. More than one tag can be deleted - True

##Get specific tag metadata by tag id
1. If no tag exists, return fail message as tag not found -> True
2. If tags exist, return successful message with the metadata of specific tag -> True

##Get specific tag metadata by tag name
1. If no corresponding tag exists -> fail message as tag not found
2. If tags exist -> return successful message with the metadata of specific tag

##Update specific tag record 
1. Update the specific with modifying tag name -> Tag name can be updated successfully
3. Update the specific without any identifier -> Update failed
