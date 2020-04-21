Feature : Search 

# Design: Front-end

1. When the user logged in to our website, He/she will be redirected to user page (Home page of book review site) which consists of a search bar.
2. In the search bar, user can search for the book with ISBN, tittle and author name.
3. This results in displaying a list of books according to the search.

## Implementation: Server-side

1. When the user enters ISBN/tittle/author of the book in search bar, according to the type of request, a search query will be functioned.
2. whenever a search function in application file has been called, the related data will be fetched from database.
4. Here, the fetched data from the database has to be displayed on the frond end page.
5. This data will be shown under the search bar and when user clicks on the book, he/she will be redirected to book page where user can give review on it.
6. If the user gives wrong ISBN/tittle/author name, there displays a error message "Invalid details" on the same user page.  


### Testing:

Test case-1 : with valid ISBN number

Test case-2 : with valid tittle

Test case-3 : with  valid Author name

Test case-4 : Giving an invalid ISBN/tittle/author name




