Providers are used to manage state within your hyperbolé Application.

## Usage

You can add Providers to hyperbolé with the `provider()` method.

```ts
hyperNg.provider(provider);
```

## Naming

All Providers must be named for dependency injection and by default the constructor name will be used.
```ts
class AccountProvider {
  static $provider = '$account';
  constructor() {}
}
​
hyperNg.provider(AccountProvider);
// '$account';
```