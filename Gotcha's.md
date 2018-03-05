Below are some of the known `Gotcha's` we've come across thus far.

## Testing
- When using **jest** if you get an error like: `SyntaxError: Unexpected token import`. Then you need to add that folder from node_modules to the [transformIgnorePatterns](http://facebook.github.io/jest/docs/en/configuration.html#transformignorepatterns-array-string) in the `package.json` file. 
- [Article on using Jest with Apollo](https://medium.com/react-native-training/testing-react-native-apollo-apps-8672aafd1544)

## Env
- NetInfo: ([doesn't work](https://github.com/facebook/react-native/issues/10819) completely on simulator)