###### As of 20200327
### Steps for Adding A Post
1. File name: `yyyy-mm-dd-slug-for-post.md`, e.g., `2019-04-29-reduce-in-js1.md`
2. Put file under _posts/
3. Add heading in file on top of content in file
```
---
layout:     post
title:      "post title"
date:       yyyy-mm-dd HH:MM:SS +0800
categories: category-of-the-post
comments:   true

---
```
4. (After page deployed) Submit new sitemap to Search Console (Click `Sitemaps` in side nav)
  > https://dannyh79.github.io/sitemap.xml


### Miscs
- Use the below snippet, `{% post_url file-name-without-extension %}`,  to add internal links to posts
  > Example: `{% post_url 2020-03-27-ruby-precedence-in-block %}`
- Add the following snippet after external links in posts for SEO purposes: `{:rel="nofollow noopener noreferrer" target="_blank"}`
  > `[some external link](https://external.com/){:rel="nofollow noopener noreferrer" target="_blank"}`
- Handling images assets
  1. Create a folder, with a name pattern of `slug-for-post`, in assets/images/
  2. Put images, preferably in names of digits, in the folder
  3. Use, i.e., `![](/assets/images/slug-for-post/1.png)` to acquire image asset in posts
- Captioning: Add following snippet after caption `{: style="color:gray; font-size: 80%; text-align: center;"}`
  ```
  ![](/assets/some-image.jpg)
  Some caption
  {: style="color:gray; font-size: 80%; text-align: center;"}
  ```