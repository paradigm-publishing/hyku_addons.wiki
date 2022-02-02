Tests are run automatically on CircleCI with rubocop and codeclimate. These tests must pass before pull requests can be merged.

To run the tests locally inside docker run:

```bash
docker-compose exec web rspec
```

In order to make local development more practical, slow tests are not run by default. All these tests slow tests are run on CI by default.
Use the following command to run them locally:

```bash
docker-compose exec web rspec --tag @slow
```
