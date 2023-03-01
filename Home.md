# Drupal devcontainer sample project

Project demonstrating Drupal 10 [Drupal Devcontainer](https://github.com/alchatti/drupal-devcontainer) project.

| This repo reset with each release, commits reflect the steps taken.

## Usage

1.Clone this project with its submodule to `drupal-dev-x` folder.

```bash
git clone --recurse-submodules https://github.com/alchatti/drupal-devcontainer-sample-project.git drupal-dev-x
```

2.Using `devcontainer cli` access `drupal-dev-x` folder and start the project.

```sh
cd drupal-dev-x
```

```sh
devcontainer open .
```

3.Inside the devcontainer using VS Code integrated terminal install dependencies using the container script.

- Option (A) project composer dependencies version [Not Up to date]

```bash
composer install
```

- Option (B) Install & update composer dependencies [Latest version]

```sh
yes | composer update
```

5.In the browser visit <http://localhost> visit and follow [Drupal Devcontainer](https://github.com/alchatti/drupal-devcontainer) project.

## Resources

- https://github.com/alchatti/drupal-devcontainer the devcontainer project
- https://www.drupal.org/docs/develop/using-composer/manage-dependencies for Using Composer to Install Drupal and Manage Dependencies
