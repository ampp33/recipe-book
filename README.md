# Recipe Book

A personal collection of recipes built with Jekyll and hosted on GitHub Pages.

## Features

- 📖 Auto-generated recipe index
- 🎨 Clean, responsive design
- 📱 Mobile-friendly
- 🖨️ Print-optimized recipe pages
- 🔍 SEO-friendly with metadata

## Local Development

### Prerequisites

- Ruby 2.7 or higher
- Bundler

### Setup

1. Clone this repository
2. Install dependencies:
   ```bash
   bundle install
   ```

3. Run the local server:
   ```bash
   bundle exec jekyll serve
   ```

4. Open your browser to `http://localhost:4000`

## Adding New Recipes

1. Create a new Markdown file in the `_recipes/` directory
2. Use the following front matter template:

```yaml
---
title: "Your Recipe Name"
description: "A brief description"
date: YYYY-MM-DD
prep_time: "15 minutes"
cook_time: "30 minutes"
total_time: "45 minutes"
servings: 4
category: "Main Dish"
tags:
  - tag1
  - tag2
---
```

3. Add your ingredients and instructions using Markdown
4. The recipe will automatically appear on the index page!

## Deploying to GitHub Pages

### First-time setup:

1. Create a new repository on GitHub (e.g., `recipe-book`)
2. Push this code to the repository:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/recipe-book.git
   git branch -M main
   git push -u origin main
   ```

3. Go to repository Settings → Pages
4. Under "Source", select "Deploy from a branch"
5. Select the `main` branch and `/ (root)` folder
6. Click Save

### Updating the site:

Simply push changes to the `main` branch and GitHub Pages will automatically rebuild your site.

## Project Structure

```
gh-recipe-book/
├── _config.yml          # Jekyll configuration
├── _layouts/            # Page layouts
│   ├── default.html     # Base layout
│   └── recipe.html      # Recipe page layout
├── _includes/           # Reusable components
│   ├── header.html
│   └── footer.html
├── _recipes/            # Recipe collection (add recipes here!)
│   └── noahs-pasta-sauce.md
├── assets/
│   └── css/
│       └── style.css    # Custom styles
├── index.md             # Homepage with auto-generated recipe list
├── Gemfile              # Ruby dependencies
└── README.md            # This file
```

## License

Personal project - feel free to fork and customize for your own use!
