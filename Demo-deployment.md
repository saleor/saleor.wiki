Prerequisites:
- Cloned [Saleor](https://github.com/mirumee/saleor) repository
- Cloned [https://github.com/mirumee/saleor-demo](saleor-demo) repository
- Python environment with `awsebcli` installed
- AWS access keys

1. Make sure that all changes qualifying for the release are merged to master and all tests are passing.
2. In the Saleor repository, tag the `master` branch with the current release number and push the tag to remote:

    ```console
    $ git tag <version>
    $ git push origin master --tags <version>
    ```

3. Checkout to the `demo` branch and update it to include changes from `master` (e.g. by merging `master` into `demo`). Since `demo` differs from `master` there may be conflicts to resolve. Changes specific only to `demo` are:
    - obfuscation of customers data (addresses and emails) in both storefront and the dashboard
    - category pages are rendered in React
    - superuser credentials are rendered in the login form

4. Tag the `demo` branch with the version corresponding to `master` (note the `demo/` prefix):

    ```console
    $ git tag demo/<version>
    $ git push origin demo --tags demo/<version>
    ```

    Pushing a tag with `demo/` prefix triggers application build on [CircleCi](https://circleci.com/gh/mirumee/saleor). After a successful build, an application image is pushed to DockerHub. **This is required to deploy the new demo.**

5. When CircleCI build is done, go to your local clone of `saleor-demo` repository which contains configuration for the deployment. From there, run the following command to deploy the app:

    ```console
    $ eb deploy
    ```

