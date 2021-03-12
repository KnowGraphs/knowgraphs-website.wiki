## 1. Create the content

This step is mainly the creation of the content of the blog post. However, for writing the content, it should be taken into account that the KnowGraphs web page supports Markdown and HTML tags for formatting the text, creating links, etc.

The file with the content should be located in [`/pages/news`](https://github.com/KnowGraphs/knowgraphs-website/tree/develop/pages/news) and follow the naming convention `yyyy-mm-dd-title.mdx` where everything except the file ending should be replaced according to the blog post. In addition, the file should start with a header that contains the date and the title of the blog posts as it can be seen in the following example.

```mdx
---
date: 'yyyy-mm-dd'
title: 'My new blog post'
---

Some text written with Markdown.
```

The data in the header will be used to automatically generate an entry on the `News` page that is linked to the blog post.

### Insert figures

_Will be added soon._

### Insert files

It can make sense to have additional files "attached" to a blog post. The web page can host these files. The should be located in the [`/static/downloads/`](https://github.com/KnowGraphs/knowgraphs-website/tree/develop/static/downloads) directory. A file named `example.pdf` could be referenced within the text of a blog post using the following code:
```mdx
... can be found in [the publication](/downloads/example.pdf)
```

## 2. Publishing

After the blog post has been created and the text as well as figures and additional files have been committed, the changes have to be merged into the master branch. Only after that, the page is deployed and the changes will become visible. In the following, we will assume that the changes have been committed to the `develop` branch (since it is the default branch of the project).

1. Create a pull request from `develop` into `master`. To this end, click on "Pull requests" in the upper menu and click on "New pull request". In the upcoming menu, choose `master` in the left box, click on "Create pull request", write a title and maybe a short description of the changes that have been done and click again on "Create pull request".
2. Wait for the github actions to finish. The pull request will have some yellow circles that represent that the web page is currently checked whether it still can be built after your changes. This takes some minutes. After that, they should be green and the merge process can be finished. In case one of the actions is red, there is a problem with the changes you have applied and the changes __should not be merged!__
3. If the checks are green, the pull request can be merged by clicking on the "Merge pull request" button at the end of the pull request page.
4. After merging changes into the master branch, the web page should update itself. This takes ~5 minutes.