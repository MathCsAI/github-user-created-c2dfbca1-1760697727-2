# GitHub User Lookup SPA

This is a single-page web application (SPA) built with vanilla HTML, CSS, and JavaScript. It allows users to search for GitHub profiles by username and displays key information about the user. The application provides real-time status updates using `aria-live` regions for improved accessibility.

## Features

*   **GitHub User Lookup**: Search for any GitHub user by their username.
*   **Dynamic Information Display**: Shows user's avatar, name, login, bio, follower count, following count, public repositories count, join date, and a link to their GitHub profile.
*   **Responsive Design**: Adapts to various screen sizes, from mobile to desktop.
*   **ARIA Live Status Updates**: Provides accessible, real-time feedback on lookup status (loading, success, failure) using an `aria-live="polite"` region.
*   **Error Handling**: Gracefully handles cases like user not found, API rate limits, and network errors.
*   **Loading States**: Visual feedback during API calls (disabled button, loading spinner, status messages).
*   **No Build Tools**: Pure vanilla stack, easy to inspect and deploy.

## Live Demo

(If hosted, provide a link here)

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **CSS3**: Styling and responsive layout.
*   **JavaScript (ES6+)**: Client-side logic for API interaction, DOM manipulation, and event handling.
*   **GitHub API**: Used to fetch user profile data (`https://api.github.com/users/{username}`).

## Setup and Usage

This application is a single-page web application and does not require any server-side setup or build tools.

1.  **Save the files**:
    *   Save the content of `index.html` into a file named `index.html`.
    *   Save the content of `README.md` into a file named `README.md`.
    *   Save the content of `LICENSE` into a file named `LICENSE`.
2.  **Open `index.html`**: Simply open the `index.html` file in your web browser.

### How to Use:

1.  **Enter Username**: In the input field labeled "GitHub Username:", type the username of the GitHub user you wish to find (e.g., `octocat`, `defunkt`, `mojombo`).
2.  **Click Lookup**: Click the "Lookup" button or press `Enter` on your keyboard.
3.  **View Status**: The "Status" area below the input field will update with messages indicating whether the lookup is in progress, successful, or has failed.
4.  **View Profile**: If successful, the user's profile information will be displayed, including their avatar, name, bio, and statistics. A link to their full GitHub profile will also be provided.

## Accessibility (ARIA Live Region)

A crucial aspect of this application is its focus on accessibility. The `<div id="github-status" aria-live="polite" role="status">` element serves as an ARIA live region. This means:

*   **`aria-live="polite"`**: Screen readers will announce changes to the content of this element without interrupting the user's current task. This provides non-intrusive, timely feedback.
*   **`role="status"`**: Further semantically indicates that this region provides advisory information about the status of the application.

This ensures that users relying on screen readers are informed about the progress and outcome of their GitHub user lookup actions.

## Error Handling

The application includes robust client-side error handling for API interactions:

*   **Empty Input**: Alerts the user if the username input is left blank.
*   **User Not Found (404)**: Specifically identifies and reports if a GitHub username does not exist.
*   **API Rate Limit Exceeded (403)**: Informs the user if GitHub's API rate limits are hit, suggesting when to try again.
*   **Other HTTP Errors**: Catches general network or server-side issues with appropriate messages.
*   **Network Errors**: Handles scenarios where the `fetch` request fails due to connectivity issues.

## Project Structure

```
.
├── index.html
├── README.md
└── LICENSE
```

## Contributing

Feel free to fork the repository, make improvements, and submit pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
**Note**: This application makes direct calls to the public GitHub API. Be mindful of GitHub's API rate limits (6