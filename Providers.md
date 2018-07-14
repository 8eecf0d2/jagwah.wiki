Providers are used to manage state within your Jagwah Application.

## Usage

You can add Providers to Jagwah with the `Provider()` method.

```ts
jagwah.Provider(Provider);
```

## Naming

All Providers must be named for dependency injection and by default the constructor name will be used.
```ts
class AccountProvider {
  static $provider = '$account';
  constructor() {}
}
​
jagwah.Provider(AccountProvider);
// '$account';
```