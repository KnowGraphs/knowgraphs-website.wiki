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

## 2. 