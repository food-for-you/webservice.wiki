##Get random restaurant from all available restaurants
1. Get restaurant when more than one restaurants exist in the database -> return one restaurant
2. Get restaurant with no restaurant exists in the database -> return null
3. Get restaurant when only one restaurant exist in the database -> return one restaurant

##Count number of restaurant from all available restaurants
1. Count without restaurant exists -> return 0
2. Count with more than one restaurants in the database -> return 2

##Save restaurant object
1. Save one valid restaurant -> restaurant can be saved in database
2. Save restaurant with invalid type -> restaurant cannot be saved
3. Save two restaurants -> both restaurants can be saved

##Delete restaurant record by restaurant id
1. Delete restaurant with valid rid -> the corresponding restaurant can be deleted and this record is no long in the DB
2. Delete restaurant with invalid restaurant id -> return restaurant not found
3. More than one restaurant can be deleted - True

##Get specific restaurant metadata
1. Get metadata when no restaurant exists -> return fail message as restaurant not found
2. Get metadata when restaurants exist -> return successful message with the metadata of specific restaurant

##Update specific restaurant record 
1. Update the specific with modifying restaurant name -> restaurant name can be updated successfully
2. Update the specific with modifying restaurant address -> restaurant address can be updated successfully
3. Update the specific with modifying restaurant phone -> restaurant phone can be updated successfully
4. Update the specific with modifying restaurant postalcode -> restaurant postalcode can be updated successfully
5. Update the specific without any identifier -> Update failed

##Get image of specific restaurant

1. If the image type of specific restaurant is png, return image/png -> True
2. If the image type of specific restaurant is gif, return image/gif -> True
3. If the image type of specific restaurant is jpg, return image/jpg -> True
4. If the image type of specific restaurant is unknow, return Application/json -> True
5. If no image exist for the specific restaurant , return default image -> True