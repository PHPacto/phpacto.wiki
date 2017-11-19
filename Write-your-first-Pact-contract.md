# Write your first Pact contract
As a starting point you can see the [examples](https://github.com/bigfoot90/phpacto/blob/master/examples) directory

## Existing client/server applications
If you already have a working client and server applications, you can use [proxy_recorder](https://github.com/bigfoot90/phpacto/blob/master/docs/proxy_recorder.md) command to create the Pact contracts for you.
After recording you can use [server_mock](https://github.com/bigfoot90/phpacto/blob/master/docs/proxy_recorder.md) to provide mocked responses to you client.

## Matching rules
Now you can add a more complex [matching rules](https://github.com/bigfoot90/phpacto/blob/master/docs/matching_rules.md) to the request and response.

## Validating
After each edit to your Pact contracts you should check that PHPacto is able to correctly parse those using [validate](https://github.com/bigfoot90/phpacto/blob/master/docs/validating.md) command.
