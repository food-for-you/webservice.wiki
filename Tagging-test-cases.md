##Get taggings by specific meal type and restaurant


##Save tagging object
1. Save one tagging -> one tagging should be in database
2. Invalid type of tagging -> unable to save
3. Save two taggings -> more than one tagging can be saved

##Delete taggings record by tagging id
1. Deleting a tagging with valid tagging id -> tagging can be deleted and deleted menu should not still in the database
2. Delete tagging with invalid tagging id -> return tagging not found
3. More than one tagging can be deleted - True

##Get specific tagging metadata
1. If no tagging exists -> return fail message as tagging not found
2. If taggings exist -> return successful message with the metadata of specific tagging

##Update specific tagging record 
1. Update the specific with modifying tagging name -> tagging name can be updated successfully
2. Update the specific without any identifier -> Update failed