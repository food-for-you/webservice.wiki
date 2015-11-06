##get menu randomly with meal type
Request server to choose a menu metadata randomly from all available menus in database.  

    GET HTTP 1.1 
    /menu?meal={meal}
    header: accept: application/json

    meal: breakfast; lunch; dinner ; &other

##get specific menu
Request to get a specific menu by `mid` from database.  

    GET HTTP 1.1
    /menu/{mid}
    header: accept: application/json

##get image for menu
Request to get a specific image of an menu by `mid` from server.

    GET HTTP 1.1
    /menu/{mid}/image
    header: accept: image/jpeg, image/png, image/gif, application/json


----------------

##get restaurant randomly
Request server to choose a restaurant metadata randomly from all available restaurant in database.  

    GET HTTP 1.1 
    /restaurant
    header: accept: application/json

##get specific restaurant
Request to get a specific restaurant by `rid` from database.  

    GET HTTP 1.1
    /restaurant/{rid}
    header: accept: application/json

##get image for specific restaurant
Request to get a specific image of an restaurant by `rid` from server.

    GET HTTP 1.1
    /restaurant/{rid}/image
    header: accept: image/jpeg, image/png, image/gif, application/json

