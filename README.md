## Anawaert Website
[**[ English (BrE) ]**](./README.md) | [简体中文](./README-zh.md)

Repository for the [official Anawaert website](https://www.anawaert.com), built with [Hugo](https://gohugo.io/). It is primarily used to present information about the studio, navigation links and contact details.

### Technical Information
* Hugo (Extended)
* Hugo Modules
* `hugo-fresh` theme (included as a Git submodule)
* Bulma (included by the theme)
* Formspree (contact form submissions)

### Quick Start
#### Clone the Repository (Including Submodules)
```bash
git clone --recurse-submodules https://github.com/Anawaert/Anawaert-Website.git
cd Anawaert-Website
```

If you have already cloned the repository without its submodules:
```bash
git submodule update --init --recursive
```

#### Local Preview
```bash
hugo server
```

Visit `http://localhost:1313/` by default.

#### Build the Website
```bash
hugo
```

The generated website is located in `public/`.

### Directory Structure

```text
.
├─ hugo.yaml                 # Main site configuration (navigation, home page sections, contact form, footer, etc.)
├─ content/
│  └─ about/
│     └─ index.md            # Content for the “About Anawaert Studio” page
├─ static/
│  └─ images/                # Logos, illustrations and favicon used by the website
├─ themes/
│  ├─ hugo-fresh/            # Theme submodule
│  └─ bulma/                 # CSS framework submodule
└─ archetypes/
   └─ default.md             # Default Front Matter template for new pages
```

### Common Issues
#### Hugo Cache Directory Permission Error (May Occur on Windows)
If an error occurs while writing to the cache directory, set a cache directory within the project in the current terminal before running Hugo:
```powershell
$env:HUGO_CACHEDIR = ".\\.hugo_cache"
hugo
```

### Final Note
Follow Anawaert for more! 😄
