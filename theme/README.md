# Komga theme

A stylesheet for the Komga web UI, inspired by Immich. It is meant to be used with the official Komga release: this branch only stores the theme, and nothing in Komga itself is changed.

Written for Komga 1.23.5. A Komga update can change the page structure and break parts of the styling.

- `komga-theme.css`: the whole theme, with its fonts built in, so nothing loads from another site
- `licenses/`: licences for the built-in fonts

## Use it with nginx

If nginx is already in front of Komga, it can add the stylesheet to Komga's pages. This needs nginx's `sub_filter` module (`nginx -V` lists `http_sub_module`).

Back up your site config first, then add this inside the `server` block:

```nginx
location = /komga-theme.css {
    alias /path/to/komga-theme.css;
}
```

And add these lines to the existing `location /` block:

```nginx
sub_filter '</head>' '<link rel="stylesheet" href="/komga-theme.css"></head>';
sub_filter_once on;
```

If Komga sends compressed pages, `sub_filter` cannot edit them. In that case also add `proxy_set_header Accept-Encoding "";`. That `location` then stops inheriting `proxy_set_header` lines from the `server` block, so repeat them there.

Check the config with `nginx -t` before reloading. To remove the theme, restore the backup and reload nginx.

## Limits

- CSS cannot move the library tabs into the sidebar or add new information to a page.
- Covers fill their tile, so unusually wide or tall ones are cropped.
- Labels inside the charts on the Metrics page keep Komga's own colours.

## Fonts

| Font | Used for | Licence |
| --- | --- | --- |
| Nunito | Text | SIL Open Font License 1.1 |
| Figtree | Page and section titles | SIL Open Font License 1.1 |
| Fredoka | The Komga name in the sidebar | SIL Open Font License 1.1 |
