# Testing and Actions

## Testing :toolbox: 

We have implemented testing for a few functions of the CLI App, namely the commit generation and branch generation features since those are the most important features. The tests have been done using `jest`. 

To run the tests locally, use: 

```bash
npm test
```

The tests are located in the [`test`](https://github.com/dotrachit/gitg0/tree/main/test) folder. 

![00](https://user-images.githubusercontent.com/41234408/100485392-ddd1d780-3125-11eb-9e90-63e4762a3358.png)

## Actions :dart: 

To ensure that the tests are run and nothing is broken for each PR we are also making use of GitHub Actions. We are using the following actions: 

- [NodeJS CI](https://github.com/dotrachit/gitg0/actions?query=workflow%3A%22Node.js+CI%22): This CI is for running the `npm test` command to ensure the CLI App works as expected after each and every PR. 

- [Synk](https://github.com/dotrachit/gitg0/actions?query=workflow%3ASnyk): This action is run in order to filter out any vulnerabilities having a high concern. 

- [Prettier Linter](https://github.com/dotrachit/gitg0/actions?query=workflow%3A%22Prettier+Linter%22): To ensure that the code stays readable, we use Prettier to format it. The action will automatically fix any lint issues in the files changed and commit them. 

- [Release Drafter](https://github.com/dotrachit/gitg0/actions?query=workflow%3A%22Release+Drafter%22): To keep track of all changes made from one release to another, we use this action. Now we just need to press the `publish release` button when we need to make a release and the entire changelog is maintained by the GitHub Action. 