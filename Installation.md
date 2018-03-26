Clone the boilerplate into the wp-content/themes folder

```
git clone git@github.com:Ayctor/wp.git 
```

Install dependencies

```
composer install && npm install
```

Change git remote url

```
git remote set-url origin git@bitbucket.org:ayctor/project-name.git
```

Configure browsersync url in .env with `MIX_APP_URL`

Then you can `npm run watch` to start building assets

## Requirements

- [ACF](https://www.advancedcustomfields.com/)

- ACF PRO