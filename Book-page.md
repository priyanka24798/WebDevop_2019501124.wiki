Feature: Book Page

# **Design: Front End**

Once the user searched for a particular book in the search bar, It will show different results based on the search name. So whenever the user clicked on particular book it should be redirected to a book page where it should show all the details of that particular book such as book title, author name, year of publication, isbn number. 

I would like to show all the details in a tabular format. It should also contain other column where all the reviews of that particular book should be displayed.

 **Templates:**   bookpage.html (front-end html)

 **css:**    bookpage.css (styling sheet for that bookpage)

# **Server-side Design**

Coming to the server side we need to create a new route /bookpage in application.py  where the page should be redirected to this particular route as soon as we clicked on the particular book from the search  results. 

whenever the request is received it should check whether the book is present in the database or not. If it is present in the database all the details of the book such as **isbn,title,author,Year of publication** should be retrieved from the database and the whole data should be passed on to the bookpage template. The bookpage template receives the data and display it on the webpage. This template can be styled by using .css files.

GET request method is used in order to send some GET parameters through the requested URL. POST request method is used to send some data to the server. It sends a POST request to the specified url.


# **Data Model**

An Object Relational Model are to be created and used where it should support the objects,classes just like Object Oriented models and it should support tabular structures, datatypes etc;

