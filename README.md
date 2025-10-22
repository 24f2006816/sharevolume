# ShareVolume Visualizer

## Project Overview

ShareVolume Visualizer is a simple, single-page web application designed to simulate and visualize daily stock trading volumes between two companies. This tool provides a quick and intuitive way to see how the simulated trading activity of two entities compares over a seven-day period using an interactive bar and line hybrid chart powered by Chart.js and styled with Tailwind CSS.

**Note:** This application generates random, simulated data for demonstration purposes and does not connect to any live stock market APIs.

## Features

*   **Dynamic Data Generation:** Generates new, random trading volume data for two companies over a 7-day period with a click of a button.
*   **Customizable Company Names:** Users can input the names of the companies to be displayed on the chart.
*   **Hybrid Chart Visualization:** Employs a bar chart for Company A's volume and a line chart for Company B's volume, displayed on the same graph for easy comparison.
*   **Responsive Design:** Fully responsive layout using Tailwind CSS, ensuring a great user experience on various devices and screen sizes.
*   **Interactive Chart:** Leverages Chart.js for a professional and interactive data visualization experience, including tooltips and distinct Y-axes for clearer comparison.

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **Tailwind CSS:** For rapid, utility-first styling and responsive design.
*   **Chart.js:** For creating dynamic and interactive data visualizations.
*   **JavaScript:** For handling user input, data generation, and chart updates.

## Setup and Usage

This is a single-file web application, making setup extremely simple.

### Local Setup

1.  **Clone the repository (or save the `index.html` file):**
    If this project were in a GitHub repository, you would clone it:
    ```bash
    git clone <repository-url>
    cd sharevolume-visualizer
    ```
    Otherwise, simply save the `index.html` content provided into a file named `index.html`.

2.  **Open `index.html`:**
    Navigate to the saved `index.html` file in your file explorer and open it with your preferred web browser. The application will load directly.

### How to Use

1.  **Enter Company Names:** In the input fields, you can change the names for "Company A" and "Company B" to your desired company names (e.g., "Apple Inc.", "Microsoft Corp.").
2.  **Generate New Data:** Click the "Generate New Volume Data" button. The application will then generate a new set of random trading volumes for the past seven days and update the chart accordingly.

## Deployment (GitHub Pages)

This application is ideal for deployment on GitHub Pages due to its single-file, static nature.

1.  **Create a GitHub Repository:** If you haven't already, create a new public GitHub repository for your project (e.g., `sharevolume-visualizer`).

2.  **Add `index.html`:** Place the `index.html` file (and optionally this `README.md` and `LICENSE` file) into the root of your repository.

3.  **Push to GitHub:** Push your changes to the `main` or `master` branch of your repository.
    ```bash
    git add .
    git commit -m "Initial commit: ShareVolume Visualizer"
    git push origin main
    ```

4.  **Configure GitHub Pages:**
    *   Go to your repository on GitHub.
    *   Click on **Settings**.
    *   In the left sidebar, click on **Pages**.
    *   Under "Build and deployment" -> "Source", select **Deploy from a branch**.
    *   Under "Branch", select `main` (or `master`) and choose `/ (root)` for the folder.
    *   Click **Save**.

5.  **Access Your Site:** GitHub Pages will build and deploy your site. After a few minutes, your application will be accessible at `https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPOSITORY_NAME>/`.

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.