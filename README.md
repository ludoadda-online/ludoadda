# Ludo Adda (ludoadda.online)

This repository only publishes the Ludo Adda website at https://ludoadda.online.
The game's code lives in [ludoadda-online/racinggame](https://github.com/ludoadda-online/racinggame), folder `ludo/`.

`.github/workflows/deploy.yml` checks for a newer game every 10 minutes and publishes the `ludo/` folder at the
root of the domain: the game at `/`, the admin panel at `/admin/`, the privacy page at `/privacy.html`.
