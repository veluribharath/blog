# My Blog

A beautiful blog powered by Jekyll and hosted on GitHub Pages.

## Features

- ✨ Clean and modern design using the Minimal Mistakes theme
- 📝 Markdown-based content
- 🎨 Customizable appearance with multiple skins
- 📱 Fully responsive
- 🔍 SEO optimized
- 📊 Built-in analytics support
- 💬 Comment system ready (can be configured)

## Local Development

To run this blog locally:

1. Install Ruby (version 2.7 or higher)
2. Install dependencies:
   ```bash
   bundle install
   ```
3. Run the local server:
   ```bash
   bundle exec jekyll serve
   ```
4. Visit `http://localhost:4000/blog` in your browser

## Publishing

This blog is automatically built and deployed by GitHub Pages. Simply push your changes to the repository:

```bash
git add .
git commit -m "Add new blog post"
git push
```

Your site will be live at: `https://veluribharath.github.io/blog`

## Adding New Posts

Create a new file in the `_posts` directory with the format:
```
YYYY-MM-DD-title-of-post.md
```

Start each post with front matter:
```yaml
---
layout: single
title: "Your Post Title"
date: YYYY-MM-DD
categories: [category]
tags: [tag1, tag2]
---

Your content here...
```

## Customization

### Site Information
Edit `_config.yml` to customize:
- Site title and description
- Author information
- Social media links
- Theme appearance

### Theme Skins
Change the `minimal_mistakes_skin` in `_config.yml` to one of:
- `default`
- `air`
- `aqua`
- `contrast`
- `dark`
- `dirt`
- `neon`
- `mint`
- `plum`
- `sunrise`

## Documentation

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Minimal Mistakes Theme Guide](https://mmistakes.github.io/minimal-mistakes/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

## License

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
