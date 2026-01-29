# Network Visualization with D3.js

This project works as a visualization tool for network topology using the D3.js library. It renders a series of concentric circles representing different network layers or entities, along with interactive user icons.

## Features

-   **Interactive Network Rings**: Visualizes network entities (e.g., Akamai, Eqiunax, Gloo Edge) as concentric circles.
    -   **Hover Effect**: hovering over a ring highlights it by filling it with color and making the stroke solid. It also displays the name of the entity.
-   **User Icons**: Displays a set of user icons randomly positioned in a specific area.
    -   **Hover Effect**: Hovering over a user icon enlarges it.
-   **Animation**: Includes rotation animations for specific network items.

## Usage

To view the visualization:

1.  Clone or download this repository.
2.  Open the `index.html` file in your web browser.

## Technologies Used

-   **HTML5**: Structure of the page.
-   **CSS**: Styling (currently empty, but linked).
-   **JavaScript (D3.js)**: Used for data binding, DOM manipulation, and creating the SVG visualization.
    -   D3.js is loaded via CDN (v7.8.5).

## File Structure

-   `index.html`: The main entry point.
-   `js/main.js`: Contains the logic for the D3.js visualization.
-   `css/style.css`: Stylesheet (currently empty).
