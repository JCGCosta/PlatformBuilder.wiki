# 3. Settings

Click **Settings** in the toolbar to open the configuration of the tool itself (not of the generated platform – for that see [UI Configuration](7-UI-Configuration)).

| Option | Values | Effect |
|--------|--------|--------|
| **Theme** | `dark_teal.xml`, `light_blue.xml`, `dark_blue.xml`, `light_teal.xml` | Changes the look of the whole application and of the code editor (dark themes use a dark editor). Applied immediately. |
| **Font Size** | 8 – 24 | Font size of the application and the code editor. Applied immediately. |

Press **OK** to close the dialog. The Output Console logs `Settings updated.`

> 📷 **IMAGE PLACEHOLDER** – `images/settings-dialog.png`: the Settings dialog, plus the same window in a light and a dark theme.
>
> `![Settings](images/settings-dialog.png)`

## Other places where the tool keeps configuration

| What | Where |
|------|-------|
| Last project and canvas position | `src/settings/session.json` |
| Generated web UI options | `<project>/ui_config.json` ([UI Configuration](7-UI-Configuration)) |
| API / UI host and port | Asked every time you press **RUN** ([Running and Results](8-Running-and-Results)) |
