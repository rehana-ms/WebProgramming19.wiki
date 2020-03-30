# Welcome to the WebProgramming19 wiki!

## In extension to existing project following are the two features to be implemented.
1. Search
1. Book Page

### Following is the flow of feature implementations:
**Search:** 
1. Once a user has logged in, they should be taken to a page where they can search for a book. Users should be able to type in the ISBN number of a book, the title of a book, or the author of a book.
* * User will redirected to dynamic page.
* * Input fields for ISBN, TITLE, AUTHOR will be provided for user input.
* * Query including there 3 inputs from user will be considered to retrieve details from database to the user.
2. After performing the search, your website should display a list of possible matching results, or some sort of message if there were no matches. 
* * In this case retrieved list shall match exactly with ISBN, TITLE, AUTHOR data.
* * A template will be created to display a book.
* * Based on the list retrieved from database multiple times template will be made use to display all the books.
3. If the user typed in only part of a title, ISBN, or author name, your search page should find matches for those as well!
* * In this case retrieved list might not match exactly with ISBN, TITLE, AUTHOR data.
* * A template will be made used from previous section to display a book.
* * Based on the list retrieved from database multiple times template will be made use to display all the books.


**Book Page: **
1. When users click on a book from the results of the search page, they should be taken to a book page, with details about the book: its title, author, publication year, ISBN number, and any reviews that users have left for the book on your website.
* * Here based on list of books displayed, when user performs click action on it will be redirected to new page which contains details of that particular book like ISBN, AUTHOR, TITLE.
* * This page is a complete dynamic page.