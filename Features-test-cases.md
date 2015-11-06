##Get random menu from all available menus
1. Input one menu into database, return one menu  -> True
2. No menu in database, return null -> True
3. Input two menus into database, return one menu -> True

##Count menu number of all available menus
1. Insert one menu into database, the total count of menu should equal to 1 -> True
2. No menu in database, the total count of menu should be 0 -> True
3. Insert two menus into database, the total count of menu should equal to 2 - True

##Get random restaurant from all available restaurants
1. Insert one restaurant into database, return one restaurant  -> True
2. No menu in database, return null -> True
3. Insert two restaurant into database, return one restaurant -> True

##Get random menu from specific restaurant
1. Insert one menu to a specific restaurant, it should return one menu with rid property equals to the rid of the specific restaurant -> True
2. No restaurant exist, return null -> True
3. Restaurant exist but no menu exist, return null -> True

##Count menu number of specific restaurant
1. No restaurant exist, return 0 -> True
2. Restaurant exist but no menu exist, return 0 -> True
3. Restaurant exist with 2 menus, return number 2 -> True

##Save menu object
1. Save one menu, one menu in database -> True
2. Invalid type of menu, unable to save -> True
3. Save two menus, more than one menu can be saved -> True

##Delete menu record by menu id
1. Menu can be deleted with valid menu id, deleted menu should not still in the database -> True
2. Delete menu with invalid menu id (including incorrect menu id and no menu exist), return menu not found -> True
3. More than one menu can be deleted - True

##Get specific menu metadata
1. If no menu exists, return fail message as menu not found -> True
2. If menu exist, return successful message with the metadata of specific menu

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