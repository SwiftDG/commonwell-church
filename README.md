# Commonwell Church

A four-page, dependency-free church website concept. This is an imagined Christian community, not an active congregation. Its people, building, and programmes are illustrative. The site does not claim an address, service time, pastor, denomination, contact route, event, donation option, or registration.

## Pages

- `index.html`: welcome and clear routes to a first visit, community, and the concept explanation.
- `visit.html`: practical first-visit information structure and native keyboard-accessible FAQ disclosures.
- `community.html`: six sample pathways and a working category filter.
- `about.html`: explains the concept and the details needed for a real launch.

The hero image, `assets/sanctuary.webp`, is a generated illustration of an empty sunlit church interior and depicts no real building. The congregation image, `assets/gathering.webp`, is a real, free-licence photograph from Pexels (https://www.pexels.com/photo/people-sitting-inside-the-church-12618113/), used under the Pexels licence and cropped to 1200x900. It shows another church, not a Commonwell congregation, because there is none. The SVG mark is original code-native artwork. The site uses plain HTML, CSS, and JavaScript, with no dependencies or build step.

## Deploy from Termux

After saving `commonwell-church.zip` to Downloads:

```sh
cd ~/projects
unzip -o ~/storage/downloads/commonwell-church.zip
cd commonwell-church
git init -b main
git add .
git commit -m "Build Commonwell Church concept"
gh repo create SwiftDG/commonwell-church --public --source=. --remote=origin --push
```

Import the new GitHub repository into Vercel. Choose **Other** for Framework Preset, leave the build command blank and use the repository root as the output directory. Direct pages have `.html` URLs.

## Before adapting for an actual church

Get approved name, brand, authentic imagery, denomination and beliefs, pastor and leadership information, service times, address, directions, accessibility and safeguarding details, active contact routes, and current gatherings from the church. Replace all illustrative content. Verify those facts with the owner and maintain them. Once the final domain exists, add canonical URLs, an accurate sitemap, social preview images, and relevant truthful structured data. Submit the sitemap in Search Console; deployment alone does not guarantee indexing or search ranking. Test live pages at phone widths, with keyboard and a screen reader, and verify every external service before showing it as working.
