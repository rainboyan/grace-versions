# Grace Versions

Inspired by the [grails-versions](https://github.com/erichelgeson/grails-versions) of Eric Helgeson who has archived his project.

But Grace can generate all versions of Grails and Grace in one CLI, so you can just do it like this,

```
grace create-app app.versions \
      --grace-version=2024.2.1 \
      --version-prev=2024.0.0,2024.1.0,2024.2.0 \
      --version-next=2024.2.2,2024.2.3 \
      --template ./scripts/generator.groovy \
      --force --enable-preview
```

Handy repo/script to compare fresh `create-app` versions of Grails/Grace so you can see what changed.


Just compare across tags:

* https://github.com/rainboyan/grace-versions/compare/v2024.0.0...v2024.2.1
* https://github.com/rainboyan/grace-versions/compare/v2024.1.0...v2024.2.1
* https://github.com/rainboyan/grace-versions/compare/v2024.2.0...v2024.2.1
* https://github.com/rainboyan/grace-versions/compare/v2024.2.1...v2024.2.2
* https://github.com/rainboyan/grace-versions/compare/v2024.2.1...v2024.2.3

From the git cli:

```
git diff v2024.0.0..v2024.2.1
git diff v2024.1.0..v2024.2.1
git diff v2024.2.0..v2024.2.1
git diff v2024.2.1..v2024.2.2
git diff v2024.2.1..v2024.2.3
```
