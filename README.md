# Books to Scrape API

I built this project to access the [Books to Scrape](https://books.toscrape.com/) catalogue through a REST API. The site provides HTML pages, so I used Jsoup to extract each book’s title, price, availability and rating.

## Run locally

The project uses Java 21, Spring Boot and Maven. From the project directory, run the Maven wrapper with `mvnw.cmd spring-boot:run` on Windows or `sh mvnw spring-boot:run` on macOS and Linux.

Open [localhost:8080/hello](http://localhost:8080/hello) to check that the server is running. Book requests need an internet connection.

## API endpoints

| GET request | Result |
| --- | --- |
| `/hello` | Check that the API is running |
| `/api/books?page=2` | Get the second page of books, up to 20 per page |
| `/api/books/1` | Get the first book in the catalogue |
| `/api/search?title=light` | Find titles containing “light”, ignoring case |

For example, try `curl "http://localhost:8080/api/books/1"` or run [test-api.bat](test-api.bat) on Windows to try several requests, including an invalid ID.

## How it works

[BookCatalogScraper](src/main/java/com/example/book_api/BookCatalogScraper.java) collects the book links and caches the list in memory. Each ID refers to a book’s position in that list, so IDs can change if the catalogue is reordered.

[BookScraper](src/main/java/com/example/book_api/BookScraper.java) reads the details from each book page. Title searches scan the catalogue pages and can take longer than a single book lookup.
