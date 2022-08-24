# CLI interface


## Available commands


### Normal mode
* `add`:
 * order: `my-cli add order <id> --amount=<int> --api=<string>`
 * my-cli `add order <id> -n=<int> --api=<string>`
* list:
  * category listing:  `my-cli list cats`
  * Category ids:  `my-cli list ids --cat=<string> --api=<string>`
  * Category ids:  `my-cli list ids -c=<string> --api=<string>`

### interactive mode
* run: `my-cli`
* run: `my-cli --api {API_URL}`
* help
  console.log('run: my-cli --help')
  console.log('run: my-cli -h\n')
}
