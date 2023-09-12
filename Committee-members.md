Committee member introductions are displayed on the Committee page. They do not have individual pages. Internally, committee members are also referred to as `board_members`.

## Template 

```
---
name: James Smith
image: j-smith.jpeg
function: Officer
email: smithJ@cardiff.ac.uk
website: https://www.cardiff.ac.uk/people/research-students/view/3141592-smith-james
order: 6
---

Hi, I'm James Smith. Here is my awesome introduction!

```

### Parameters
* `name` (required): Committee member name
* `image` (optional): file name of image file. Images are located in `images/Committee`. If missing a default image will be used.
* `function` (optional): Name of role held by committee member
* `email` (optional): Email address of committee member
* `website` (optional): Website homepage of committee member. This has to be an absolute URL
* `order` (optional): Order to display committee members. Lower numbers are displayed first