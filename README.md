# Cook's Hub

## Introduction

Cook's Hub is a small web application for finding meal ideas from ingredients already available in the kitchen. A user enters an ingredient, and the application uses TheMealDB API to retrieve matching meals. Selecting a result opens a recipe view with its category, preparation instructions, image, and an optional video link.

The project is built with HTML, CSS, and JavaScript. Recipe data is requested from the external API rather than stored in a local recipe database.

## Overview

The main page contains an ingredient search field and a results area. When the search button is selected, `script.js` sends a request to TheMealDB ingredient-filter endpoint. The returned meal records are rendered as cards with a thumbnail, meal name, and a recipe link.

Each result carries the meal ID in the page markup. That ID is used for a second request to TheMealDB's lookup endpoint, which supplies the full recipe details. The details are displayed in an overlay that can be closed without leaving the search page.

## Main Functionality

- Search for meals using an ingredient.
- Display matching meals with their names and images.
- Retrieve full recipe details using the selected meal ID.
- Show the meal category and cooking instructions.
- Open the associated YouTube video when one is available.
- Navigate to the About Us and Create Recipe pages.

## Implementation Notes

- **Frontend:** HTML, CSS, JavaScript
- **Recipe data:** TheMealDB API
- **Icons:** Font Awesome

The Create Recipe page currently contains a form layout for a recipe name, ingredients, and preparation steps. The form does not yet submit or save recipes. The repository also contains a PHP database connection file, but it is not connected to the JavaScript search flow.

## Current Scope

The working recipe search and detail view depend on TheMealDB being reachable. The stylesheet reference in `index.html` should also be checked against the stylesheet filename in the repository before deployment.
