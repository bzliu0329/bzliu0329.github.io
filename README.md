# Leo Liu's academic website

Built with [Academic Pages](https://github.com/academicpages/academicpages.github.io).
Edit the homepage in `_pages/about.md`, the project list in `_pages/projects.md`, and the site identity in `_config.yml`.

## Preview locally

With Ruby 3.3, Bundler, and Node.js installed, run:

```bash
bundle install
npm install
npm run build:js
bundle exec jekyll serve
```

Open http://localhost:4000.

## GitHub Pages

The included workflow publishes pushes to `main` when the repository's Pages source is set to GitHub Actions. Update `url` and `repository` in `_config.yml` if the site moves to another account or domain.
