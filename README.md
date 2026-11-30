# landpro3d.com redirect

GitHub Pages site whose only job is to send visitors from **landpro3d.com** (and www) to **https://landpro.design/**. Every path, including unknown ones through `404.html`, forwards with a meta refresh and a script that keeps the path, plus a canonical tag.

DNS is in Wix: the apex A records point to GitHub Pages (185.199.108-111.153) and `www` is a CNAME to `landprodesign.github.io`. The Google MX and SPF records on landpro3d.com are left as they were. Set up 2026-11-30. Before that, Wix served the old LandPro.Design Wix site on www.landpro3d.com.
