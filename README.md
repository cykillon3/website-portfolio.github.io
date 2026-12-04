# website-portfolio

A personal portfolio website hosted on GitHub Pages.

## Add work to the portfolio

1. Put each image you want to show in [`images/portfolio/`](images/portfolio/). JPG, PNG, and WebP files work well. Use short filenames, for example `blue-avatar.webp`.
2. Open `index.html` and find the `commissions` array near the bottom of the file.
3. Replace a sample entry with your work details and set its `image` value to the path from the repository root, for example:

   ```js
   {title:"Blue Avatar", type:"VRChat", desc:"Custom avatar with expressive toggles.", tags:["Quest-ready"], image:"images/portfolio/blue-avatar.webp", link:""}
   ```

   The available categories shown in the gallery are `VRChat`, `Resonite`, and `Live2D`. Set `link` to a public project page or video URL, or leave it empty.
4. Save the changes and publish them to GitHub Pages. The sample entries in the array are placeholders; replace or remove any you don't want displayed.

Only add work and images that you have permission to publish.
