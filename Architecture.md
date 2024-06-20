See this section for a description of the website's repository architecture. Make sure to update this documentation whenever changes are made to the website.
# Web (Frontend)
- `.netlify`: deployment configurations
- `public`: permanent graphical and typographical assets (i.e. the organisation's logo).
- `src`:
    - `/components`: the components that make up each page, organised by _________
    - `/content`: markdown files for blog post content. [MDX](https://mdxjs.com/docs/) is integrated to allow for the use of (JS/JSX) components within blog posts.
    - `/interfaces`: interfaces (i.e. object-oriented models)
    - `/layouts`: layouts that render components across multiple pages, such as the header and footer of the website.
    - `/lib`: strapi API connection in the web front-end.
    - `/pages`: contains the pages of the website and their routes. Astro.js uses [file-based routing](https://docs.astro.build/en/guides/routing/), so page URLs are built automatically according to the repo's file structure. For example, _src/pages/index.astro_ --> `https://wdcc.co.nz/`, and _src/pages/**projects**/index.astro_ --> `https://wdcc.co.nz/projects`

# Strapi (CMS)



