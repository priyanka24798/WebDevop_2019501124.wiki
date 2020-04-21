# **Front-End :**

On the Book-Page, after displaying the ISBN,title,Author,No.of reviews and average rating. The review table will appear, below the review table, the rating dialogue box will appear "CHOOSE YOUR RATING" and the rating will marked from 1 to 5. The user can write the review if he wants to and submit the review. Right after submitting the review, a page will appear displaying that "Your review was successfully submitted" and the return to home-page button will be shown on the page. The user cannot write multiple reviews for a single book.

# **Server-Side Implementation :**

* When the user search for a book using ISBN, title or author-name, the database will be called.
* The data for that book and the reviews will be displayed on the page.
* The user can only enter a review once for a book.
* The user after submitting the review, he can opt for logout or home-page.
* If he opts for home-page, he can search for other books.
* If the user gives invalid details of ISBN, title or author-name; we will display a message "Invalid Entry". So that, the user can enter the valid details.

# **Data-Model :**

Data models are implemented, where the user is trying to retrieve the data from the database where the tables are created.