## WordPresss
#### Updating WordPress

If there are any new updates, you can update WordPress by changing the version number in the file composer.json.
```json
"require": {
	...
	"johnpbloch/wordpress": "4.7.2",
	...
}
```
You need to run composer to update the composer.lock with your new changes from the composer.json.
```bash
$ composer update
```
For more information about composer visit this [link](https://getcomposer.org/doc/00-intro.md).


Please remember to commit your changes to git and push your changes to heroku.
```bash
$ git add composer.json composer.lock
$ git commit -m "WordPress updated to version 4.7.x"
$ git push heroku master
```