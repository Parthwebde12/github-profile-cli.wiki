<html>
<body>
<!--StartFragment--><html><head></head><body><h1>github-profile-cli</h1><p>A beginner-friendly command-line tool for exploring GitHub profiles directly from your terminal.</p><h2>Overview</h2><p><code inline="">github-profile-cli</code> lets you quickly search for a GitHub user and view important profile information and their most popular repositories without opening a browser.</p><p>The CLI communicates with the GitHub REST API and presents the results in a clean terminal interface.</p><h2>Installation</h2><p>Install the package globally using npm:</p><pre><code class="language-bash">npm install -g github-profile-cli
</code></pre><p>After installation, the <code inline="">github-profile</code> command becomes available globally.</p><h2>Usage</h2><p>Search for a GitHub profile:</p><pre><code class="language-bash">github-profile search &lt;username&gt;
</code></pre><h3>Example</h3><pre><code class="language-bash">github-profile search torvalds
</code></pre><pre><code class="language-bash">github-profile search sindresorhus
</code></pre><p>You can also search for your own profile:</p><pre><code class="language-bash">github-profile search parthwebde12
</code></pre><h2>What the CLI Displays</h2><p>For a GitHub profile, the CLI displays:</p><ul><li><p>Name</p></li><li><p>Bio</p></li><li><p>Location</p></li><li><p>Company</p></li><li><p>Followers</p></li><li><p>Following</p></li><li><p>Number of public repositories</p></li><li><p>Account creation date</p></li><li><p>Top repositories</p></li></ul><p>Repositories are sorted by their star count, with the most-starred repositories shown first.</p><p>The current implementation displays the top 5 repositories.</p><h2>How It Works</h2><p>The application follows a simple flow:</p><pre><code class="language-text">User enters GitHub username
          ↓
CLI receives username
          ↓
Check local cache
          ↓
     Cache exists?
       ↙       ↘
     Yes        No
      ↓          ↓
Load cache    GitHub API
      ↓          ↓
      └────┬─────┘
           ↓
     Display profile
           ↓
    Display top 5 repos
</code></pre><p>The main command is registered through Commander.js and exposes:</p><pre><code class="language-bash">github-profile search &lt;username&gt;
</code></pre><p>The <code inline="">search</code> command then retrieves the user information and repositories.</p><h2>GitHub API</h2><p>The project uses the GitHub REST API through Axios.</p><p>Two main API requests are made:</p><h3>User information</h3><pre><code class="language-text">GET /users/{username}
</code></pre><h3>Repositories</h3><pre><code class="language-text">GET /users/{username}/repos
</code></pre><p>Repositories are requested with up to 100 results and sorted by stars locally.</p><h2>Caching</h2><p>The CLI implements local caching to reduce unnecessary GitHub API requests.</p><p>Cache files are stored in:</p><pre><code class="language-text">~/.github-profile-cli/cache/
</code></pre><p>Each searched username receives its own JSON cache file.</p><p>The current cache lifetime is:</p><pre><code class="language-text">1 hour
</code></pre><p>If a valid cached result exists, the CLI displays the cached data instead of making another API request.</p><p>This makes repeated searches significantly faster and helps reduce API usage.</p><h2>Error Handling</h2><p>The CLI handles several API and network errors.</p><h3>User not found</h3><p>If GitHub returns <code inline="">404</code>, the CLI reports that the requested user does not exist.</p><h3>Rate limit</h3><p>If GitHub returns <code inline="">403</code>, the CLI reports that the API rate limit has been exceeded.</p><h3>Network errors</h3><p>Network failures are caught and displayed as user-friendly error messages rather than exposing raw Axios errors.</p><p>The application also uses a loading spinner while the profile is being retrieved.</p><h2>Project Structure</h2><pre><code class="language-text">github-profile-cli/
│
├── src/
│   ├── api/
│   │   └── GITHUB.js
│   │
│   ├── commands/
│   │   └── search.js
│   │
│   ├── tests/
│   │   ├── cache.test.js
│   │   └── github.test.js
│   │
│   ├── utils/
│   │   ├── cache.js
│   │   └── display.js
│   │
│   └── index.js
│
├── package.json
├── package-lock.json
├── README.MD
└── license.md
</code></pre><p>The current repository structure contains separate modules for API communication, commands, utilities and tests.</p><h2>Technology Stack</h2>
Technology | Purpose
-- | --
Node.js | Runtime
Commander.js | CLI command handling
Axios | GitHub API requests
Chalk | Colored terminal output
Ora | Loading spinner
Jest | Testing

<p>These dependencies are defined in the current <code inline="">package.json</code>.</p><h2>Running From Source</h2><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/Parthwebde12/github-profile-cli.git
</code></pre><p>Move into the project:</p><pre><code class="language-bash">cd github-profile-cli
</code></pre><p>Install dependencies:</p><pre><code class="language-bash">npm install
</code></pre><p>Run the CLI directly:</p><pre><code class="language-bash">node src/index.js search parthwebde12
</code></pre><h2>Running Tests</h2><p>The project uses Jest.</p><p>Run:</p><pre><code class="language-bash">npm test
</code></pre><p>The repository currently contains tests for both the cache functionality and GitHub API functionality.</p><h2>GitHub API Rate Limits</h2><p>Unauthenticated GitHub API requests are subject to GitHub's rate limits.</p><p>For higher limits, the project README currently documents adding a GitHub token to the API request.</p><p><strong>Important:</strong> Never commit an actual GitHub token to the repository. Use environment variables or another secure secret-management approach instead.</p><h2>Current Version</h2><p>The current <code inline="">package.json</code> reports:</p><pre><code class="language-text">1.0.1
</code></pre><p>The package exposes the following executable:</p><pre><code class="language-text">github-profile
</code></pre><p>and maps it to:</p><pre><code class="language-text">src/index.js
</code></pre><h2>Current Features</h2><ul><li><p>GitHub profile search</p></li><li><p>Profile information display</p></li><li><p>Repository information</p></li><li><p>Top 5 repositories by stars</p></li><li><p>Local 1-hour caching</p></li><li><p>Colored terminal output</p></li><li><p>Loading spinner</p></li><li><p>API error handling</p></li><li><p>Network error handling</p></li><li><p>Jest tests</p></li><li><p>npm CLI installation</p></li></ul><h2>Future Improvements</h2><p>Potential improvements for future versions:</p><ul><li><p>GitHub authentication through environment variables</p></li><li><p>Search more than one profile at a time</p></li><li><p>Repository filtering</p></li><li><p>Language statistics</p></li><li><p>Contribution statistics</p></li><li><p>GitHub organizations</p></li><li><p>Repository details</p></li><li><p>Interactive CLI menus</p></li><li><p>Configurable cache duration</p></li><li><p>Better terminal formatting</p></li><li><p>More comprehensive test coverage</p></li><li><p>TypeScript migration</p></li><li><p>Automated npm publishing through GitHub Actions</p></li></ul><h2>License</h2><p>This project is licensed under the MIT License.</p><h2>Repository</h2><p>Source code:</p><p><a href="https://github.com/Parthwebde12/github-profile-cli">https://github.com/Parthwebde12/github-profile-cli</a></p></body></html><!--EndFragment-->
</body>
</html>