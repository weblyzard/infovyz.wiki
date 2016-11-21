While there is a package of infovyz available in the bower registry, it doesn't include the final build files. We recommend using the npm resolver for bower to use infovyz with bower. Please have a look here for installation instructions of the resolver: https://github.com/mjeanroy/bower-npm-resolver

Once installed, you can configure your parent project to declare infovyz as a dependency like:

```json
{
  "dependencies": {
    "infovyz": "npm:infovyz#1.0.0-beta.2"
  }
}
```

This way you'll have the final CSS and JavaScript files available in `bower_components/infovyz/build`.