# Task

The task is to build a well-documented web application using the [Next.js App Router](https://nextjs.org/docs/app) that utlizes the [Google Books API](https://developers.google.com/books/docs/overview) to search for books.

Required features should include:
- **Search Functionality** to allow users to search for relevant books using keywords
- **Search Results** listed in a clear and concise manner
- **Detailed Book Page** to display more informative details of a book such as title, author(s), description and cover
- **Clean, Responsive User Interface** that is user-friendly which works seamlessly across different screen sizes

# Analyzing the Problem

The task requires solely the development of a frontend application that fetches data from the [Google Books API](https://developers.google.com/books/docs/overview). Specifically, the scope is to build an interface for users to search and browse for relevant books, and to view their details. 

## Endpoints

The main volume search endpoint is the main endpoint that will be used in this application to fetch book data.

```
GET https://www.googleapis.com/books/v1/volumes?q=search+terms
```

To retrieve a specific volume, we can send a `GET` request to the following endpoint:

```
GET https://www.googleapis.com/books/v1/volumes/{volumeId}
```

## Authorization

In the [API guide](https://developers.google.com/books/docs/v1/using), it is mentioned that certain endpoints require authorization by an authenticated user if it involves non-public user data. The current scope of this task does not require the use of such endpoints, and as such, no authorization or API key setup is required.

Note that while the examples in the API guide append API keys to the URL requests, they are unnecessary and the non-public data that we need can be fetched without them.