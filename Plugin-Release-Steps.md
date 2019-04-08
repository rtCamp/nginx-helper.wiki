1. Make sure all changes for the release are merged into `master` branch, For that you can compare pervious released tag and `master` to verify changes. Eg: [Diff 2.0.2..master](https://github.com/rtCamp/nginx-helper/compare/2.0.2..master)
1. Add development files to [`EXCLUDE_LIST`](https://github.com/rtCamp/nginx-helper/blob/master/.github/main.workflow?short_path=3e0419d#L18), if not present already.
1. Release steps for a version. Eg: `2.0.3`
```
git checkout master
git pull origin master
git tag -a 2.0.3 -m "Tagging Version 2.0.3"
# Following should trigger GitHub Action to release plugin on WP.org.
git push origin 2.0.3
```