# Winterlight Web

A full-window procedural winter landscape served by PHP and animated with Canvas 2D. No dependencies or network requests after loading.

## Run

PHP 8 or later. For local testing: `php -S 127.0.0.1:8080` in this directory. Open http://127.0.0.1:8080. For Apache with PHP-FPM, copy index.php into a dedicated document-root directory and use your existing PHP configuration. On Fedora, restore the standard SELinux labels with `sudo restorecon -Rv /var/www/html/winterlight` if deploying there.

## Controls

H or double-click: controls. F: fullscreen. Space: pause/resume. Controls include atmosphere, snow density, wind, speed, FPS and PNG snapshot. The default is 15 FPS, with an 8 FPS option for quieter operation. The browser stops drawing when the tab is hidden. Pixel ratio is capped at 1.5. Static terrain is cached.

Presets: polar, violet, dawn, moon, whiteout. Example: `?preset=violet&seed=20261202`. Seed controls the initial particle and tree arrangement; animation depends on elapsed time. The seed does not determine mountain shapes.

## License

GPL-3.0-only. See LICENSE.
