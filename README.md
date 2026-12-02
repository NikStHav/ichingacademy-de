# ichingacademy.de → ichingacademy.app

Forwards every address on **ichingacademy.de** (and www.ichingacademy.de) to the same path on **https://ichingacademy.app**,
e.g. `ichingacademy.de/hexagrams/` → `ichingacademy.app/hexagrams/`. Served by GitHub Pages ("Deploy from a branch", `main`, root);
`404.html` catches deeper links. The pages are `noindex` with a canonical link, so search engines only list ichingacademy.app.

DNS for ichingacademy.de (netcup CloudDNS): four A records for `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153, and `www` CNAME → `niksthav.github.io.`
