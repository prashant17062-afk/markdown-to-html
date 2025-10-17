# Markdown to HTML Converter

A simple, single-file web application that dynamically converts a Markdown file (`input.md`) into rich HTML content using Marked.js and styles it beautifully with Tailwind CSS.

## Features

*   **Markdown to HTML Conversion**: Utilizes the powerful Marked.js library to parse Markdown syntax into standard HTML.
*   **Responsive Design**: Built with Tailwind CSS, ensuring a clean and responsive layout that looks great on any device.
*   **Automatic Content Loading**: Fetches `input.md` directly from the same directory and renders its content upon page load.
*   **Self-Contained**: All necessary CSS and JavaScript libraries are loaded via CDNs, making it easy to deploy and use without a build step.
*   **Error Handling**: Provides a user-friendly message if `input.md` cannot be found or loaded.

## How to Use

1.  **Save Files**: Ensure `index.html` and `input.md` are in the same directory.
2.  **Open in Browser**: Simply open `index.html` in your web browser. The content of `input.md` will be automatically rendered as HTML.
3.  **Edit `input.md`**: Modify the `input.md` file with your desired Markdown content. Save changes and refresh `index.html` in your browser to see the updated rendering.

## Technologies Used

*   **HTML5**: For the core structure of the web page.
*   **Tailwind CSS**: A utility-first CSS framework for rapid UI development and responsive design. The `@tailwindcss/typography` plugin is used for styling the rendered Markdown content.
*   **JavaScript (ES6+)**: To fetch the Markdown file and control the rendering process.
*   **Marked.js**: A full-featured Markdown parser and compiler written in JavaScript.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.