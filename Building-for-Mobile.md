Build is handled via ionic/cordova. Whilst there is some support for monorepo-style applications, it is still a partly manual process.

See documentation about ionic multi-apps here: https://ionicframework.com/docs/cli/configuration#multi-app-projects
See documentation about adding ionic here: https://ionicframework.com/docs/cli/configuration#adding-an-app

Undocumented process includes a number of changes to `angular.json`, adding `global.scss` and `src/global.scss` (expected by ionic build scripts) and changes to `index.html` to reflect boilerplate code (mostly head/meta)