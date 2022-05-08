# Getcandy multiselect field

## How to try out the `dev` version

You can try out this package by hooking the fork of `getcandy` which introduces support to publish package scripts.

You can check out the PR here: [https://github.com/getcandy/getcandy/pull/279](https://github.com/getcandy/getcandy/pull/279)

Please set up your `composer.json` like this:

```json
"getcandy/getcandy": "dev-package-assets",
"dystcz/getcandy-multiselect": "dev-dev",
```

```json
"repositories": [
    {
        "type": "git",
        "url": "https://github.com/dystcz/getcandy-multiselect"
    },
    {
        "type": "git",
        "url": "https://github.com/dystcz/getcandy"
    }
],
```

Then run `composer update` and you can try it out
