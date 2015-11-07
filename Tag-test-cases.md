##Save tag object
1. Save one tag, as a result that one tag in database -> True
2. Invalid type of tag, unable to save -> True
3. Save two tags, more than one tag can be saved -> True

##Delete tag record by tag id
1. tag can be deleted with valid tag id, deleted tag should not be still in the database -> True
2. Delete tag with incorrect tag id, return tag not found -> True
3. Delete tag with no tag exist, return tag not found -> True
4. More than one tag can be deleted - True

##Get specific tag metadata
1. If no tag exists, return fail message as tag not found -> True
2. If tag exist, return successful message with the metadata of specific tag -> True

##Update specific tag record 
1. Update the specific with modifying tag name -> Tag name can be updated successfully
2. Update the specific with modifying tag price -> Tag price can be updated successfully
3. Update the specific without any identifier -> Update failed
