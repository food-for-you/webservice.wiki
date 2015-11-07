##Get random menu by given Tag and Restaurant
1. Tag or Restaurant is not valid -> call `Get random menu from all available menus`
2. Tag or Restaurant is valid but not found in database -> call `Get random menu from all available menus`
3. Tag and Restaurant are valid and found in database, but no available menu found -> call `Get random menu from all available menus`
4. Tag and restaurant are valid and found in database, and menu available  -> Get a menu randomly by the given Tag from provision Restaurant.

##Count number of menu by given Tag and Restaurant
1. Just return the result of what SQL return

##Get random menu from all available menus
1. Get menu with only one menu in DB -> return one menu
2. Get menu without menu in DB -> return null
3. Get menu with more than one menu in DB -> return one menu

##Count menu number of all available menus
1. Insert one menu into database, the total count of menu should equal to 1 -> True
2. No menu in database, the total count of menu should be 0 -> True
3. Insert two menus into database, the total count of menu should equal to 2 - True

##Get random menu from specific restaurant
1. Insert one menu to a specific restaurant, it should return one menu with rid property equals to the rid of the specific restaurant -> True
2. No restaurant exist, return null -> True
3. Restaurant exist but no menu exist, return null -> True

##Count menu number of specific restaurant
1. Count without menu exists -> return 0
2. Count with more than one menu in the database -> return 2

##Save menu object
1. Save one valid menu -> menu can be saved in database
2. Save menu with invalid type -> menu cannot be saved
3. Save two menu -> both menus can be saved

##Delete menu record by menu id
1. Delete menu with valid rid -> the corresponding menu can be deleted and this record is no long in the DB
2. Delete menu with invalid menu id -> return menu not found
3. More than one restaurant can be deleted - True

##Get specific menu metadata
1. Get metadata when no menu exists -> return fail message as menu not found
2. Get metadata when menus exist -> return successful message with the metadata of specific menu

##Update specific menu record 
1. Update the specific with modifying menu name -> Menu name can be updated successfully
2. Update the specific with modifying menu price -> Menu price can be updated successfully
3. Update the specific without any identifier -> Update failed

##Get image of specific menu
1. If the image type of specific menu is png, return image/png -> True
2. If the image type of specific menu is gif, return image/gif -> True
3. If the image type of specific menu is jpg, return image/jpg -> True
4. If the image type of specific menu is unknow, return Application/json -> True
5. If no image exist for the specific menu, return default image -> True