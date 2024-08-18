Overview

The Home Page of CartoonJoy is designed to offer a welcoming experience to users by showcasing featured cartoons, providing a search functionality, and allowing users to sort the content. It serves as the entry point for users to explore and discover new and popular cartoons.
Features

    Welcome Banner
        Heading: A bold and welcoming heading that introduces users to CartoonJoy.

    Search Functionality
        Search Input: A text input field that allows users to search for cartoons by title or description. The search is dynamic and updates as the user types.

    Sorting Options
        Sort Dropdown: A dropdown menu enabling users to sort the cartoons by their release date. Options include sorting by newest or oldest.

    Featured Cartoons
        Grid Display: Cartoons are displayed in a responsive grid layout. Each cartoon is presented as a card with a poster image, title, and description.
        Clickable Cards: Each cartoon card is clickable, navigating users to the detailed movie page when clicked.

    No Results Found
        Message: Displays a message if no cartoons match the search query or sorting option selected.

Technical Details

    Vue.js & Composition API: Utilized for reactive data handling and component logic.
    TailwindCSS: Used for styling, ensuring a modern and responsive design.
    JavaScript: Employed for managing data fetching, filtering, and sorting.
    Fetch API: Used to retrieve cartoon data from a local JSON file.
    Router: Vue Router is used for navigation to individual movie details.

Code Breakdown

    Script Setup
        Reactive Variables: featuredMovies, searchQuery, and sortOption are defined to manage the state of the page.
        Lifecycle Hook: onMounted is used to fetch movie data when the component mounts.
        Fetch Function: fetchMovies retrieves data from a JSON file and updates featuredMovies.
        Computed Properties:
            filteredMovies: Filters cartoons based on the search query.
            sortedMovies: Sorts the filtered movies by release date based on the selected sort option.
        Navigation: navigateToMovie function redirects users to the movie detail page.

    Template
        Search Section: An input field bound to searchQuery for searching cartoons.
        Sort Section: Dropdown menu bound to sortOption for sorting cartoons.
        Featured Section: Displays the sorted and filtered list of cartoons in a grid layout with interactive movie cards.

    Styles
        Search Input: Styled for focus effects and smooth border color transitions.
        Movie Card: Designed for a hover effect and layout adjustments to ensure a user-friendly interface.
        Poster Image: Ensures proper fit and responsive design for images.

This description provides a comprehensive overview of the Home Page, including its features, technical details, and code structure. Let me know if you need any additional information or adjustments!