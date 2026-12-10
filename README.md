# Grace Versions

Inspired by the [grails-versions](https://github.com/erichelgeson/grails-versions) of Eric Helgeson who has archived his project.

But Grace can generate all versions of Grails and Grace in one CLI, so you can just do it like this,

```
grace create-app app.versions \
      --grace-version=2025.0.0-M4 \
      --version-prev=2024.2.0,2025.0.0-M1,2025.0.0-M2,2025.0.0-M3 \
      --version-next=2025.0.0-RC1,2025.0.0 \
      --template ./scripts/generator.groovy \
      --force --enable-preview
```

Handy repo/script to compare fresh `create-app` versions of Grails/Grace so you can see what changed.


Just compare across tags:

* https://github.com/rainboyan/grace-versions/compare/v2024.2.0...v2025.0.0-M4
* https://github.com/rainboyan/grace-versions/compare/v2025.0.0-M1...v2025.0.0-M4
* https://github.com/rainboyan/grace-versions/compare/v2025.0.0-M2...v2025.0.0-M4
* https://github.com/rainboyan/grace-versions/compare/v2025.0.0-M3...v2025.0.0-M4
* https://github.com/rainboyan/grace-versions/compare/v2025.0.0-M4...v2025.0.0-RC1
* https://github.com/rainboyan/grace-versions/compare/v2025.0.0-M4...v2025.0.0

From the git cli:

```
git diff v2024.2.0..v2025.0.0-M4
git diff v2025.0.0-M1..v2025.0.0-M4
git diff v2025.0.0-M2..v2025.0.0-M4
git diff v2025.0.0-M3..v2025.0.0-M4
git diff v2025.0.0-M4..v2025.0.0-RC1
git diff v2025.0.0-M4..v2025.0.0
```
