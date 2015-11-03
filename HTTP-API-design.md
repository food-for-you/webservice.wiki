##get menu randomly with meal type
Request server to choose a menu randomly from all available menus in database.  

    GET HTTP 1.1 
    GET /menu?meal={meal}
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


