# Article Summarizer

An open-source article summarizer that simplifies reading by transforming lengthy articles into clear and concise summaries.

## Features

  * Summarizes articles from a given URL using the `article-extractor-and-summarizer.p.rapidapi.com` API.
  * Maintains a history of previously summarized articles in local storage.
  * Allows users to easily re-access and view past summaries.

## Technologies Used

  * **Frontend:** React
  * **Styling:** Tailwind CSS
  * **Bundler:** Vite
  * **API:** OpenAI GPT-4 through a RapidAPI endpoint

## Installation and Setup

1.  **Clone the repository:**

    ```
    git clone https://github.com/sakshamk022/article-summarizer.git
    cd article-summarizer
    ```

2.  **Install dependencies:**

    ```
    npm install
    ```

3.  **Set up environment variables:**

      * Create a `.env` file in the root directory.
      * Add your RapidAPI key for the Article Extractor and Summarizer API to the file:

    <!-- end list -->

    ```
    VITE_RAPID_API_ARTICLE_KEY=YOUR_RAPID_API_KEY
    ```

4.  **Start the development server:**

    ```
    npm run dev
    ```

## Usage

1.  Enter a URL of an article into the input field on the homepage.
2.  Click the submit button (⬅️) to get the summary.
3.  The summarized content will be displayed below the input form.
4.  The URL and its summary will be saved to your browser's local storage, allowing you to quickly access it again from the history list.
