# under the hood

Notes on software, systems, and how things work. A personal blog built with Jekyll and Minima.

## Run locally

Install [Ruby 3.3](https://jekyllrb.com/docs/installation/) with build tools (RubyInstaller **with Devkit** on Windows) and [Bundler](https://bundler.io/). From the repository root:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/blog/>. To build without running a server, run `bundle exec jekyll build`; the output goes in `_site/`.

## Write a post

1. Create `_posts/YYYY-MM-DD-your-slug.md`, using the publication date and a short, lowercase, hyphenated slug. For example, `_posts/2026-12-05-notes-on-processes.md` becomes `/blog/2026/12/05/notes-on-processes.html`. Keep the filename stable after publishing so the URL does not change.
2. Paste this front matter at the top, replace the title, and write Markdown below the closing `---`. Jekyll reads the date from the filename, so no `date` field is required.

   ```markdown
   ---
   layout: post
   title: "Notes on processes"
   ---

   Write your first paragraph here.
   ```

3. Preview the post at <http://localhost:4000/blog/>. If it does not appear, check the filename and make sure the date is not in the future.

For an image, put the file under `assets/` and use `relative_url` to add the site's base path automatically:

```markdown
![Process tree showing a shell and its children]({{ '/assets/process-tree.png' | relative_url }})
```

For highlighted code, put the language name after the opening backticks:

````markdown
```sh
ps -ef
```
````

### Drafts

Create `_drafts/notes-on-processes.md` with the same front matter and no date in the filename. Preview it with `bundle exec jekyll serve --drafts`. When it is ready, move it to `_posts/` and prefix the filename with the publication date. Keep drafts out of commits if you want them to stay private.

### Publish a post

Once GitHub Pages is enabled, commit the post and any images it uses, then push to the publishing branch:

```sh
git add _posts/2026-12-05-notes-on-processes.md
git commit -m "Publish notes on processes"
git push origin main
```

The post appears on the homepage and in the RSS feed after GitHub's build completes.

## Enable GitHub Pages

Commit the site source and push `main` to GitHub (`git push -u origin main` for the first push). In the `blog` repository, go to **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, then save. GitHub builds the site at <https://keeenjii.github.io/blog/>; do not commit `_site/`.

### Use a custom domain later

Follow [GitHub's custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) to configure DNS and set the domain under **Settings → Pages**. For a site served at the custom domain's root, set `url: https://your-domain.example` and `baseurl: ""` in `_config.yml`. Keep the `CNAME` file that Pages adds to the publishing branch, and turn on **Enforce HTTPS** once it is available.

## License

The website source code is licensed under the [MIT License](LICENSE). This license does not cover the articles.
