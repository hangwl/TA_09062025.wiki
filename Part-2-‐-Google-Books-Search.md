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

# Development Discoveries

Through the process of developing the application, several observations regarding the use of the search related endpoints were made.

- It is possible to apply Google's search operators within search queries. For example, the `OR` operator can be used to search for books that contain either of the search terms. This implies that the available search operators are not limited to the ones listed in the [API guide](https://developers.google.com/books/docs/v1/using#api_params).
- The number of search results from general search queries that shows that 1000000 results have been found is not accurate.
- Several search request parameters such as `langRestrict` and `orderBy` are not working.
- The response schema from the general search endpoint and the volume specific endpoint is different. This means that we will have to define a different interfaces to handle the different data schema for each endpoint.

# Designing a Clean and Responsive User Interface

To build a clean looking Next.js application, we can make use of the [Next.js installation via the Shadcn CLI](https://ui.shadcn.com/docs/installation/next) to bootstrap a project with preset [TailwindCSS](https://tailwindcss.com/) themes.

```
pnpm dlx shadcn@latest init
```

As opposed to traditional component libraries, Shadcn UI components are designed for flexibility and customization. This means that we can use the components as-is, or modify them to better suit our needs.

We only need to install the components that we need, keeping the project lightweight and efficient.

## Screen Breakpoints

The application is designed to handle two layout variations determined by the screen size.

The general breakpoint is `md` which is for medium screens and above. 

- In the search page, small screens list books in a single vertical column, while medium and above screens list books across 2 columns.
- In the detailed book page, small screens will observe sections arranged in a single vertical stack, while larger screens arrange sections in asymmetric 2 column grids.

## Responsiveness Optimizations

To improve user experience, the application implements the following responsiveness optimizations.

### Pre-Fetching Search Pages

To improve user experience, the next page of the current search index is pre-fetched.

### Caching Search Results

To improve user experience, fetch requests for search results and detailed book pages are cached on the client-side for 1 hour.

## Error Routing

For a cleaner application, custom error and not-found pages are implemented in the application.

# Extendability Considerations

This project may be extended in the future to include other user authenticated features such as allowing users to manage their own bookshelves. If the application is to be deployed, understanding of the [OAuth 2.0 protocol](https://developers.google.com/identity/protocols/oauth2) will be essential.

[NextAuth.js](https://next-auth.js.org/) is a popular authentication library for Next.js applications that developers can consider to implement a user login system.

# Further Details

For further details on the available features of the application, please refer to the following [README](https://github.com/hangwl/TA_09062025/tree/main/P2/app).