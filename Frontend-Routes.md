# User-facing routes

### **Sign up page**
 * /signup

### /

The home page displays 10 most recently posted albums and/or pictures; also, the 
10 most popular albums and/or pictures.

  * /
  * #### Public Albums
  * When a user clicks on a specific album on the homepage, it'll also display the 
  comments, and stars of the album.
     * /albums/:id(\\d+)
  * #### Public Photos
  * When a user clicks on a specific photo on the homepage, it'll also display the 
  comments, and stars of the album.
     * /photos/:id(\\d+)



### /users/:id(\\d+)

Displays the account of the of the user with tab bars that redirect the user to their personal photos or albums collections and also a list of their most recent and popular photos or albums.
  * #### Photos 
  * It'll also display buttons to edit or delete pictures. 
      * /photos/:id(\\d+)
  * #### Albums 
  * It'll also display buttons to edit or delete the pictures. 
      * /albums/:id(\\d+)




