##Get random restaurant from all available restaurants
1. Insert one restaurant into database, return one restaurant  -> True
2. No menu in database, return null -> True
3. Insert two restaurant into database, return one restaurant -> True

##Count number of restaurant from all available restaurants
1. No restaurant exist, return 0 -> True
2. Two Restaurant exist, return number 2 -> True

##Save restaurant object
1. Save one valid restaurant, then one restaurant in database -> True
2. Invalid type of restaurant, unable to save -> True
3. Save two restaurants, more than one restaurant can be saved -> True

##Delete restaurant record by restaurant id
1. Restaurant can be deleted with valid restaurant id, deleted restaurant should not still in the database -> True
2. Delete restaurant with invalid restaurant id (including incorrect restaurant id and no restaurant exist), return restaurant not found -> True
3. More than one restaurant can be deleted - True

##Get specific restaurant metadata
1. If no restaurant exists, return fail message as restaurant not found -> True
2. If restaurants exist, return successful message with the metadata of specific restaurant -> True

##Update specific restaurant record 
1. Update the specific with modifying restaurant name -> restaurant name can be updated successfully
2. Update the specific with modifying restaurant price -> restaurant price can be updated successfully
3. Update the specific without any identifier -> Update failed