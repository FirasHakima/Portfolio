# Updating portfolio content

Edit [`portfolio-data.json`](./portfolio-data.json) to update the portfolio. The page loads this file when it starts; no HTML changes are needed for normal content updates. Keep the JSON valid (double quotes, commas between items, and no comments), then refresh the page.

## What to edit

- **Personal details and intro:** `first`, `last`, `role`, `tagline`, `bio`, `email`, `linkedin`, `location`, and `cv`.
- **Skills:** add or remove strings in `skills`.
- **Education / diplomas:** add an object to `education`. Include `school`, `years`, and `degree`.
- **Experience:** add an object to `experience`. Include `years`, `org`, `title`, and `desc`.
- **Certificates:** add an object to `certs`. Include `name`, `issuer`, and `year`; `url` is optional.
- **Projects:** add a manually managed project to `extraProjects`. Include `title`, `tags`, `desc`, and optionally `image`, `video`, `poster`, `repo`, and `demo`.
- **GitHub project cards:** add or edit entries under `projects`, using the exact repository name as the key. `image`, `tags`, and translated `desc` are supported.

For translated text, provide all four language keys: `en`, `fr`, `de`, and `ar`. Image and document paths are relative to the website root, for example `assets/projects/my-project-cover.svg`. Add the image or document to that location before referencing it.

## Example: adding a diploma

```json
{
  "years": {
    "en": "2024 – 2026",
    "fr": "2024 – 2026",
    "de": "2024 – 2026",
    "ar": "2024 – 2026"
  },
  "school": "Example University",
  "degree": {
    "en": "Diploma in Software Engineering",
    "fr": "Diplôme en génie logiciel",
    "de": "Diplom in Softwaretechnik",
    "ar": "دبلوم في هندسة البرمجيات"
  }
}
```

Add the object inside the `education` array, separating it from neighboring entries with a comma.
