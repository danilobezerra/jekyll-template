# Jekyll Site Template

Reusable template for creating static websites with [Jekyll](https://jekyllrb.com/), using Ruby, Liquid, and the Minima theme. Includes local development configuration and automated build and deployment to GitHub Pages using GitHub Actions.

## Getting Started

These instructions explain how to create a new repository from this template, set up the development environment, and run the website locally.

### Prerequisites

The development environment uses:

| Component | Version |
|---|---|
| Ubuntu (WSL2) | 26.04 LTS |
| Ruby | 3.3.x |
| Bundler | 4.1.2 |
| Jekyll | 4.4.x |
| Minima | 2.5.x |

The following tools are also required:

- Git
- RubyGems
- GCC and Make
- System build tools and development libraries

### Installing

#### 1. Create a repository from the template

On GitHub, select **Use this template → Create a new repository** to create a new repository based on this project.

Then clone the new repository:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

Replace `USERNAME` and `REPOSITORY` with your repository details.

#### 2. Set up the Ubuntu environment

On Ubuntu (including WSL2), install the required dependencies:

```bash
sudo apt-get update
sudo apt-get install ruby-full build-essential zlib1g-dev
```

Avoid installing gems as the `root` user. Configure a gem installation directory under your user account:

```bash
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc

source ~/.bashrc
```

Verify the Ruby installation:

```bash
ruby --version
gem --version
```

Use Ruby 3.3.x to match the series configured in the GitHub Actions workflow. The patch version provided by Ubuntu may vary. To reproduce the exact same version locally, use a Ruby version manager.

#### 3. Install Bundler

Install the Bundler version used by the project:

```bash
gem install bundler -v 4.1.2
```

Verify the installation:

```bash
bundle --version
```

#### 4. Install project dependencies

From the repository root, run:

```bash
bundle install
```

Bundler will install the dependencies declared in the `Gemfile`, respecting the versions recorded in `Gemfile.lock`.

#### 5. Run the website locally

Start the development server:

```bash
bundle exec jekyll serve
```

Open the following address in your browser:

```text
http://localhost:4000
```

Jekyll watches the project files and rebuilds the website as changes are made during development. Changes to `_config.yml` require restarting the server.

Press `Ctrl+C` to stop the server.

## Project Configuration

### Gemfile

The `Gemfile` declares the Ruby dependencies used by the project:

- Jekyll: Static site generator.
- Minima: Default theme.
- Jekyll Feed: RSS feed generation.
- BigDecimal: Explicit dependency for compatibility with Liquid.

To add or update dependencies, modify the `Gemfile` and run:

```bash
bundle install
```

Keep `Gemfile.lock` versioned in the repository to preserve resolved dependency versions across local and CI environments.

### _config.yml

The `_config.yml` file contains the website's general settings.

The following properties should be customized:

| Property | Description |
|---|---|
| `title` | Website title |
| `email` | Contact email address |
| `description` | Website description |
| `url` | Main website URL |
| `baseurl` | Website subpath, when applicable |
| `twitter_username` | Twitter/X username |
| `github_username` | GitHub username |

Remove or adjust any properties that are not needed.

The `sass` configuration silences deprecation warnings originating from the Minima theme and the `@import` statement used by the project. It does not replace a potential migration of Sass code to the modern syntax.

## Running the Tests

This template does not include an automated test suite.

As a basic validation, run the build process:

```bash
bundle exec jekyll build
```

The command generates the static website in the `_site/` directory. Any configuration, dependency, or file-processing errors will be reported during execution.

To visually inspect the result, start the local server:

```bash
bundle exec jekyll serve
```

## Deployment

Deployment is automated through GitHub Actions using GitHub Pages.

The workflow is configured to:

- Run automatically whenever a `push` occurs on the `main` branch.
- Allow manual execution through `workflow_dispatch`.
- Set up the Ruby environment and install dependencies with Bundler.
- Build the website with Jekyll in production mode.
- Upload the build output as an artifact.
- Deploy the artifact to GitHub Pages.

### Initial Configuration

In your GitHub repository:

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as the deployment source.

Also make sure GitHub Actions is enabled for the repository.

### Publishing Changes

After making your local changes, push your commits to the `main` branch:

```bash
git add .
git commit -m "Update website"
git push origin main
```

The workflow will start automatically.

Monitor its execution under **Actions** in GitHub. Once deployment is complete, the website will be available at the URL displayed under **Settings → Pages**.

### Base URL

The workflow uses the output of the `actions/configure-pages` action to automatically set the `baseurl` during the build process.

This allows the same project to be used across different repositories and GitHub Pages deployment contexts without manually changing this setting for each environment.

The `url` property in `_config.yml` should be customized to match the website's main address.

## Built With

- [Jekyll](https://jekyllrb.com/) - Static site generator.
- [Ruby](https://www.ruby-lang.org/) - Programming language used by Jekyll.
- [Bundler](https://bundler.io/) - Ruby dependency management.
- [Liquid](https://shopify.github.io/liquid/) - Template language.
- [Minima](https://github.com/jekyll/minima) - Default theme.
- [Jekyll Feed](https://github.com/jekyll/jekyll-feed) - RSS feed generation.
- [GitHub Actions](https://github.com/features/actions) - Build and deployment automation.
- [GitHub Pages](https://pages.github.com/) - Website hosting.

## Documentation

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Jekyll Installation on Ubuntu](https://jekyllrb.com/docs/installation/ubuntu/)
- [Jekyll Quickstart](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details
