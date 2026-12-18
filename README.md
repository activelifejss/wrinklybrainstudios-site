# wrinklybrainstudios-site

The Wrinkly Brain Studios website, published by GitHub Pages at https://wrinklybrainstudios.com/.

- `index.html`: the home page. `<app>/privacy/`: each app's privacy policy.
- `.well-known/apple-app-site-association`: lets the Decoded apps open their links
  (`/<app>/<kind>/<id>`); `404.html` explains such a link where the app isn't installed.
- `.nojekyll`: makes GitHub Pages publish `.well-known` (it skips dot folders otherwise).

The old address, wrinklybrainstudio.com, is `activelifejss/wrinklybrainstudio-site`, which only forwards here.
