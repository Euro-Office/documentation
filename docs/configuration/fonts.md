# Installing Custom Fonts

Euro-Office Document Server ships with a built-in font set. To make additional fonts available in the editors, add them to the server and regenerate the font cache.

Supported formats: TrueType (`.ttf`, `.tte`), OpenType (`.otf`, `.otc`, `.ttc`), and Web Open Font Format (`.woff`, `.woff2`).

## Bare-metal (deb/rpm)

1. Copy your font files to `/usr/share/fonts/`:

    ```bash
    sudo cp myfont.ttf /usr/share/fonts/
    ```

2. Regenerate the font cache:

    ```bash
    sudo documentserver-generate-allfonts.sh
    ```

The new fonts appear in the editor font list. No restart is required.

## Docker

Mount a host directory with your fonts into the container and let it regenerate the cache on startup:

```bash
docker run -d \
  --name {{ brand.package_path_name }} \
  --restart=unless-stopped \
  -p 80:80 \
  -e JWT_ENABLED=true \
  -e JWT_SECRET=at-least-32-chars-long-for-hs256 \
  -v /path/on/your/host/fonts:/usr/share/fonts/custom \
  ghcr.io/euro-office/documentserver:latest
```

Fonts are picked up automatically because `GENERATE_FONTS` is enabled by default. To add fonts to a running container, drop the files into the host directory and restart it:

```bash
docker restart {{ brand.package_path_name }}
```

## Replacing missing fonts

When a document uses a font that is not on the server, the editors choose the closest one they have. You can choose the font yourself instead, for example Liberation Mono for Consolas.

- The replacement is used in the editors and when documents are converted to PDF, which helps to keep line breaks the same in both.
- It is only used while the original font is missing. Once you install that font, it is used again.
- The document keeps the name of the original font, so it still looks right on computers that have it.

The list can be changed in the admin panel, in Nextcloud, or in a file. All three show and change the same list, and changes take effect when the fonts are regenerated.

### In the admin panel or Nextcloud

Both need the admin panel service, which is off by default:

=== "Package install"

    ```bash
    sudo systemctl enable --now ds-adminpanel
    ```

=== "Docker"

    Start the container with `-e ADMINPANEL_ENABLED=true`.

1. Open the list:
    - **Admin panel:** go to `/admin` on the document server and open **Fonts**.
    - **Nextcloud:** go to **Settings** → **Administration** → **{{ brand.name }}** and find **Font replacements** below **Custom fonts**.
2. If the replacement is not installed yet, upload its font files on the same page.
3. Click **Add replacement**, enter the missing font, and choose the font to use instead. You can also type a name that is not in the list, for example of a font that you have just uploaded. In the admin panel, choose **Other font…** first.
4. Save the list and click **Regenerate**. This can take a few minutes. It restarts the editing and conversion services, so choose a quiet moment.

**Automatic replacements** shows what the editors use by themselves for common fonts that are missing. Change one to use another font. They are worked out for Latin letters, so other scripts may use another font.

The status tells whether a replacement is in use:

| Status | Meaning |
|---|---|
| Active | In use in the editors and in PDF files |
| Not applied yet | Saved, but not in use yet. Regenerate the fonts |
| Replacement not installed | Install or upload the font to use instead, then regenerate |
| Not needed, the font is installed | The original font is on the server, so the replacement is not used |
| Not possible for symbol fonts | Symbol and Wingdings cannot be replaced |

### In a file

Without the admin panel, edit the list as a text file on the server:

```text title="/var/www/{{ brand.package_path_name }}/Data/font-replacements.txt"
# Missing font = font to use instead
Garamond = EB Garamond
Consolas = Liberation Mono
```

- Write one replacement per line, with the family names of the fonts, not their file names.
- Lines that start with `#` are comments. Lines that are not a pair of names are skipped.
- Spaces, hyphens, commas, and the case of most Latin letters, for example A–Z, Æ, and Ł, make no difference in names. Accents do.
- If a font is listed twice, the last line counts.
- The file must be UTF-8 and readable for the `ds` user.

Then regenerate the fonts:

=== "Package install"

    ```bash
    sudo documentserver-generate-allfonts.sh
    ```

=== "Docker"

    ```bash
    docker exec {{ brand.package_path_name }} documentserver-generate-allfonts.sh
    ```

    The list is also applied when the container starts, unless `GENERATE_FONTS` is `false`. Mount the `Data` folder to keep the list when the container is recreated, see [Persistent data](../installation/docker.md#persistent-data).

    !!! note
        Mount the whole `Data` folder rather than only this file. A file that is mounted by itself can be read, but the admin panel and Nextcloud cannot save changes to it.

### If a replacement is not used

- **The status is still "Not applied yet":** regenerate the fonts.
- **The status is "Active", but an open document looks the same:** close the document and reload the page.
- **The file is ignored:** check the output of `documentserver-generate-allfonts.sh`. It warns if the `ds` user cannot read the file.
- **Nextcloud does not show the section:** the admin panel is not running, or the document server is too old.

### Limits

- PDF files that are opened in the editor do not use the list for fonts that are not embedded in them.
- With several document servers, each one has its own list. Put the same file and fonts on all of them.
- The admin panel and Nextcloud cannot manage fonts in multi-tenant mode.
