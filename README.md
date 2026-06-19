# KO Powerwash Demo

This folder is ready to publish as a client-facing demo.

## Best quick option: GitHub Pages

1. Create a new GitHub repository, for example `ko-powerwash-demo`.
2. Upload these files to the repository root:
   - `index.html`
   - `package.json`
   - `server.js`
   - `README.md`
3. In GitHub, open **Settings > Pages**.
4. Set the source to deploy from the main branch root.
5. GitHub will provide a public link like:
   `https://yourusername.github.io/ko-powerwash-demo/`

## Railway option

1. Create a new Railway project.
2. Deploy from the GitHub repository.
3. Railway should run `npm start`.
4. Railway will provide a public app URL you can share with the client.

## Client presentation note

For the first client review, GitHub Pages is usually the simplest and cleanest.
Railway is useful if the demo later becomes a real app with backend features.
