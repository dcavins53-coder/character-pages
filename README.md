# character-pages
# Project Title

## API
[Rick and Morty API](https://rickandmortyapi.com/documentation/#rest)  
*(Endpoint used: `https://rickandmortyapi.com/api/character`)*

## How paging works
- **What `?page=` does:** The `?page=` query parameter is added to the end of the API URL (`?page=${page}`) to tell the Rick and Morty API which batch of 20 characters to return.
- **What `page` does when someone clicks Next:** Clicking **Next** runs `nextPage()`, which increases `page` by 1 (`page = page + 1`) and calls `loadPage()` to fetch and display the new page of characters.
- **How the code knows there are 42 pages and stops at the ends:** The code reads the total character count from the API response (`data.info.count`), divides it by 20 characters per page, and rounds up using `Math.ceil(data.info.count / 20)` to get `totalPages` (42). It then disables the **Previous** button when `page === 1` (`prevButton.disabled = page === 1`) and disables the **Next** button when `page === totalPages` (`nextButton.disabled = page === totalPages`) so users cannot go past either end.

## Live site
[View the Live Site on GitHub Pages](https://dcavins53-coder.github.io/YOUR-REPO-NAME/)