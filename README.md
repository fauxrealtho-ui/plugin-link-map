# Link Map for Micro.blog

Link Map draws a picture of where your blog points. Every website your posts link to becomes a dot, sized by how often you link to it and shaped and colored by what kind of site it is. Lines join sites that you linked from the same post, and optional overlays join sites linked from posts in the same categories or through follow-up posts. Each time Micro.blog rebuilds your site, the plug-in reads your posts again, so the map stays current.

You can see it running at [flotisserie](https://flotisserie.cool/link-map/).

## What visitors can do

- Switch between the map and a sortable list of the same sites
- Narrow the map to the past year or past 90 days
- Filter by post category
- Choose how many sites to show, from the 40 most linked to every site
- Hide or show site types from the legend
- Select a site to see every link to it, the categories of the posts that contain those links, and the sites most often linked alongside it

Each site type gets its own shape as well as its own color, and every color meets a 3:1 contrast ratio against white and near-black backgrounds. The list view gives keyboard and screen reader users the same information as the map.

## Install

1. In Micro.blog, go to **Plug-ins**, click **Find Plug-ins**, and install **Link Map**.
2. Create a new page and put this on its own line in the page body:

   ```
   {{< linkmap >}}
   ```

3. Publish the page. The map appears after Micro.blog finishes rebuilding your site.

## Shortcode options

You can add any of these to the shortcode, for example `{{< linkmap height="800" layers="post topic" >}}`.

| Option | Default | What it does |
|---|---|---|
| `section` | `post` | Which kind of content to read links from |
| `min` | `2` | The starting "Show" setting: `top40`, `5`, `3`, `2`, or `1` |
| `height` | `680` | Map height in pixels on wide screens |
| `layers` | `post topic follow` | Which kinds of lines to offer: `post` (same post), `topic` (shared categories), `follow` (follow-up posts) |

## Settings

**Other addresses for this blog.** Links to your blog's current address are already left out. If you've used other addresses in the past (such as `yourname.micro.blog` or an old custom domain), list them here, separated by spaces. The plug-in leaves them out of the map and uses them to find follow-up posts that link to your older posts.

**The ten site types.** The plug-in sorts sites into ten types, which it shows in six colors:

| Color group | Types |
|---|---|
| News | National news & magazines; Local & regional news |
| Independent web | Independent blogs & newsletters |
| Research & reference | Academic & research; Reference & archives |
| Video & audio | Video; Audio, music & podcasts |
| Books | Books & publishers |
| Everything else | Organizations, companies & tools; Social platforms |

The plug-in starts with a short list of widely linked sites and a few pattern rules: `.edu` addresses count as academic, Substack and other newsletter and blog hosts count as independent, and so on. Any site it can't place lands in "Organizations, companies & tools." To place a site yourself, add its domain to the matching setting, separated from other domains by spaces. Your settings take priority over the starter list and the pattern rules, so you can also use them to move a site the plug-in sorted differently.

Most people will want to fill in "Local & regional news" first, since no starter list can guess which local outlets you read.

## Notes

- The map uses [D3](https://d3js.org/), which it loads from cdnjs.cloudflare.com when someone opens the page.
- Only links in post text are counted. Links to images hosted on Micro.blog are skipped.
- Links to other Micro.blog accounts (micro.blog/username) are counted as independent blogs.

## Version history

**1.0** First release.

## License

MIT. See LICENSE.
