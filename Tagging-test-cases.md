##Get taggings by specific meal type and restaurant


##Save tagging object
1. Save one tagging -> one tagging should be in database
2. Invalid type of tagging -> unable to save
3. Save two taggings -> more than one tagging can be saved

##Delete taggings record by tagging id
1. Deleting a tagging with valid tagging id -> tagging can be deleted and deleted menu should not still in the database
2. Delete tagging with invalid tagging id -> return tagging not found
3. More than one tagging can be deleted - True

##Get specific tagging metadata by tagging id
1. If no tagging exists -> return fail message as tagging not found
2. If tagging exist -> return successful message with the metadata of specific tagging

##Get list of tagging metadata by menu id
1. If no tagging exists -> return empty list
2. If taggings exist -> return a list of tagging that contains given menu

##Get list of tagging metadata by restaurant id
1. If no tagging exists -> return empty list
2. If taggings exist -> return a list of tagging that contains given restaurant

##Get list of tagging metadata by tag id
1. If no tagging exists -> return empty list
2. If taggings exist -> return a list of tagging that contains given tag

##Get list of tagging metadata by client id
1. If no tagging exists -> return empty list
2. If taggings exist -> return a list of tagging that contains given client

##Update specific tagging record 
1. Update the specific with modifying tagging name -> tagging name can be updated successfully
2. Update the specific without any identifier -> Update failed